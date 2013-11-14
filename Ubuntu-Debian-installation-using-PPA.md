Pre-built packages for Debian/Ubuntu are provided in our PPA

https://launchpad.net/~leaningtech-dev/+archive/duetto-ppa

To add it to your system add the following line to /etc/apt/sources.list

```
deb http://ppa.launchpad.net/leaningtech-dev/duetto-ppa/ubuntu raring main
```

Or run the following command 

```
apt-add-repository ppa:leaningtech-dev/duetto-ppa
```

To install all duetto components, run

```
aptitude install duetto-core
```