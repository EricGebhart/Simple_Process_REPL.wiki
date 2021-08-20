### How do I use it?

If SPR already has the functionality you need, it is possible, that all you need 
to create a process is a configuration file. Or Maybe an spr file, and possibly
a bit of python code.  The amount of python code seems to be disappearing.

The basic gist is that config (yaml) files are loaded into a dataspace.
Each spr extension adds to that config as needed by defining some yaml.
Each spr extension can also define spr and python functions which go into
namespaces.

Each spr extension may also add work datastructures outside of _config_ in the
datastore.

The **with** stack is used to manage the variable scoping for function argument
resolution.  This is not neceassary to use but it simplifies everything to do so.

An application is really just another spr extension. It can have yaml python and spr 
code. Once there is functionality you want, then setting the _autoexec_ in
_SPR-config.yaml_ will cause SPR to do that thing by default.


```
   with /config/timeout
   with /config/dialogs
   with /user
```

Examining the _.spr_, _.py_ and _.yaml_ files for any given extension will help to
explain a lot. As will reading as much of this wiki as possible.

I am not sure, but I think, just running the REPL `SPR -r` and exploring the datastore,
the namespaces, and reading the help, and trying to do things is a great place to start.

When starting a new idea, it comes down to basic programming. 
 * define the data you need to track - write some YAML.
 * define each step you need in order to fill and transform and 
   do something with your data

When the SPR extensions exist, it is an easy matter of defining some yaml defaults,
defining some SPR symbols and chaining them together.

If they don't, there is a command _mk_spr_extension_module_ that will create a template project for you.

More information is available on extensions in the wiki.

In that project you can put python code, spr code and separate yaml code if needed.
It can then be imported into an SPR namespace and used as desired.

If it is just a simple python library, like markdown, Almost nothing is necessary. import the function
you want and use it in SPR.  
