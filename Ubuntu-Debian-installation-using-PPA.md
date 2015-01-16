Pre-built packages for Debian/Ubuntu are provided in our PPA

https://launchpad.net/~leaningtech-dev/+archive/cheerp-ppa

##Adding the repository
To add it to your system you have two options:

####Manually edit sources.list (works on Debian Jessie/testing)
add the following line to /etc/apt/sources.list
```
deb http://ppa.launchpad.net/leaningtech-dev/cheerp-ppa/ubuntu trusty main
```
and import the key for apt with the command
```
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 84540D4B9BF457D5
apt-get update
```
or
####Use apt-add-repository (Ubuntu only)
run the following command
```
apt-add-repository ppa:leaningtech-dev/cheerp-ppa
apt-get update
```

##Install packages

To install all cheerp components, run

```
apt-get install cheerp-core
```
