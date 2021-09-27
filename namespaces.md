### Namespaces

A namespace is a structure that holds some stuff, and a list of symbols.
Think of it as a folder of commands. That really is about the extent of it.
They cannot be nested currently. Could be nice though.

When a namespace is created the python functions are imported directly 
into it, The module's spr code is also run, and the yaml code associated 
with the import module will be integrated into the yaml datastore tree.

It is in this way, that spr extensions or applications can exist as
python modules on pypi. Even if they do not contain python code. Although
they can contain yaml, spr and python code as needed. SPR will try
to find yaml and spr files named after the module.

It is encouraged that the modules imported into the namespace have a _help()_
function. The `new-spr-extension-project` creates a nice template accordingly.
If there is no python code needed, help text can be set as data.

At a minimum, creating a namespace requires a documentation string. If a help
function exists in the namespace that help will be integrated into the namespace
help formatting.

 * `ls` will list all the namespaces. 
 * `ls name` will list the contents of that namespace. 
 * `help name` will show the namespace help, which includes the YAML, and spr code.
    As well as the SPR help for each symbol.
 * `pyhelp name` will show the python module help for the module 
    imported into that namespace on it's creation. 
 * `ns-tree` will list all the namespaces with their contents. 
 * `import` will import a python module
 * `ns` will tell you which namespace you are in.
 * `in-ns` will move you to another namespace. - which only matters for 
    _def, partial_, and _import_.
 * `new-ns` creates a new empty namespace and switches to it. 
 * `namespace` Creates a namespace from a set of python and spr files.

## Creating a namespace
Creating a namespace called foo from a python module _foo.core_ looks like this:
```
    namespace foo "my foo namespace that does bar" 
        foo.core 
        function1 function2 ...`
```

or if it is just a simple spr file that needs to put it's stuff somewhere.
Here is an example from _t5.spr_ in the examples.

```
    # namespace for extra particle io board stuff.
    new-ns pioe "A few extra particle io board functions" Particle.io-extras.
```

## changing namespaces, importing.
After a namespace command, the interpreter will remain in that namespace
until it is changed with the `in-ns` command.

While in a namespace it is also possible to do an import of a python module
like this, which is actually how SPR gets the *new_spr_extension_project* command,
into it's root namespace. `in-ns` with no name will take the you to the root
namespace.

```
    in-ns
    
    import Simple_Process_REPL.mkext new_spr_extension_project
```

SPR files can be loaded with load-file.

    `load-file foo.spr`
