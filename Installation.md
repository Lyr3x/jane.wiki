# Installation
You need to install some applications and packages to run Jane. <br/>

1. Update and Upgrade your system
```
$ sudo apt-get update
$ sudo apt-get upgrade
```
2. Install LIRC - Linux Infrared Remote Control <br/>
```$ sudo apt-get install lirc``` <br/>
3. Install Ruby via RVM or via the standard debian repository <br/>
```$ sudo apt-get install ruby```

## Jane
### Circuit
![circuit](http://kai.bepperling.info/circuit_Steckplatine.png)
Next you need to clone the Jane Repository: <br/>
```$ git clone https://github.com/Lyr3x/jane.git ``` <br/>
enter the directory and use bundler to install the dependencies <br/>
```
$ cd jane
$ bundle install
```
You can verify that you have all gems installed and run Jane with the following <br/>
```$ bundle exec ruby jane.rb```

## Nginx
Jane uses nginx as its webserver. To install nginx run
`sudo apt-get install nginx`

Now you need to [configure](https://github.com/Lyr3x/Jane/wiki/Configuration) Jane