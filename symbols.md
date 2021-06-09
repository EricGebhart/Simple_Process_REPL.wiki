## A bit of internals in case more explanation is necessary

### Symbol types:
 * namespaces.
 * lists of symbols, _dolist_s.
 * python functions, _fptr_s.
 * lists of symbols, but which resolve to partially completed 
   fptr commands, these are called _partial_s.

### dolist commands

_dolist_ commands are commands defined in spr or the configuration. 
They are strings which can be parsed and evaluated by the REPL/interpreter.
They are created with the `def` command.

_dolist_ commands can be built from other _dolist_ commands and _fptr_ commands.
_dolist_ commands can be defined in yaml, in python code, or interactively in the REPL.

### function pointers
_fptr_s can only be created with the repl's import and namespace commands through
the process of importing a python library into SPR.

### path symbols
_path_s can be created with def-path. They resolve before execution/function calls
to their value. They can also be used as a shortcut to a destination.


### Partial commands

_partial_s are created with the `partial` command.
Note: They do not currently use pythons func.partial(), 
    they work in simpler SPR sort of way.

_partial_ commands are built from _fptr_ commands.
_partial_ commands are like dolist commands. 
Except that the first symbol in
the list is an fptr symbol, and the list is not everything the fptr function needs.
when using a partial, they act just like fptr functions, you just have to leave off
some or all of the first arguments. A partial acts like an alias for a function
if no arguments are given.  This is how SPR creates _show_, which is really _as/show_.

_partial_ commands can only be defined in SPR code, and interactively.
