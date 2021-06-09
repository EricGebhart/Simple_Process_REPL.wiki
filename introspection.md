# Introspection

If the code patterns are adhered to, ie. The module defines
it's yaml like so. 

_Note: Perhaps we should make a modules space.
It's getting cluttered in /._


```code=YAML
    mymodulename:
        mystuff1: "foo"
        mystuff2: "bar"
    config:
        mymodulename:
            mytitle: "sometitle I guess."
```

Given that. A namespace can be explored with the following
SPR commands, where <ns> is the name of the namespace: 

 * `ls <ns>` to see a summary of the namespace.
 * `ls /` to see a listing at the root of the datastore.

 * `help <ns>` to get help for the namespace.
 * `help <ns>/<function>` to get help for a function in the namespace.

 * `pyhelp <ns>` to get python help for the namespace.
 * `pyhelp <ns>/<function>` to get python help for a function in the namespace.

Explore datastore with _ls /_ and _show_.
 * `show /path/to/whatever` to see the data tree at that point.
 * `show <ns>` to see the Stateful data used by the namespace, if any, possibly.
 * `show /config/<ns>` to see the configuration data used by the device namespace

## The with stack
 The with stack is actually held at _/\_with\__ and can be
 seen there with _ls_ and _show_.

 * `with` to see the current with path and contents listing.
 * `as/-show-with` to see the current with data tree.
 * `as/-print-stack` to see the with stack contents.
 * `pop-with` to pop the stack.  - equivalent to `pop /\_with\_`
 
 
## The Symbol table
 The SPR namespaces are in _/\_Root\__.
