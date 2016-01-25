Cheerp is composed of multiple components, they are somewhat interdependent and should be built together.

# Get the sources

You need to get all the sources first. Please define the `CHEERP_SRC` environment variable that will be used in various commands. We assume that you have git, cmake, python and a modern C++ compiler properly installed.

```bash
mkdir cheerp
cd cheerp
export CHEERP_SRC=$PWD
git clone https://github.com/leaningtech/cheerp-llvm
cd  cheerp-llvm/tools/
git clone https://github.com/leaningtech/cheerp-clang clang
cd $CHEERP_SRC
git clone https://github.com/leaningtech/cheerp-utils
git clone https://github.com/leaningtech/cheerp-newlib
git clone https://github.com/leaningtech/cheerp-libcxx
git clone https://github.com/leaningtech/cheerp-libcxxabi
git clone https://github.com/leaningtech/cheerp-libs
```
# Build Cheerp LLVM/clang based compiler

```bash
cd $CHEERP_SRC/cheerp-llvm
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/cheerp -DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD="ARM;CheerpBackend;X86" ..
make -j
make install
```
# Build Cheerp Utilities

```bash
cd $CHEERP_SRC/cheerp-utils
```

## Cheerp headers installation
```bash
make -C include install INSTALL_PREFIX=/opt/cheerp
```
## Cheerp cmake helpers installation
```bash
make -C tools install INSTALL_PREFIX=/opt/cheerp
```
## Cheerp examples installation
```bash
make -C tests install INSTALL_PREFIX=/opt/cheerp
```
# Build Cheerp C library (newlib)

```bash
cd $CHEERP_SRC/cheerp-newlib/newlib
mkdir build
cd build
../configure --host=cheerp --with-cxx-headers=$CHEERP_SRC/cheerp-libcxx/include --prefix=/opt/cheerp --enable-newlib-io-long-long --enable-newlib-iconv --enable-newlib-iconv-encodings=utf-16,utf-8,ucs_2
make
make install
../build-bc-libs.sh
```

# Build Cheerp C++ library

```bash
cd $CHEERP_SRC/cheerp-libcxx
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/cheerp -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=/opt/cheerp/share/cmake/Modules/CheerpToolchain.cmake -DLIBCXX_ENABLE_SHARED=OFF -DLIBCXX_ENABLE_ASSERTIONS=OFF -DLIBCXX_CXX_ABI_INCLUDE_PATHS=$CHEERP_SRC/cheerp-libcxxabi/include -DLIBCXX_CXX_ABI=libcxxabi -DCMAKE_CXX_FLAGS="-target cheerp -nostdlib -frtti" ..
make
make install
```
# Build Cheerp C++ ABI library

```bash
cd $CHEERP_SRC/cheerp-libcxxabi
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/cheerp -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=/opt/cheerp/share/cmake/Modules/CheerpToolchain.cmake -DLIBCXXABI_ENABLE_SHARED=OFF -DLIBCXXABI_ENABLE_ASSERTIONS=OFF -DLIBCXXABI_LIBCXX_PATH=$CHEERP_SRC/cheerp-libcxx/ -DLIBCXXABI_LIBCXX_INCLUDES=$CHEERP_SRC/cheerp-libcxx/include -DLIBCXXABI_ENABLE_THREADS=0 -DLLVM_CONFIG=/opt/cheerp/bin/llvm-config -DCMAKE_CXX_FLAGS="-target cheerp -nostdlib -frtti" ..
make
make install
```

# Build Cheerp libraries

```bash
cd $CHEERP_SRC/cheerp-libs
```

## Cheerp GLES implementation

```bash
make -C webgles install INSTALL_PREFIX=/opt/cheerp CHEERP_PREFIX=/opt/cheerp
```

## Cheerp optimized standard libraries

```bash
make -C stdlibs install INSTALL_PREFIX=/opt/cheerp CHEERP_PREFIX=/opt/cheerp
```

# You're done!
