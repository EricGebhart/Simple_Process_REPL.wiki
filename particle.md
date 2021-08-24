## The Particle I/O Interface.

The Particle Namespace has a function, init-with to initialize
a default _with stack_.

Once done, current _with_ will be */device*.  

_as/flat-with_ Will show the flattened values of the with stack.

Doing a _get_ followed
by `pop results .`  Will result in the device id, path and name being
populated.

The process continues from there.

Here is a sample session.

```
SPR:> pb/init-with
/config/device/serial
-------------------------
    baudrate                      
    regex                         
/config/device/waiting
-------------------------
    timeout                       
    pause_time                    
/config/device/handshake
-------------------------
    init_string                   
    response_string               
    fail_regex                    
    done_regex                    
    do_qqc_regex                  
    do_qqc_func                   
/config/particle
-------------------------
    product                       
    images                        
/device
-------------------------
    id                            
    last_id                       
    type                          
    serial                        
    name                          
    path                          

SPR:> with
/device
-------------------------
    id                            
    last_id                       
    type                          
    serial                        
    name                          
    path                          

SPR:> show
/device
id: ''
last_id: ''
name: ''
path: ''
serial: ''
type: ''

SPR:> as/flat-with
baudrate: 9600
do_qqc_func: dev/input-serial
do_qqc_regex: ^I:Now Setting Serial Number
done_regex: ^I:Test All Done
fail_regex: ^F:.*
id: ''
images:
  flash: R5Bin.bin
  test: R5Test.bin
  tinker: tinker-0.8.0-rc.27-boron.bin
init_string: Some handshake string
last_id: ''
msg: hello, welcome home.
name: ''
path: ''
pause_time: 5
product: XXXXX
regex: r"^\d{8}$"
response_string: some response string
results: []
serial: ''
timeout: 30
type: ''

SPR:> pb/get
DO pcommand: serial list
Found 1 device connected via serial:
/dev/ttyACM0 - Boron - e00fce681ef0d2e53379dcf0



SPR:> show
/device
id: ''
last_id: ''
name: ''
path: ''
results:
- id: e00fce681ef0d2e53379dcf0
  name: Boron
  path: /dev/ttyACM0
serial: ''
type: ''


SPR:> pop results .

SPR:> show
/device
id: e00fce681ef0d2e53379dcf0
last_id: ''
name: Boron
path: /dev/ttyACM0
results: []
serial: ''
type: ''

```

