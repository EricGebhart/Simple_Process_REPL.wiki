
# Variable/path expansion and quoting.

This is just working and I haven't given it much thought yet.
I don't know if this is good or bad. or if I shouldn't just make
an entire macro system after lisp.

I created this, because, I think,  in the process of adding variable bindings
I broke the old fashioned _do-list_. But I don't remember. It's been a tough
summer with the concussion and cataractes and all.
 
So I'm just going to leave this and see how it feels. It makes some nice things
possible if it doesn't break stuff too.

 
Either way, here it is. __~__ causes the thing after to be expanded to it's value
if it can be resolved.  

If the thing starts with:
 * __/__ it's taken to be an absolute path in the datastore.  
 * __.__ it's taken to be a value in the current __with__.  
 * Otherwise it's taken to be a value in the current __with stack__.  
 
A back __`__ protects something from  being expanded once. This allows for
the function being defined to be a reference to be expanded at execution time,
instead of being expanded at definition time. 

without the __`__ the function could still work but would be the equivalent of
a hard coded value.  Strings are weird here. 

At any rate, here's an example session. It's the default with stack of _/home_ with
_msg_ in it.  So _msg_ can be found three ways from the standpoint of expansion..

 * ~/home/msg  - goes directly to there 
 * ~.msg       - looks for it in the top _with_, (/home).
 * ~msg        - looks for it in the entire _with-stack_.
 
 Another affect of '.' is with pop. When popping results which are maps 
 if popping to '.' the map will be merged into the current _with_. 
 



SPR:> with
/home
-------------------------
    msg                           

SPR:> with-stack
/home
/

SPR:> show
/home
msg: hello, welcome home.


SPR:> def foo "myfoo" log/info `~.msg

SPR:> help foo

SPR Help
=============================================

 foo                 
--------------
"myfoo"
    Type: dolist
    Source: [log/info ~.msg]


SPR:> def foo "myfoo" log/info `~msg

SPR:> help foo

SPR Help
=============================================

 foo                 
--------------
"myfoo"
    Type: dolist
    Source: [log/info ~msg]


SPR:> foo
hello, welcome home.

SPR:> def foo "myfoo" log/info `~.msg

SPR:> foo
hello, welcome home.

SPR:> def foo "myfoo" log/info `~/home/msg

SPR:> foo
hello, welcome home.

SPR:> show
/home
msg: hello, welcome home.


SPR:> def foo "myfoo" log/info `~/home/msg

SPR:> foo
hello, welcome home.

SPR:> help foo

SPR Help
=============================================

 foo                 
--------------
"myfoo"
    Type: dolist
    Source: [log/info ~/home/msg]


SPR:> def foo "myfoo" log/info `~.msg

SPR:> help foo

SPR Help
=============================================

 foo                 
--------------
"myfoo"
    Type: dolist
    Source: [log/info ~.msg]


SPR:> foo
hello, welcome home.

SPR:> def foo "myfoo" log/info `~msg

SPR:> foo
hello, welcome home.

