# `makedepend` Preprocessor Logic & C Standard Support
Original/Upstream... 

`https://gitlab.freedesktop.org/xorg/util/makedepend`

Personal Copy:
`https://github.com/removed-user/makedepends`



`makedepend` implements an **ANSI C (C89/C90) subset preprocessor**. Designed in the late 1980s for X11R4/R5, its parser (`parse.c`, `ifparser.c`, and `cppsetup.c`) only evaluates enough preprocessor logic to resolve `#include` paths, skipping full token-pasting or complex macro expansion.

## C Standard Support Overview

* **K&R C & C89/C90 (Supported):** Handles standard `#define`, `#undef`, `#include`, `#if`, `#ifdef`, `#ifndef`, `#else`, `#elif`, and `#endif`, as well as `defined(...)` operators and basic integer arithmetic in `#if` expressions.
* **C99 & C11 (Partial):** Understands `//` single-line comments (added in later X.Org updates) and `#pragma once` (handled by its internal header cache), but lacks full support for newer expression operators or variadic macros.
* **C17 & C23 (Unsupported):** Modern C23 preprocessor additions will either be silently ignored or trigger syntax errors inside `#if` blocks.

## Directives & Features That Cause Errors or Misbehavior

Because `makedepend` does not run a full compiler front-end, modern headers (such as modern `glibc`, Clang/GCC system headers, or C++ STL headers) frequently break its parser in specific ways:

| Feature / Directive | Standard | How `makedepend` Reacts |
| :--- | :--- | :--- |
| **`__has_include(...)`** & **`__has_builtin(...)`** | C23 / C++17 (GCC/Clang ext.) | **Fatal `#if` syntax error.** `ifparser.c` expects standard integer constants or `defined()`, failing when it hits parentheses around a header name or identifier. |
| **`#elifdef` / `#elifndef`** | C23 / C++23 | **Silently ignored or skipped.** `parse.c` only checks for `#elif`, `#else`, and `#endif`, breaking conditional block nesting and causing it to follow the wrong `#include` branches. |
| **Function-like Macros in `#if`** | C89+ (Partial) | **Evaluation failure.** `cppsetup.c` handles simple object-like macros (`#define FOO 1`), but complex parameterized macros in `#if` conditions often fail to expand before reaching `ifparser.c`. |
| **`#include MACRO_NAME`** (Computed includes) | C89+ | **Fails to resolve.** While valid in C89, `include.c` expects literal `"file.h"` or `<file.h>` tokens and usually fails if the path is constructed via macro expansion or token pasting (`##`). |
| **`_Pragma(...)` operator** | C99 | **Ignored.** Unlike `#pragma`, `_Pragma` inside a macro is not recognized as a directive. |
| **Variadic Macros (`__VA_ARGS__`)** | C99 | **Ignored or misparsed** if used inside a conditional expression that determines an `#include`. |
| **`#embed`** | C23 | **Ignored.** `makedepend` only tracks `#include` dependencies, so binary resources embedded via `#embed` won't be added to the `Makefile`. |

## How the Preprocessor Logic Works Under the Hood

1. **Line-by-Line Lexing (`parse.c`):** 
   `getline()` strips C (`/* ... */`) and C++ (`//`) comments and joins backslash-continued lines (`\`). It then looks specifically for lines starting with `#`. Any non-preprocessor C code is completely thrown away.
2. **Symbol Table (`cppsetup.c`):** 
   `makedepend` maintains a lightweight binary tree (`symtab`) of defined macros. When it sees `#define FOO bar`, it stores `"FOO" -> "bar"`. It does **not** perform full recursive C preprocessor macro substitution on normal code—only when evaluating `#if` conditions.
3. **Expression Evaluator (`ifparser.c`):** 
   When `parse.c` encounters `#if` or `#elif`, it passes the expression string to `ParseIfExpression()`. This is a hand-written recursive-descent parser that supports standard C precedence (`||`, `&&`, `|`, `^`, `&`, `==`, `!=`, `<`, `>`, `<<`, `>>`, `+`, `-`, `*`, `/`, `%`, `!`, `~`, and `defined`). If it encounters an unrecognized identifier or function-like macro syntax (like `__has_include(<stdio.h>)`), it throws a warning (`"makedepend: warning: ... ignoring #if"`) and evaluates the branch as false (`0`).
