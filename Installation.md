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
Next you need to clone the Jane Repository:
```$ git clone https://github.com/Lyr3x/Jane.git ```
enter the directory and use bundler to install the dependencies
```$ cd Jane ```
```$ bundle install ```
You can verify that you have all gems installed and run Jane with the following
```$ bundle exec ruby jane.rb```