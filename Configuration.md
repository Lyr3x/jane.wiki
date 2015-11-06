# Configuration
<hr>
To receive the codes from your remote control and send the codes via the IR-Emitter you need to configurate LIRC and setup the GPIO config.

## Nginx
We need to setup nginx to serve jane.  
Open the `nginx.conf.example` with an editor of your choice.
Replace the `[/path/to/jane]` part in lines 44 and 53 with the path to your jane installation.
Now we just need to move the file to the right place by running: `sudo mv nginx.conf.example /etc/nginx/nginx.conf`

## LIRC
We need to configure the in- and output GPIO pin in the `/etc/modules` file.
```bash
$ sudo vim /etc/modules
```
and add the following lines:
```conf
lircv_dev
lirc_rpi gpio_in_pin=22 gpio_out_pin=23
```
### With Kernel >= 3.18

- Add the following line into /boot/config.txt:

```
dtoverlay=lirc-rpi,gpio_in_pin=22,gpio_out_pin=23
```
After this reboot the Pi

Now you have to change some lirc sepcific configuration files
```conf
$ cd /etc/lirc
$ sudo vim hardware.conf
```
You can copy/paste the hardware.conf:
```bash
# Please make this file available to others
# /etc/lirc/hardware.conf
#
# Arguments which will be used when launching lircd
LIRCD_ARGS="--listen"
 
#Don't start lircmd even if there seems to be a good config file
#START_LIRCMD=false
 
#Don't start irexec, even if a good config file seems to exist.
#START_IREXEC=false
 
#Try to load appropriate kernel modules
LOAD_MODULES=true
 
# Run "lircd --driver=help" for a list of supported drivers.
DRIVER="default"
# usually /dev/lirc0 is the correct setting for systems using udev
DEVICE="/dev/lirc0"
MODULES="lirc_rpi"
 
# Default configuration files for your hardware if any
LIRCD_CONF=""
LIRCMD_CONF=""
```
Restart the lirc daemon to ensure that the config is reloaded.
```bash
$ sudo /etc/init.d/lirc restart
```
### create a new lirc remote
For the first record, create the file `~/led.conf`. <br/>
To list the available keys execute: `$ irrecord -list namespace`. <br/>
Now you need to to read the IR codes. Follow the instrcution in your terminal. <br/>
`$ sudo irrecord -d /dev/lirc0 ~/led.conf` <br/>
When the process is done, append the content of the `~/led.conf` to the `/etc/lirc/lircd.conf`. <br/>
To change the name of the control, change the `name` variable at the top of the file. <br/>
After you did the steps above, you need to restart lirc `$ sudo service lirc restart`. <br/>
Now you can try to send a lirc command with: `$ irsend SEND_ONCE <name> <KEY>`, e.g.: `$ irsend SEND_ONCE tv KEY_POWER`

## Jane configuration
**If you change configuration files you need to rename the files from config.cfg.example to config.cfg**

To add Functions to Jane you just need to Buttons via the Webinterface. Press "Add Button".<br>
1. Button Label: Enter the button name <br>
2. Button Icon: Choose a Icon for the Button <br>
3. Button Color: Choose a Button Color <br>
4. Device: Enter a device name, e.g. sockets <br>
5. Action: Enter a action name, e.g. ledon <br>

Now you need to configure the commands: <br>
6. Enter the addon name, e.g. radio <br>
7. Enter the sleeptime after the command execution <br>
8. Enter the parameters Key and Value, e.g. led and off <br>

Now you added the first Button.

## Radio configuration
You need to add the following line to your crontab via `crontab -e`
```
@reboot gpio export 17 out
```
This is a example configuration for a socket "lamp" with the Systemcode: 11111A and a socket "led" wit the Systemcode: 11111B
```
[
  { "systemcode": 11111,
    "devices": {
      "lamp": "a",
      "led": "b"
    }
  }
]
``` 

## Ping (for homecheck) configuration
This is a example configuration for the ping addon:
```
{
  "hosts":["192.168.1.1", "192.168.1.1", "192.168.2.1"],
  "ping_count" : "2"
}
```

## SSH configuraton
First you need to setup your ssh keys. You need to generate a key on Jane and paste your public key to the second computer in `~/.ssh/authorized_keys/`
After that your just need to configure the ip address and the username like this:
```
{
  "host" : "192.168.2.22",
  "username" : "admin"
}
```

## Sunset addon
If you want to use the sunset addon you need to set up you cityID from openweathermap.org and your device + action:
```
{
  // Get cityID from openweathermap.org
  "cityID" : 2946447,
  "lights" : [
          {
            "device" : "sockets",
            "action" : "ledon"
          }
  ]
}
```

## Nav Bar
You need to setup a config file for the nav bar. Rename `config/navbar.json.example` to `config/navbar.json`.
By default there are two links setup to give you an idea how it works. If you don't want any links in there just remove the link objects. After removing them your file should look like this:
```
[

]
```