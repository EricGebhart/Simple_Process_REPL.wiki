# Lists

SPR supports the creation of lists directly in the data store via YAML or
by using _push_.


Lists are created automatically as needed. 
Popping a non-stack will behave as 
if it was one. ie, the value will go where you said,
and the value at path will become empty.

pop without a destination will throw the value away.

With a destination of '.' _pop_ will try to merge the value directly into the 
current with location.
This is how _get_ works in the _particle io_ module. _Get_ returns a dictionary/map
which is merged easily.

The functions _nth_, _first_, _second_, _last_, _reverse_, and dedup will allow for 
the list manipulation. The _swap_ function will swap the last two items
in the list. All but _swap_ and _dedup_ will also work on strings.

_Set_ can be used to copy one list to another.


```
'
SPR:> '
YAML...>foo:
YAML...>   - item1
YAML...>   - item2
YAML...>   - item3
YAML...>bar:
YAML...>   - bar1
YAML...>   - bar2
YAML...>

SPR:> show
/home
bar:
- bar1
- bar2
foo:
- item1
- item2
- item3
msg: hello, welcome home.


SPR:> push bar hello

SPR:> show
/home
bar:
- bar1
- bar2
- hello
foo:
- item1
- item2
- item3
msg: hello, welcome home.


SPR:> last bar
'last'

SPR:> as/last bar

SPR:> show
/home
bar:
- bar1
- bar2
- hello
foo:
- item1
- item2
- item3
msg: hello, welcome home.
results:
- hello


SPR:> as/first bar

SPR:> show
/home
bar:
- bar1
- bar2
- hello
foo:
- item1
- item2
- item3
msg: hello, welcome home.
results:
- hello
- bar1


SPR:> as/swap bar
swapping bar

SPR:> show
/home
bar:
- bar1
- hello
- bar2
foo:
- item1
- item2
- item3
msg: hello, welcome home.
results:
- hello
- bar1


SPR:> pop bar this_is_bar_2

SPR:> show
/home
bar:
- bar1
- hello
foo:
- item1
- item2
- item3
msg: hello, welcome home.
results:
- hello
- bar1
this_is_bar_2: bar2


SPR:> pop results this_is_bar1

SPR:> show
/home
bar:
- bar1
- hello
foo:
- item1
- item2
- item3
msg: hello, welcome home.
results:
- hello
this_is_bar1: bar1
this_is_bar_2: bar2


SPR:> pop results

SPR:> show
/home
bar:
- bar1
- hello
foo:
- item1
- item2
- item3
msg: hello, welcome home.
results: []
this_is_bar1: bar1
this_is_bar_2: bar2
```
