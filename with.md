# With

The __with__ construct in SPR is a bit like a let in lisp or a where in Haskell.

I think of it as a flashlight that I can shine around in the data store tree.

With is also a stack, which by default will be searched for variable resolution
when calling functions.

The with stack is just a list of paths, They should all begin with /.
The variable **/_with_path_** points to the current with stack.
This makes it possible to use **~/_with_path_** for any operations on
the current __with__ stack.
The default is **/_with_**.  But it is possible to move it to other places,
or swap them, since they are just SPR lists. They can be defined in yaml.

 * `with foo`  Will push the path /foo onto the with stack
 * `pop-with`. Will pop the current with.
 * `pop ~/_with_path_`. Will also pop the current with. 
 * `with foo <somefunction>`  Will push /foo, evaluate the function, then pop.
 * `with foo <somefunction> some/path`  Will push /foo, evaluate the function, 
    pop the result to some/path and then pop.
    The usual path prefix rules, of '/' and '.' apply. 
    A '.' indicates to pop the result into that symbol in the invoking _with_ path. 
    A '/' is an absolute path. 
    A symbol without a prefix will be created in the excursion _with_ and 
    left there.

 * `with` Will show the path and listing of the current _with_.
 * `as/-print-stack` will show the current _with_ stack
 * `ls ~/_with_path_` will also show the current _with_ stack.
 * `show` will show the current _with_ tree. 

SPR will automatically bind python function parameters to their corresponding
values from within the _with_. When parameters are provided, SPR will use those
provided as their positional parameters, and will still build a kwargs map
from the with if it has more to fill in.

Any inline YAML will automatically merge into the datastore tree at the current
_with_ location.

This means that it's super easy to add data where you are.

    '
    msg: This is my new message.


If a function has a return value, it will be pushed onto a _results_ stack within
the _with_.  To move the results _somewhere/else_ `pop results somewhere/else`

Paths without a leading **/** are relative to the setting of the _with_.
When using set. Set also understands a leading **.** in a source to mean 
local to the with.

    set msg .nomsg
    
will set the value of the local nomsg variable to the local msg value.

Because of the stack it is possible to construct a nice environment for
defaults and other things.

```
    with /home
    with /config/device/waiting
    with /config/device/handshake
    with /config/dialogs
    with /device
```

## Patterns

For now, There are with-<ns>, initialize and clear functions in various
name spaces which set up a desirable _with_ stack and workspace for a given 
module. From there, using a clean space as a workspace with excursions
to other paths seems to work really nicely.

The ability to move the stack around is new, so on verra.


Initialize is meant to be used once, so is best used in the 
exec startup hooks. Otherwise the with stack could get unnecessarily deep.


## Examples.
Here is a simple example showing how variable resolution can scope.

```
 with stack scoping. cli/msg looks through to find a value for msg.
# a local _with_ var can be referenced with . as a prefix.

SPR> show

/baz
nomsg: this is baz

SPR> as/-print-stack

/baz
/bar
/testfoo
/foo
/home
/

SPR> cli/msg

this is bar
Press any key to continue;

SPR> set msg .nomsg

SPR> show

/baz
msg: this is baz
nomsg: this is baz

SPR> cli/msg

this is baz
Press any key to continue;

SPR> set msg /foo/msg

this is my message. Hello.

SPR> show

/baz
msg: this is my message. Hello.
nomsg: this is baz

SPR> cli/msg

this is my message. Hello.
Press any key to continue;

SPR> set foobar /foo

SPR> show
/baz
foobar:
  bar: cli/msg /foo/msg
  baz:
  - cli/msg /foo/msg
  - cli/msg "Hello from the middle"
  msg: this is my message. Hello.
msg: this is my message. Hello.
nomsg: this is baz

```

Another example session..

```
SPR:> with /bar
/bar
-------------------------
Is Empty.

SPR:> '
YAML...>msg: "this is my message"
YAML...>

SPR:> with
/bar
-------------------------
    msg                           

SPR:> show
/bar
----------------------
msg: this is my message

SPR:> help cli/msg

SPR Help
=============================================

cli/msg(msg)        

Signature Map: {'msg': None}                           
----------------
Display a message on the cli and wait for input.

SPR:> cli/msg
this is my message
Press any key to continue;

SPR:> pop-with

```

## A session.

Here is the continuation of that session, to show the _with_ stack
and how it works.


```
SPR:> with
/foo
-------------------------
    mymsg                         
    msg                           

SPR:> help with

SPR Help
=============================================

 with                
--------------
"Set or show the current with path."
    Type: partial
    Source: [as/-with]

  --- Derived from: ---

    as/-with(path=None) 
    ----------------
    
    Show the current 'With' path or if a path is given,
    Push a Yaml datastore path onto the 'with' stack.

    If it is not yet there, it will appear when someone sets something.
    

SPR:> ls as

as         Simple_Process_REPL.appstate: 
---------------------------------------------
"Application State functionality"
   -print-stack()                
   -show-with()                  
   -with(path=None)              
   archive-log(new_name)         
   eval-default-process()        
   help()                        
   load-config(filename)         
   load-pkg-resource(package, filename)
   load-yaml(yaml_file)          
   merge-yaml(y)                 
   pop(path, destination=None)   
   pop-with()                    
   push(set_path, fromv)         
   reset-device()                
   save-config(filename)         
   set(set_path, fromv)          
   set-in(*keys)                 
   show(pathname='/')            
   sync-functions()              

SPR:> as/-print-stack
/foo
/readme
/

SPR:> as/-show-with
/foo
----------------------
/foo
msg: This is another message to say hello.
mymsg: '"Hello World"'


SPR:> with
/foo
-------------------------
    mymsg                         
    msg                           

SPR:> ls /foo
    mymsg                         
    msg                           

SPR:> as/-print-stack
/foo
/readme
/

SPR:> pop-with

SPR:> as/-print-stack
/readme
/

SPR:> with foo cli/msg
This is another message to say hello.
Press any key to continue;


SPR:> with
/readme
-------------------------
    package                       
    filename                      
    url                           
    title                         
    results                       
    markdown                      
    html                          

SPR:> pop-with

SPR:> as/-print-stack
/

SPR:> with
/
-------------------------
    config                        
    args                          
    defaults                      
    platform                      
    _with_                        
    _Root_                        
    device                        
    network                       
    markdown                      
    readme                        
    foo                           

SPR:> ls foo
Unkown Symbol: foo
'NoneType' object is not subscriptable

SPR:> ls /foo
    mymsg                         
    msg                           

SPR:> show /foo
/foo
msg: This is another message to say hello.
mymsg: '"Hello World"'

```

## Internals.

Because of the _with_ stack, there is now stack and list capabilities. _With_
should be refactored to be written in spr instead of python. 
That would then cause the pop-with function to go away, as the regular
_pop_ could do it.  Maybe it already can since the internal with stack is
surfaced in the appstate. Need to check, ah, works already. Should be prettier.
See below.

```
SPR:> ls /
    config                        
    args                          
    defaults                      
    platform                      
    _with_                        
    _Root_                        
    device                        
    network                       
    markdown                      
    readme                        
    foo                           

SPR:> ls  /_with_
    {'path': '/', 'vv': []}       

SPR:> show  /_with_
/_with_
- path: /
  vv: []
```
