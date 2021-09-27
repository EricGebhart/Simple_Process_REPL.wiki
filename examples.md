
## Examples

Within SPR it's self there is a lot of sample spr code. It has been eating itself,
and python code is disappearing. Beyond that looking at the actual SPR modules,
Some Real Example projects can be found here. This includes the current version 
of what was Particle Board REPL, called T5 is 
[here.](https://github.com/EricGebhart/Simple_Process_REPL/tree/main/examples/t5)

All of it is so much less code than before. There is some Yaml, and a few SPR functions.

Running SPR in that folder will give a process to program and test a particle.io 
based device.  Running in the REPL and doing _load-file_ of the .spr also works.
It would be informative to execute each step of initialize to see how it works.

Any functionality beyond initialize will fail without a proper device plugged in 
However it would still be informative to understand at least the setup.

`load-file t5.spr`

  * start by seeing what things do.
    * __pioe/help__, 
    * __help pioe/initialize__ 
    * __help pio/initialize__
    * __help dev/initialize__
    * __help dedupwith__

  * Look at what there is.
    * __ls-with__ - note that the stack is shown upside down.
    * __show__

  * Run some steps manually, and look.
    * __pio/initialize__
    * __ls-with__
    * __show__
    * __with /config/R5Setup__
    * __show__
    * __with /device__
    * __show__
    * __ls-with__
    * __dedupwith__
    * __ls-with__
    * __show-with__


[Print-Codes](https://github.com/EricGebhart/Simple_Process_REPL/tree/main/examples/print-codes)
is another example, which prompts for a serial number and then
encodes it as a QR or barcode and prints it.
