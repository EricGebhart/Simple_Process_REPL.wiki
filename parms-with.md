# Parameters, with, etc.

Here is some examples to show how things are working.

## A sample session.

```
# stupid simple, give a message dialog window. 
SPR:> help cli/msg
SPR Help
=============================================

cli/msg(msg)         

Signature Map: {'msg': None}                           
----------------
Display a simple message box, with either
    the msg or the text located at msg if it begins with a /..

```

It's only parameter is _msg_.

Here is basic usage.

```
SPR:> cli/msg "Hello World"
"Hello World"
Press any key to continue;

SPR:> set /foo/mymsg "Hello World"
"Hello World"

SPR:> ls /foo
    mymsg                         

SPR:> show /foo
/foo
mymsg: '"Hello World"'


SPR:> cli/msg /foo/mymsg
"Hello World"
Press any key to continue;

```
And now by using _with_ it's a little
easier and more readable. 

Everything is still there. So we go back.
add msg, look at it, and call _cli/msg_ with it.

```
SPR:> with /foo
/foo
-------------------------
Is Empty

SPR:> '
YAML...>msg: This is another message to say hello.
YAML...>

SPR:> with
/foo
-------------------------
    mymsg                         
    msg                           

SPR:> ls /foo
    mymsg                         
    msg                           

SPR:> show /foo
/foo
msg: This is another message to say hello.
mymsg: '"Hello World"'


SPR:> cli/msg
This is another message to say hello.
Press any key to continue;

SPR:> with
/foo
-------------------------
    mymsg                         
    msg                           

```

Really, all of that amounts to this. Blank lines are important.

```
with /foo

'
msg: This is another message to say hello.


cli/msg
```
