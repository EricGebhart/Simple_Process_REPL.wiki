### Handshake function

The handshake function is defined in the device module which
is imported into the _dev_ namespace. Therefore, more help
is available.

See also: 
 * `help dev` to get help for the dev namespace, which
 has imported the device extension module.
 * `show device` to see the Stateful data used by the device namespace
 * `show config/device` to see the configuration data used by the device namespace

Handshake is a generic function that is a bit more complicated.  
It is at the core of the particle board functionality that SPR was
originally created for.

Handshake manages an interaction with a device. Everything _handshake_ 
does is defined in the configuration file. As with everything else, 
if anything fails, or doesn't match, an exception is raised.

Here are the steps that _handshake()_ does.

  * Wait for the specified device path to appear.
  * Wait for the _start_string_, match it.
  * Respond with the _response_string_.
  * Look in the output for: 
    * fail_regex, 
    * done_regex, 
    * do_qqc_regex.
  * If fail, raise an exception.
  * if done, exit quietly with true.
  * if do_qqc, then call the do_qqc_function 
  and send the return value to the serial device.

  qqc = quelque chose = something. 
  
  In the config the do_qqc_function is set to _input-serial_,
  as an example. Input-serial prompts for a serial number, 
  validates it, and returns it.  This function must be listed in
  the symbol table as that is where _handshake()_ will
  look for it. Makes it easy to test. _serial-input_ at the
  _SPR:>_ prompt.
