We provide pre-built RPM packages for RHEL8 (and CentOS 8).

# Packages

We provide an RPM repository for RHEL8 (and CentOS 8) with nightly builds at https://rpm.leaningtech.com/nightly. To install Cheerp just add the repo configuration file:

```
cat << EOF > /etc/yum.repos.d/cheerp.repo
[Cheerp-Nightly]
name=Cheerp Nightly
gpgcheck=1
gpgkey=https://rpm.leaningtech.com/RPM-GPG-KEY-leaningtech
enabled=1
baseurl=https://rpm.leaningtech.com/nightly
EOF
```

And install the `cheerp-core` package:

```
yum install cheerp-core
```
A stable release repo will be provided soon, starting with Cheerp 2.1

# Getting Started

If you are new to Cheerp, go [here](./Getting-Started) for more information on how to use it.

# Support

For support on Cheerp RPM packages or Cheerp in general, please refer to our two main channels:
1. [Cheerp Gitter channel](https://gitter.im/leaningtech/cheerp)
2. [Cheerp GitHub Issue Tracking](https://github.com/leaningtech/cheerp-meta/issues)