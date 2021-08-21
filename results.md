# The Results Stack

By default the results stack is a _path_ named *\_results\_* and pointing 
at _results_, which because it does not start with a _/_ is a relative
path to the current _with_.

```
SPR:>ls
 ...
 _results_                       Path -->  results
 ...

```
This _\_results\__path is used internally by SPR to push the results of a function call.
    
The resulting behavior is that a results stack will be formed in a _with_ 
path anytime there are results to be had.

The results stack is an example of both a path which moves, and a list/stack.
Data can be popped to their locations. 

## A more complex code pattern.
This is from _core.spr_ and is what configures and creates
the readme functionality in SPR. The steps it takes are:

  * Create and move to a new path called _/readme_ 
  * Use Yaml to define the data needed by **as/load-pkg-resource**.
  * Call **load-pkg-resource** 
  * move the result of that to _/readme/markdown_ with the 
  `pop results markdown` command.
  * Call **md/html** to convert the markdown to html
  * move the result of that to _/readme/html_ with the 
  `pop results html` command.
  * Define two new commands to view and browse the readme.
  
If this is as common as it seems it will be, a _partial_ for 
`pop results` would be nice, maybe `result->`.

Here is a bit of help, necessary to understand the rest.
Notice how the yaml and the signature maps match up.
```
SPR:> help as/load-pkg-resource

SPR Help
=============================================

as/load-pkg-resource(package, filename)

Signature Map: {'package': None, 'filename': None}     
----------------
load a python package resource file.
    Find a resource file in a python module
    and return it.
    

SPR:> help web/view

SPR Help
=============================================

web/view(html=None, url=None, title='')

Signature Map: {'html': None, 'url': None, 'title': ''}
----------------

    The html wins over url if both are given.

    Uses PyWebViewer

    example: with /readme
             web/view
```

Here's the code, which seems to be more comments than code.

```
# Set the readme folder up with stuff,
# then load the readme and convert to html.
with /readme

'
package: Simple_Process_REPL
filename: README.md
url: https://github.com/EricGebhart/Simple_Process_REPL/blob/main/README.md
title: "The SPR README!!!"


# load the resource at readme. 
# works because, 'with', readme has vars which match the function signature.
as/load-pkg-resource

# pop the last result to markdown.
pop results markdown

# convert the markdown to html.
md/html

# move the last result to html.
pop results html

# view-with and browse-with are handy to have. - they can point where they want.
# view and browse use the current 'with'...

def view-doc "Display the Readme documentation in an html viewer."
    with readme web/view,

def browse-doc "Display the Readme documentation in a browser window."
    with readme web/browse
```

