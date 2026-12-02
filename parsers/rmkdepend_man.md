---
created: 2026-12-01T10:21:18
source: https://linux.die.net/man/1/rmkdepend
author: 
---

# rmkdepend(1): create dependencies in makefiles

Clipped from: https://linux.die.net/man/1/rmkdepend

## Excerpt

> The rmkdepend program reads each sourcefile in sequence and parses it like a C-preprocessor, processing all #include, #define, #undef, #ifdef, #ifndef, ...

# rmkdepend(1) - Linux man page

## Name

rmkdepend - create dependencies in makefiles (ROOT Version)

## Synopsis

**rmkdepend** \[ **-D**_name_**=**_def_ \] \[ **-D**_name_ \] \[ **-I**_includedir_ \] \[ **-Y**_includedir_ \] \[ **-a** \] \[ **-f**_makefile_ \] \[ **-o**_objsuffix_ \] \[ **-p**_objprefix_ \] \[ **-s**_string_ \] \[ **-w**_width_ \] \[ **-v** \] \[ **-m** \] \[ \-\- _otheroptions_ \-\- \] _sourcefile_ \[ **-t**_targetfilename_ \] ...

## Description

The **rmkdepend** program reads each _sourcefile_ in sequence and parses it like a C-preprocessor, processing all _#include, #define, #undef, #ifdef, #ifndef, #endif, #if, #elif_ and _#else_ directives so that it can correctly tell which _#include,_ directives would be used in a compilation. Any _#include,_ directives can reference files having other _#include_ directives, and parsing will occur in these files as well.

