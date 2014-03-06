Pre-built packages for Debian/Ubuntu are provided in our PPA

https://launchpad.net/~leaningtech-dev/+archive/duetto-ppa

##Adding the repository
To add it to your system you have two options:

####Manually edit sources.list (works on Debian)
add the following line to /etc/apt/sources.list (this method works on Debian)
```
deb http://ppa.launchpad.net/leaningtech-dev/duetto-ppa/ubuntu raring main
```
and import the key for apt with the command
```
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 84540D4B9BF457D5
```
or
####Use apt-add-repository (Ubuntu only)
run the following command
```
apt-add-repository ppa:leaningtech-dev/duetto-ppa
```

##Install packages

To install all duetto components, run

```
apt-get install duetto-core
```
