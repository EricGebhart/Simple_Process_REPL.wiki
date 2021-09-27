## Learning by example.
The easiest way to understand this is system is by using the REPL. 
It will show you how it works. `SPR -r` 

_ls_, _show_, _help_ and pyhelp are your best friends.

_with_ tells you where you are and moves you around to an extent..

Set is good for quick single things, copying trees, etc.
but inline yaml is easier to read, and more powerful, if what
is needed is some setup.
 
Then type these commands and read as you go.
 * _ls_ 
 * _ls /_ 
 * _ls bq_
 * _ls /bar-QR_
 * _show /bar-QR_
 * _show bar-QR_
 * _show_ or _show /_ --- is big. 
 * _ls /config_
 * _ns-tree_ 
 * _help_ 
 * _pyhelp_ 
 * _help def_
 * _pyhelp def_
 * _help sh_
 * _pyhelp sh_
 * _help sh/do_
 * _pyhelp sh/do_
 * _ls_
 * _show_ 
 * _show_ device
 * _show_ foo
 * _def foo "foo show" as/show foo
 * _partial_ bar "foo show too" as/show foo
 * _help_ foo
 * _help_ bar
 * _foo_ 
 * _bar_
 * _foo_ bar
 * _bar_ bar
 * _set_ /foo/bar 10
 * _set-from_ foo/foo /foo/bar
 * _foo_
 * ui/msg "hello"
 * def mymsg "my msg help" ui/msg "hello"
 * _'_           --- Start entering Yaml.
 * _stuff:_
 * _    mine: 10_
 * _    yours: 20_
 *_ _            --- Finish entering Yaml.
 * show /stuff

Once in the REPL at the prompt; __SPR:>,
_help_ shows all the commands known with their documentation. 
