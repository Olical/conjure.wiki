> https://fennel-lang.org/[Fennel] is a programming language that brings together the speed, simplicity, and reach of Lua with the flexibility of a lisp syntax and macro system.

Conjure starts a Fennel REPL within Neovim when you first open a Fennel file.

You should be able to evaluate files and forms as you would with other Conjure supported languages right away.

== Prerequisites

. Install the latest https://neovim.io/[Neovim].
. Install the https://github.com/Olical/conjure#installation[Conjure] plugin.
. Install https://fennel-lang.org/[Fennel].

== Open and edit!

You should now be able to open any `.fnl` file and evaluate as you would normally.

If you're unsure how to evaluate things with Conjure, please refer to `:help conjure`, `:help conjure-client-fennel-stdio` and `:ConjureSchool` (an interactive tutorial).

== Changing launch options

If you need to use different command line options with Fennel you can override the `g:conjure#client#fennel#stdio#command` option which defaults to `"fennel"`. This can be a single string of space separated arguments or a list of strings (if you require spaces in some of the arguments).