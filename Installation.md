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

## Ruby gems
To run the system you need to install some rubygems. <br/>
1. Sinatra - A ruby based webserver <br/>
```$ gem install sinatra``` <br/>
2. For the ssh scripts you need also net-ssh <br/>
``` 
$ ruby -ropenssl -e 'puts OpenSSL::OPENSSL_VERSION' 
$ curl -O https://raw.github.com/net-ssh/net-ssh/master/gem-public_cert.pem 
$ gem cert --add gem-public_cert.pem 
$ gem install net-ssh
```
For the SunSet Addon you need the following Gem's: <br/>
3. Rufus-scheduler <br/>
`$ gem install rufus-scheduler`<br/>
4. Sun-Times<br/>
`$ gem install sun-times`