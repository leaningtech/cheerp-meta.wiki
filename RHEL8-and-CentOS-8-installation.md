We provide pre-built RPM packages for RHEL8 (and CentOS 8).

# Packages

Up-to-date RPM packages for RHEL8 and CentOS 8 can be found and the following URLs. Please download all packages in one folder before proceeding with the installation.

[https://d3415aa6bfa4.leaningtech.com/cheerp-llvm-clang-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-llvm-clang-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-utils-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-utils-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-newlib-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-newlib-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-libcxx-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-libcxx-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-libcxxabi-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-libcxxabi-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-libs-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-libs-2.0_2019_12_17-1.el8.x86_64.rpm)

# Installing Cheerp on RHEL8 and CentOS 8

To install Cheerp on RHEL8 and CentOS 8, just download all the RPMs and install them:

```
mkdir cheerp_tmp
cd cheerp_tmp
wget https://d3415aa6bfa4.leaningtech.com/cheerp-llvm-clang-2.0_2019_12_17-1.el8.x86_64.rpm
wget https://d3415aa6bfa4.leaningtech.com/cheerp-utils-2.0_2019_12_17-1.el8.x86_64.rpm
wget https://d3415aa6bfa4.leaningtech.com/cheerp-newlib-2.0_2019_12_17-1.el8.x86_64.rpm
wget https://d3415aa6bfa4.leaningtech.com/cheerp-libcxx-2.0_2019_12_17-1.el8.x86_64.rpm
wget https://d3415aa6bfa4.leaningtech.com/cheerp-libcxxabi-2.0_2019_12_17-1.el8.x86_64.rpm
wget https://d3415aa6bfa4.leaningtech.com/cheerp-libs-2.0_2019_12_17-1.el8.x86_64.rpm

dnf install -y *.rpm
```

# Getting Started

If you are new to Cheerp, go [here](./Getting-Started) for more information on how to use it.

# Support

For support on Cheerp RPM packages or Cheerp in general, please refer to our two main channels:
1. [Cheerp Gitter channel](https://gitter.im/leaningtech/cheerp)
2. [Cheerp GitHub Issue Tracking](https://github.com/leaningtech/cheerp-meta/issues)