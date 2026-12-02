# Tree-Sitter Dependency Scanner Architecture (Lua)

## 1. Tree-Sitter Query for C/C++ Directives

### Goals & Tasks Accomplished
* **Targeted Extraction:** Isolates only preprocessor directives (`#include`, `#define`, `#undef`, `#ifdef`, `#if`, `#elif`, `#else`) and C++20 module `import` statements, ignoring regular C/C++ expressions, types, and function bodies.
* **Language Agnostic Extensibility:** Serves as a declarative pattern layer that can easily be extended with additional grammars (such as Fortran `INCLUDE` or custom DSL directives) without modifying the core dependency walker.
* **Syntax-Safe Matching:** Automatically skips directives inside multi-line block comments, raw string literals (`R"(...)"`), and line-continued macros because Tree-sitter parses full syntax trees rather than scanning raw lines.

### Scheme Query
```scheme
;; Directives to evaluate in order
(preproc_include path: (_) @include.path) @include
(preproc_def name: (identifier) @def.name value: (_)? @def.val) @def
(preproc_undef name: (identifier) @undef.name) @undef
(preproc_ifdef name: (identifier) @ifdef.name) @ifdef
(preproc_if condition: (_) @if.cond) @if
(preproc_elif condition: (_) @elif.cond) @elif
(preproc_else) @else
(import_declaration name: (_) @import.name) @import
```

---

## 2. Recursive AST-Walker & Preprocessor Evaluator

### Goals & Tasks Accomplished
* **Single-Parse AST Caching (`parse_file`):** Parses each source or header file with Tree-sitter only once and caches the syntax tree in memory, preventing redundant parsing when headers are included multiple times under different `#define` contexts.
* **Stateful Macro Tracking (`preproc_def` / `preproc_undef`):** Maintains a live `defines` Lua table as the tree is traversed top-to-bottom, accurately reflecting macro definitions and undefinitions in lexical order.
* **Conditional Branch Pruning (`preproc_ifdef`):** Evaluates `#ifdef` and `#ifndef` blocks against the current `defines` state and recurses *only* into the active branch (or `alternative` `#else` block), avoiding false-positive dependencies from inactive platform or feature headers.
* **Macro-Expanded `#include` Resolution (`preproc_include`):** Expands object-like macros used as include targets (e.g., `#include MY_HEADER_MACRO`), resolves the resulting path against `-I` search directories, deduplicates visited headers, and recursively scans newly discovered files.

### Lua Implementation
```lua
local ts = require("ltreesitter") -- or LuaJIT FFI bindings to libtree-sitter
local parser = ts.require("cpp")

-- Cache extracted AST roots per file path so each file is parsed only once
local ast_cache = {}

local function parse_file(filepath)
  if ast_cache[filepath] then return ast_cache[filepath] end
  local f = assert(io.open(filepath, "r"))
  local src = f:read("*a")
  f:close()
  local tree = parser:parse_string(src)
  ast_cache[filepath] = { root = tree:root(), src = src }
  return ast_cache[filepath]
end

local function node_text(node, src)
  return src:sub(node:start_byte() + 1, node:end_byte())
end

local function walk_node(node, src, defines, deps, include_dirs, current_dir)
  local kind = node:type()

  if kind == "preproc_def" then
    local name = node_text(node:child_by_field_name("name"), src)
    local val_node = node:child_by_field_name("value")
    defines[name] = val_node and node_text(val_node, src):match("^%s*(.-)%s*\$") or "1"

  elseif kind == "preproc_undef" then
    local name = node_text(node:child_by_field_name("name"), src)
    defines[name] = nil

  elseif kind == "preproc_ifdef" then
    -- Tree-sitter uses "preproc_ifdef" for both #ifdef and #ifndef
    local is_ifndef = node_text(node:child(0), src) == "#ifndef"
    local name = node_text(node:child_by_field_name("name"), src)
    local cond = (defines[name] ~= nil)
    if is_ifndef then cond = not cond end

    if cond then
      for child in node:children() do
        if child:type() ~= "preproc_else" and child:type() ~= "preproc_elif" then
          walk_node(child, src, defines, deps, include_dirs, current_dir)
        end
      end
    else
      local alt = node:child_by_field_name("alternative")
      if alt then walk_node(alt, src, defines, deps, include_dirs, current_dir) end
    end

  elseif kind == "preproc_include" then
    local path_node = node:child_by_field_name("path")
    local raw = node_text(path_node, src)
    -- Expand object-like macro if #include MY_HEADER is used
    if path_node:type() == "identifier" and defines[raw] then
      raw = defines[raw]
    end
    local resolved = resolve_include(raw, current_dir, include_dirs)
    if resolved and not deps[resolved] then
      deps[resolved] = true
      scan_file(resolved, defines, deps, include_dirs)
    end

  else
    -- Recurse into translation_unit, preproc_else, linkage_specification, etc.
    for child in node:children() do
      walk_node(child, src, defines, deps, include_dirs, current_dir)
    end
  end
end
```
