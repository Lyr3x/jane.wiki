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
### add the function to jane
example:
```ruby   
get '/tv_power' do  
    `irsend SEND_ONCE tv KEY_POWER`    
end
```

we recommand to categorize your devices like:  
```ruby
#tv commands  
get '/tv_power' do
    `irsend SEND_ONCE tv KEY_POWER`   
end  

#avr commands
get '/avr_power' do
    `irsend SEND_ONCE avr KEY_POWER`  
end    
```

the pattern is: `'/<devicename>_<function>{_<functionparameter>}'` => ie. `'/avr_channel_hdmi1'`  
inside the function we use ruby system calls to execute the command.  
`irsend` - calls the irsend tool  
`SEND_ONCE` - will tell irsend to send the command just once.  
`avr` - name of the lirc remote you created  
`KEY_POWER` - the key you assigned your IR code to  

but those are just single commands, lets get a bit more fancy.   
you can tell jane to execute a bunch of commands on one http get, we call those **actions**   
```ruby
#actions  
get '/action_power_all' do  
    `irsend SEND_ONCE tv KEY_POWER`  
    sleep(2)  
    `irsend SEND_ONCE avr KEY_POWER`  
end   
```
since actions might control more than one device, the naming pattern is a bit different:   
`'/action_<actionname>{_<actionparameter>}'` => ie. `'action_watch_dvd'`

### add a button for your new function to the webui   
To add a new button to the ui open `views/index.rb`   
Let's take a look at the example code. 

```html
<!-- actions -->
<h3><span class="glyphicon glyphicon-star"></span>  actions</h3>
<div class="well">
<button type="button" class="btn btn-info btn-lg btn-block" onclick="jane('action','power','all')">power all</button>
</div>
```
For every new device we create a new well `<div class="well">`.    
To add a new button to our interface copy and paste the  
`<button type="button" class="btn btn-info btn-lg btn-block" onclick="jane('action','power','all')">power all</button>`   
line inside the well div.
Change the `onclick="jane('action','power','all')` parameters to your needs.   
`jane('device', 'function', 'parameter')`

### create a new task in tasker
*coming soon*