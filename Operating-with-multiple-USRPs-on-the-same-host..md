# Multiple USRPs on One Host

At times, I have two USRPs connected to my host development machine: an
N200 and a B2xx.I can select between the two by using the uhdargs switch on the SoDaRadio command line:

To select the B2xx device, since it is the only USB USRP connected to my workstation, I can type
~~~~
SoDaRadio --uhdargs 'type=b200'
~~~~
I'm not sure how I would deal with multiple B200 devices on one workstation. If you send me one, I'll figure it out.

The `--uhdargs` switch is passed to the SoDaServer process, and follows the pattern of the Ettus utilities (like `uhd_usrp_probe`) that use an `--args`` switch. 

If I have two networked USRPs connected to the workstation, I can select one by supplying its IP address. 

~~~~
SoDaRadio --uhdargs='addr=192.168.10.2'
~~~~

 

