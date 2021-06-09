# Code Patterns.

## An old pattern, to remember...

```    
SPR:> ui/msg "hello"

SPR:> def mymsg "This says hello" 
          ui/msg "hello"

SPR:> mymsg

SPR:> set /foo/bar 10

SPR:> show foo
bar: 10

SPR:> set /foo/baz /foo/bar

SPR:> show foo
bar: 10
baz: 10

```


#### A current, simple code pattern:

```
with foo
'
url: someurlsomewhere
msg: some message.

cli/msg
web/browse

pop-with
```

This generates a barcode and saves it. 

```
with /mystuff/barcode

'
value : ABC
codetype : barcode
# codetype : QR-code


bq/gen

pop results code

bq/save

pop-with
```


## Possible pattern

I can see that it could be super beneficial to make it so that _with_ can 
be initialized from another data tree or trees.  So that a configuration
could be set up, then copied and used when anyone wanted to do that thing.

This is possible already using set. the following would create tree1 as needed
from a merge of tree1 and tree2 and tree3, it then moves to tree1 and
adds some yaml which will also be merged into tree1.

```
Set tree1 /config/tree2
Set tree1 /config/tree3
with tree1
'
some: yaml
```
