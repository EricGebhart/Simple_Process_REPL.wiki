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

More information is available on extensions in the wiki.

In that project you can put python code, spr code and separate yaml code if needed.
It can then be imported into an SPR namespace and used as desired.

If it is just a simple python library, like markdown, Almost nothing is necessary. import the function
you want and use it in SPR. either directly or with a __With__.  
