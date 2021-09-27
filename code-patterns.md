# Code Patterns.

#### A current, simple code pattern:

This creates an empty path /foo,
Then switches to yaml with the _'_.
That data is placed in /foo.

__cli/msg__ has a signature that is looking for __msg__
and __web/browse__ wants a url.

Blank lines after yaml are necessary.

```
with foo
'
url: http://ericgebhart.com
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