Every file that a _sourcefile_ includes, directly or indirectly, is what **rmkdepend** calls a _dependency._ These dependencies are then written to a _makefile_ in such a way that ****[make](https://linux.die.net/man/1/make)**(1)** will know which object files must be recompiled when a dependency has changed.

By default, **rmkdepend** places its output in the file named _makefile_ if it exists, otherwise _Makefile._ An alternate makefile may be specified with the **-f** option. It first searches the makefile for the line

\# DO NOT DELETE THIS LINE -- make depend depends on it.

or one provided with the **-s** option, as a delimiter for the dependency output. If it finds it, it will delete everything following this to the end of the makefile and put the output after this line. If it doesn't find it, the program will append the string to the end of the makefile and place the output following that. For each _sourcefile_ appearing on the command line, **rmkdepend** puts lines in the makefile of the form

sourcefile.o: dfile ...

Where _sourcefile.o_ is the name from the command line with its suffix replaced with ''.o'', and _dfile_ is a dependency discovered in a _#include_ directive while parsing _sourcefile_ or one of the files it included.

## Note

The **rmkdepend** application is based on **[makedepend](https://linux.die.net/man/1/makedepend)**(1) from the X Consortium, but modified slightly to fit the needs of the **ROOT** system. This **[man](https://linux.die.net/man/1/man)**(1) page is more or less identical to the manpage for **[makedepend](https://linux.die.net/man/1/makedepend)**(1), except for this notice, and the **SEE ALSO** and **AUTHORS** sections.

## Example

Normally, **rmkdepend** will be used in a makefile target so that typing ''make depend'' will bring the dependencies up to date for the makefile. For example,

SRCS = file1.c file2.c ...
CFLAGS = -O -DHACK -I../foobar -xyz
depend:
        rmkdepend -- $(CFLAGS) -- $(SRCS)

## Options

The program will ignore any option that it does not understand so that you may use the same arguments that you would for ****cc**(1).**

**-D** _name_ **=** _def_ or **-D** _name_

Define. This places a definition for _name_ in **rmkdepend's** symbol table. Without _=def_ the symbol becomes defined as ''1''.

**-I** _includedir_

Include directory. This option tells **rmkdepend** to prepend _includedir_ to its list of directories to search when it encounters a _#include_ directive. By default, **rmkdepend** only searches the standard include directories (usually /usr/include and possibly a compiler-dependent directory).

**-Y** _includedir_

Replace all of the standard include directories with the single specified include directory; you can omit the _includedir_ to simply prevent searching the standard include directories.

**-a**

Append the dependencies to the end of the file instead of replacing them.

**-f** _makefile_

Filename. This allows you to specify an alternate makefile in which **rmkdepend** can place its output. Specifying ''-'' as the file name (i.e., **-f-**) sends the output to standard output instead of modifying an existing file.

**-o** _objsuffix_

Object file suffix. Some systems may have object files whose suffix is something other than ''.o''. This option allows you to specify another suffix, such as ''.b'' with _-o.b_ or '':obj'' with _-o:obj_ and so forth.

**-p** _objprefix_

Object file prefix. The prefix is prepended to the name of the object file. This is usually used to designate a different directory for the object file. The default is the empty string.

**-s** _string_

Starting string delimiter. This option permits you to specify a different string for **rmkdepend** to look for in the makefile.

**-w** _width_

Line width. Normally, **rmkdepend** will ensure that every output line that it writes will be no wider than 78 characters for the sake of readability. This option enables you to change this width.

**-v**

Verbose operation. This option causes **rmkdepend** to emit the list of files included by each input file on standard output.

**-m**

Warn about multiple inclusion. This option causes **rmkdepend** to produce a warning if any input file includes another file more than once. In previous versions of **rmkdepend** this was the default behavior; the default has been changed to better match the behavior of the C compiler, which does not consider multiple inclusion to be an error. This option is provided for backward compatibility, and to aid in debugging problems related to multiple inclusion.

**--** _options_ **--**

If **rmkdepend** encounters a double hyphen (--) in the argument list, then any unrecognized argument following it will be silently ignored; a second double hyphen terminates this special treatment. In this way, **rmkdepend** can be made to safely ignore esoteric compiler arguments that might normally be found in a CFLAGS **make** macro (see the **EXAMPLE** section above). All options that **rmkdepend** recognizes and appear between the pair of double hyphens are processed normally.

**-t** _targetfilename_

Filename. This allows you to specify an alternate target filename to be use for the preceding file. For example if you call

rmkdepend -sobj -pbuild file.cxx -tlibrary.so

rather than inserting the line

build/file.obj: ...

**rmkdepend** will insert:

library.so: ...

## Algorithm

The approach used in this program enables it to run an order of magnitude faster than any other ''dependency generator'' I have ever seen. Central to this performance are two assumptions: that all files compiled by a single makefile will be compiled with roughly the same _-I_ and _-D_ options; and that most files in a single directory will include largely the same files.

Given these assumptions, **rmkdepend** expects to be called once for each makefile, with all source files that are maintained by the makefile appearing on the command line. It parses each source and include file exactly once, maintaining an internal symbol table for each. Thus, the first file on the command line will take an amount of time proportional to the amount of time that a normal C preprocessor takes. But on subsequent files, if it encounters an include file that it has already parsed, it does not parse it again.

For example, imagine you are compiling two files, _file1.c_ and _file2.c,_ they each include the header file _header.h,_ and the file _header.h_ in turn includes the files _def1.h_ and _def2.h._ When you run the command

rmkdepend file1.c file2.c

**rmkdepend** will parse _file1.c_ and consequently, _header.h_ and then _def1.h_ and _def2.h._ It then decides that the dependencies for this file are

file1.o: header.h def1.h def2.h

But when the program parses _file2.c_ and discovers that it, too, includes _header.h,_ it does not parse the file, but simply adds _header.h, def1.h_ and _def2.h_ to the list of dependencies for _file2.o._

## See Also

**cc**(1), **[make](https://linux.die.net/man/1/make)**(1), **[root](https://linux.die.net/man/1/root)**(1), **root-cint**(1)

See also the **ROOT** webpages: [http://root.cern.ch](http://root.cern.ch/)

## Bugs

**rmkdepend** parses, but does not currently evaluate, the SVR4 #predicate(token-list) preprocessor expression; such expressions are simply assumed to be true. This may cause the wrong _#include_ directives to be evaluated.

Imagine you are parsing two files, say _file1.c_ and _file2.c,_ each includes the file _def.h._ The list of files that _def.h_ includes might truly be different when _def.h_ is included by _file1.c_ than when it is included by _file2.c._ But once **rmkdepend** arrives at a list of dependencies for a file, it is cast in concrete.

## Author

Todd Brunhoff, Tektronix, Inc. and MIT Project Athena. Modified by Christian Holm Christensen <[cholm@nbi.dk](mailto:cholm@nbi.dk)\> for the **ROOT** distribution.
