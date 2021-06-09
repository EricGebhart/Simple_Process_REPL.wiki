# Lists

SPR supports the creation of lists directly in the data store via YAML or
by using _push_.

Currently only push and pop are supported.

Lists are created automatically as needed. 
Popping a non-stack will behave as 
if it was one. ie, the value will go where you said,
and the value at path will become empty.

```
'
foo:
- item 1
- item 2
- item 3
bar:
   baz:
   - item 1b
   - item 2b


push hello /foo
pop foo /bar
push hello /bar
pop /bar
```
