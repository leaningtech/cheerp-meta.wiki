Cheerp is composed of multiple components, they are somewhat interdependent and needs to be built togheter.

# Get the sources

You need to get all the source at the start. Please define the `CHEERP_SRC` environment variable for use in various commands.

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
make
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
../configure --host=cheerp --with-cxx-headers=$CHEERP_SRC/cheerp-libcxx/include --prefix=/opt/cheerp
make
make install
../build-bc-libs.sh
```

# Build Cheerp C++ library

```bash
cd $CHEERP_SRC/cheerp-libcxx
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/cheerp -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=/opt/cheerp/share/cmake/Modules/CheerpToolchain.cmake -DLIBCXX_ENABLE_SHARED=OFF  -DLIBCXX_LIBCXXABI_INCLUDE_PATHS=$CHEERP_SRC/cheerp-libcxxabi/include -DLIBCXX_CXX_ABI=libcxxabi ..
make
make install
```
# Build Cheerp C++ ABI library

```bash
cd $CHEERP_SRC/cheerp-libcxxabi
cd lib
export CXX="/opt/cheerp/bin/clang -target cheerp"
./buildit
cp libcxxabi.bc /opt/cheerp/lib/
```

# Build Cheerp GLES implementation
```bash
cd $CHEERP_SRC/cheerp-libs
make -C webgles install INSTALL_PREFIX=/opt/cheerp CHEERP_PREFIX=/opt/cheerp
```

# You're done!