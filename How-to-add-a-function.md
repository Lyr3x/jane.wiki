# How to add a function
**Let's add a new function to Jane**    
What we need to do is:
- create a new lirc remote
- add a function to the remote
- add the function to Jane
- add a button for your new function to the webui
- create a new task in tasker

### create a new lirc remote
For the first record, create the file `~/led.conf`. <br/>
To list the available keys execute: `$ irrecord -list namespace`. <br/>
Now you need to to read the IR codes. Follow the instrcution in your terminal. <br/>
`$ sudo irrecord -d /dev/lirc0 ~/led.conf` <br/>
When the process is done, copy the content of the `~/led.conf` to the `/etc/lirc/lircd.conf`. <br/>
To change the name of the control, change the `name` variable at the top of the file.
### add a function to the remote
*coming soon*
### add the function to jane
*coming soon*
### create a new task in tasker
*coming soon*