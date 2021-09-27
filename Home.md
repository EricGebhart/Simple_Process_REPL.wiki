# Welcome to the Simple_Process_REPL wiki!

The Simple Process Repl is a glue tool to create highly configurable,
application process' that are are self documenting,
easy to create and maintain. All while tapping into python modules available
in the world.

It is a list processor with logging, error handling, integrated help,
an extensible configuration in YAML. It has namespaces and can import any python 
module. Function parameters are automatically found and bound if not
provided at call time.
A final application might consist entirely of a YAML 
configuration file and a pip installable python module.

Code is data, data is code.  SPR has no real syntax other YAML and white space.
There is the use of /, .'s for paths which is technically syntax, even if very common.
__~__ will expand values in place, __`__ will protect them.

Data is specified in the code using YAML, just like in the configuration files.

There are a million snippets of python code out there that do just about
anything. SPR allows you to easily, use, create, and re-use those things,
Every problem you solve with SPR increases it's capabilities for your 
next solution. It allows you to grow a composable programming application,
which can wear many hats, and appear in different ways.

## What is it ?

It's like glue. Easy configuration, a multitude of ways to execute, and what
it actually executes could be almost anything. It has built in logging and
error handling, and the idea of a failed process is just part of a regular
day. It's easily extensible in every way, Data definitions and use are 
easy to write.  

Configuration is at the foundation, as such, it's super easy to create
data structures and use them.

The configuration file has the ability of defining new SPR symbol/functions.
It also has a section for __Exec__ which defines a value for __autoexec__.
This is what SPR will do, if not told to do something else.

The full conglomerated configuration, The _config_ part of the data store,
 can be fully explored with _ls /config_ and _show /config_
it can also be saved to a file at any time with __save-config__
Note that it is only necessary to keep the parts that you wish to change or add. 

There is also the ability to load YAML and spr files which can extend SPR
beyond the configuration. SPR can also import python modules, those modules can
contain yaml and spr code that will extend spr as well.

The way I think of SPR as a manager of two trees. Essentially think of a folder
hierarchy in your favorite computer system. There are two here. One was born from
config files written in YAML.  The other is simply a dictionary of names which hold other names, - The imported python modules, and any SPR definitions.
These two trees are the SPR datastore located at / and the SPR Namespaces which are 
just _here_. Currently namespaces are only one level deep.


### The Data Store
The datastore is created from a conglomeration of YAML defined by each of the pieces of SPR.
Each extension defining it's default values, followed by the core SPR-defaults yaml, followed by SPR-config.YAML
if found.  A final configuration file can be specified on the cli.

Variables in the data store are accessed like Unix directories. 

```
set mymsg /config/dialogs/finished
```

Additionally, any inline YAML found in SPR code will be merged into the data store.
If a python module has a <module-name>.yaml file, that will also be merged upon import. 

### The with stack
The with stack is a manual stack of paths which point at different
paths in the datastore. When python functions are called, variables which match their
argument bindings are resolved as used as needed.  __Use nice parameter names!!__

The depth of the resolution can be controlled or turned off.
It is also possible to run a one-shot function in another place using with.

```
   with /my/place/over/there do-some-fn
```

### Namespaces
Namespaces are created with the SPR command _namespaces_ and their core purpose is to import python libraries.
There is a one to one correspondence between namespaces and python libraries. Although additional python libraries can
be imported into any namespace with the _import_ command.

Additionally, symbols defined in SPR code, using _def_, _def-path_ or _partial_ are also held in their namespaces.

### Python Libraries

Any python library can be imported as you would think. Additionally, SPR will look for
spr and yaml files to load.
If that A python library being imported has a
<module-name>.yaml or <module-name>.spr file, those files will be loaded.  

### User interface

Python _dialog_, and python input are included. Messages, yes/no, etc.

If you program particle.io boards, then there are a bunch things that make life
easier than using the particle-cli directly on the shell commandline.
Working with a particle board in the SPR REPL is a pleasure.

The REPL has persistent history, a dot file, that is configured to be in your
home directory. It also has tab completion. Completion might be borked by namespaces at the moment. Basically, _ls_, _show_ and _help_ are your keys to the kingdom.

I like to `tail -f spr.log` in terminal.


### Introspection
I really don't like having to dig for stuff, so SPR is really easy to look around in. 
_ls_, _show_, _help_ and _pyhelp_, everything there is to see.  

ls lists the namespaces which are any path not beginning with  __/__ 
and also will list the contents of datastore paths which do begin with __/__.
Show only understands the datastore and the two helps only understand 
namespaces and the symbols in them. 

Data store paths start with __/__. Paths which do not start with __/__ are relative to current
path on the __With__ stack.  Symbols - ie. do lists, partials, paths, and python functions also start
without a _/_. But appear in different contexts.


Helpful commands that are informational.

 * _ns_      Where am I in the namespaces.
 * _ls_      list the contents of namespaces and datastore paths, (beginning with `/`).
 * _with_    Display the current With path and listing.  or push a new path on the with stack, or with a third argument, push a with, evaluate a command, then pop. 
 * _ls-with  list the with stack.
 * _show_    Display a YAML tree of the current with node in the datastore 
   or datastore path.
 * _show-with_ Display a list of YAML trees which are the _with stack_.
 * _help_    SPR help for namespaces and functions.
 * _pyhelp_  Python help for namespaces and functions.
 * _log/level debug_   -- This changes the SPR logging level to debug, it will show you lots of things.
 * _log/level info_    -- to return to normal.

The SPR internals are also explorable if you look. Everything is in the datastore.

### Help

Help is automatic, and built-in. 

Everything in SPR requires documentation when defined.
SPR help has context that python does not know. But Python help is awesome too, so both
are availble in SPR via _help_ and _pyhelp_ commands.

SPR _help_, is for the SPR constructs, _namespaces_, _do lists_, _partials_, and _paths_, and to a degree, python functions.
_pyhelp_, is for SPR _namespaces_, and any SPR symbols which ultimately resolve to python functions.
For the most part it is an invocation of the normal python _help_ system.
  

#### A real simple, example
Here is a sample of SPR code. This uses _with_ in conjunction with 
the barcode extension to generate a barcode and place it in a file.

 * Point at some path in the application data store using _with_.
 * Set __codetype__ and __msg__ in that location using YAML syntax.
 * Call input-string to give an input dialog with the message. 
 * Pop the result into _value_.
 * Call the bar code generation function `bq/gen` which wants _value_.
 * Pop the last result from the results stack and put it in __code__.
 * Save the code in an appropriately named file.

The trick is the __with__.
 * The defined YAML just merges into there.
 * The python functions pick up their parameters there.

We could specify them, but that is like hardcoding.  We can specify some 
values in a place, point there, use them, fill them up, point somewhere else...
pop back to where we were... we get a results stack everywhere we go.

Msg is for ui/input-string, Which we could just as easily coded as

`ui/input-string "Input a value to encode" "My title"`

But since we need other stuff, might as well just put it in the data.
`pop result` moves the generated code from the results stack to _value_.

In this case it doesn't matter where _value_ comes from, it's just what _bq/gen_
wants, and bq/save wants both _value_ and _code_.

Using SPR will certainly make you think harder about function and parameter names, 
their default values, their order, and your docstrings mastery.

```
with /mystuff/barcode

'
value : null
codetype : barcode
# codetype : QR-code
msg: Input a value to encode.
title: ui input string needs a title. 


ui/input-string

pop results value

bq/gen

pop results code

bq/save

pop-with
```
