Welcome to the Simple_Process_REPL wiki!

The Simple Process Repl is a tool to create composeable application process' 
using the shell, python code and libraries as a backend. 

## Philosophy

The intent is to have a tool that allows the easy composition of 
highly configurable applications with builtin error handling and logging, failures are expected.

The origins of this _logiciel_ is the desire to create a step by process, which is 
repeatable, and which reports all that happens, expecting some failures to occur.
It needed to have user interaction dialogs, and to run once, or interactively in
a loop until someone decides they've done it enough.

Particle.io boards communicating through the _particle-cli_ come and go and are finicky when
automating a process that works fine at human-terminal interaction speeds. 

Thus, the original pain points of needing composeable parts which are consistent and reliable in their
behavior along with an interactive way to play with those parts and construct bigger parts.  
From, that, the list of things to prioritize follows. I doubt that I have cited all of their origins.

Desirable things, idea's and concepts:
 * What is executed is configurable along with everything about how it is executed.
 * composeable parts
 * consistent, reliable, repeatable.
 * A REPL, read eval print loop
 * Simple non-existant syntax
 * Configuration file inheritance in an easy to read format.
 * Easy and automatic generation of help.
 * Easy to extend
 * Transparent integration with python
 * Transparent data store with easy access and manipulation for
   all uses; configuration data, command line data, internal data, and application data.
 * Code is data, A configuration file might be all that is needed to code an application.
 * Easy to read and reason about
 * As stupid as possible, so that it's evolution is defined by pain points.
 * Features should frequently be almost magical when implemented because the parts are all there.
 * Try not to make it just another lisp.
 * Do we really need _if_?  it'd be easy to make. How would it be used? 
   would it introduce unessary complexities in the coding patterns ?
 * Do we really need a stack or real variable de-referencing or scope at all ?
 * Does this behavior or feature make things easier or harder to reason about?

## What is it ?

It's like glue. SPR fills the gap that python filled back in 1995 when it started
becoming the glue language of choice.  It's sort of like shell, but simpler, but
with the power of python too. 

The configuration file has the ability of defining new SPR symbol/functions.
It also has an section for __Exec__ which defines a value for __autoexec__.
This is what SPR will do, if not told to do something else.

The full conglomerated configuration, The _config_ part of the data store,
 can be fully explored with _ls /config_ and _show /config_
it can also be saved to a file at any time with __save-config__
Note that it is only necessary to keep the parts that you wish to change or add. 

The way I think of SPR as a manager of two trees, as in tries. Essentially think of a folder
hierarchy in your favorite computer system. There are two here. One was born from
config files written in YAML.  The other is simply a dictionary of names which hold other names.
These are the SPR datastore located at / and the SPR Namespaces which are just _here_.
Currently namespaces are only one level deep.

### The Data Store
The datastore is created from a conglomeration of YAML defined by each of the pieces of SPR.
Each extension defining it's default values, followed by the core SPR-defaults yaml, followed by SPR-config.YAML
if found.  A final configuration file can be specified on the cli.

Additionally, any inline YAML found in SPR code will be merged into the data store.
If a python module has a <module-name>.yaml file, that will also be merged upon import. 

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

So which user? The one making the process or the one using it?

#### Users of the Process
Python _dialog_, and python input are included. Messages, yes/no, etc.

If you program particle.io boards, then there are a bunch things that make life
easier than using the particle-cli directly on the shell commandline.
Working with a particle board in the SPR REPL is a pleasure.

#### Programmer of SPR
The REPL has persistent history, and tab completion. Completion might be borked by namespaces at the moment. Basically, _ls_, _show_ and _help_ are your keys to the kingdom.

I like to `tail -f spr.log` in terminal.


### Introspection
I really don't like having to dig for stuff, so SPR is really easy to look around in. There is a hierarchy
of verbosity in the commands available. 
Primarily, _ls_, _show_, and _help_, show everything.  ls navigates the namespaces which are any path 
not beginning with  __/__ and also will list the contents of datastore paths which do begin with __/__.
Show only understands the datastore and the two helps only understand namespaces and functions. 

Data store paths start with __/__. Paths which do not start with __/__ are relative to current
value on the __With__ stack.  Symbols - ie. do lists, partials, paths, and python functions also start
without a _/_. But appear in different contexts.


In the following order.

 * _ns_      Where am I in the namespaces.
 * _ls_      list the contents of namespaces and datastore paths, (beginning with `/`).
 * _with_    Display the current With path and listing.  or push a new path on the with stack, or with a third argument, push a with, evaluate a command, then pop. 
 * _show_    Display a YAML tree of the current with node in the datastore 
   or datastore path.
 * _help_    SPR help for namespaces and functions.
 * _pyhelp_  Python help for namespaces and functions.
 * _log/level debug_   -- This changes the SPR logging level to debug, it will show you lots of things.
 * _log/level info_    -- to return to normal.

The SPR internals are also explorable if you look.

### Help

Help is automatic, and builtin. 

Everything in SPR requires documentation when defined.
SPR help has context that python does not know. But Python help is awesome too, so both
are availble in SPR via _help_ and _pyhelp_ commands.

SPR _help_, is for the SPR constructs, _namespaces_, _do lists_, _partials_, and _paths_, and to a degree, python functions.
_pyhelp_, is for SPR _namespaces_, and any SPR symbols which ultimately resolve to python functions.
For the most part it is an invocation of the normal python _help_ system.
  
### How do I use it?

If SPR already has the functionality you need, it is possible, that all you need 
to create a process is a configuration file. Or Maybe an spr file, and possibly
a bit of python code.

I am not sure, but I think, just running the REPL `SPR -r` and exploring the datastore,
the namespaces, and reading the help, and trying to do things is a great place to start.

When starting a new idea, it comes down to basic programming. 
 * define the data you need to track - write some YAML.
 * define each step you need in order to fill and transform and 
   do something with your data

When the SPR extensions exist, it is an easy matter of defining some yaml defaults,
defining some SPR symbols and chaining them together.

If they don't, there is a command _mk_spr_extension_module_ that will create a template project for you.
In that project you can put python code, spr code and separate yaml code if needed.
It can then be imported into an SPR namespace and used as desired.

If it is just a simple python library, like markdown, Almost nothing is necessary. import the function
you want and use it in SPR. either directly or with a __With__.  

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

`ui/input-string Input a value to encode`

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


ui/input-string

pop result value

bq/gen

pop results code

bq/save

pop-with
```
