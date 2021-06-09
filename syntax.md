### The syntax. 

It's just a list of things with whitespace. words, strings and numbers.
**#'s** at the beginning of a line are comments
A **'** on a line by itselfs indicates that YAML follows until 2 blank lines
are encountered.

If the first thing is a python function with arguments the rest of the list
is the arguments. If it isn't, then it's a list of commands and each is done
in turn. But each command, can be a list of things.

If you put spr in a file, each list must be separated by a blank line.  
A command list can be formatted however you like, but the lines must be 
contiguous. A blank line results in the command being executed. Here is a sample from

`core.py`

```
namespace sh "Subprocesses, shell etc."
    Simple_Process_REPL.subcmd
    do 
    rm 
    sleep

namespace log "logger controls and messages"
    Simple_Process_REPL.logs
    level 
    info 
    warning 
    error 
    critical 
    debug

namespace dev "Device interaction, waiting for, handshaking."
    Simple_Process_REPL.device
    wait 
    handshake 
    pause

namespace nw "Networking stuff, Wifi"
    Simple_Process_REPL.network 
    connect_wifi
    connect_tunnel 
    create_tunnel 
    sendlog

namespace bq "Bar and QR code generation and printing"
    Simple_Process_REPL.bar_qr
    gen 
    save 
    read_barcode_from_camera

in-ns

import Simple_Process_REPL.mkext new_spr_extension_project

```

Here is an example of using a message box and creating a new command
that does the same thing. First is using a msg box. Then defining
a new command mymsg, then using the new command.
This is how it started. Just a nice list of functions and strings.

Here's hello world 3 ways. using a dialog message box.

Note the blank lines. They are not optional.

```
    ui/msg "Hello World as a string" 

    def mymsg "my special msg" 
        ui/msg "Hello World hardcoded in mymsg"

    mymsg 
    
    '
    msg: "Hello world as an automatic parameter"
    
    
    ui/msg

```


That's it. words strings and numbers separated by spaces. Commands
are separated by a blank line and can be formatted with whitespace in
any way, as long as the lines are contiguous.

Yaml, if it's not the last thing in the file, will be followed by 
2 blank lines.
