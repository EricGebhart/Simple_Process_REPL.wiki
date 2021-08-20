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

## This works.

```
with /config/timeout
with /config/dialogs
with /user

with /testfoo

'
msg: this is my message. Hello.
bar: cli/msg /testfoo/msg
baz:
    - cli/msg /testfoo/msg
    - cli/msg Hello from the middle


with /bar

'
msg: this is bar



with /baz

'
nomsg: this is baz



def foo "this is a test, to make a function with yaml"
'
- cli/msg hello
- cli/msg gooodbye



def functest "We can make functions with yaml"
'
- cli/msg
- cli/msg Goodbye

cli/msg
```

**cli/msg** will find _msg_ in _/bar_  as it looks from 

`/baz -> /bar -> /testfoo -> /user...`


