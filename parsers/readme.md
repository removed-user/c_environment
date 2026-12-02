## BAD/("or atleast less good")
> Both of these tools use/depend on some/any usage of... `GCC -M`
Which - Internally, is the `GCC` preprocessor, `CPP`
Which means - that their output is going to be dependent on, and affected by the target system.

Eg: they don't output separate "potential" target Objects, and binaries, with conditional includes suitable for selection on a host... 

They output essentially - what YOUR HOST already has selected, and "makes most targets"; so using this method... practically - will eventually pull in every depency in the tree, that you technically "can" compile on a platform

ccmakedep
gccmakedep


## GOOD/(Better )

makedepend 

   Upstream
        `https://gitlab.freedesktop.org/xorg/util/makedepend`

   Personal Copy: 
     `https://github.com/removed-user/makedepends`

rmkdepend(forked from makedepend)

`https://github.com/removed-user/rmkdepend_source-2`

These parse the C files without relying on your preprocessor to pre-process the headers and c files... 
Which means for one:
You don't have the same pre-processing issues as above...

You output generic "potential" objects/library, and binary targets, based on what each source file has as includes, and leave platform based conditional includes unresolved.

Practically it serves to "condense" the conditional includes into a uniform table.

Ultimately... the best form of this, would rely on the tree-sitter-c parser internally, mapping it to its own functions. 

rmkdep; the fork... hopefully - is one of the best tools available for the task, 
