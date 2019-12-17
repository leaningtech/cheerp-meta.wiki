We provide pre-built RPMs for RHEL8 (andc CentOS 8):

[https://d3415aa6bfa4.leaningtech.com/cheerp-llvm-clang-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-llvm-clang-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-utils-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-utils-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-newlib-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-newlib-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-libcxx-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-libcxx-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-libcxxabi-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-libcxxabi-2.0_2019_12_17-1.el8.x86_64.rpm)
[https://d3415aa6bfa4.leaningtech.com/cheerp-libs-2.0_2019_12_17-1.el8.x86_64.rpm](https://d3415aa6bfa4.leaningtech.com/cheerp-libs-2.0_2019_12_17-1.el8.x86_64.rpm)

In order to install Cheerp, just download all the RPMs and install them:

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

If you are new to Cheerp, go [here](./Getting-Started) for more information on how to use it