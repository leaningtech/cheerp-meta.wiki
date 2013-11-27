Duetto is composed of multiple components, they are somewhat interdependent and needs to be built togheter.

# Get the sources

You need to get all the source at the start. Please define the `DUETTO_SRC` environment variable for use in various commands.

```bash
mkdir duetto
cd duetto
export DUETTO_SRC=$PWD
git clone https://github.com/leaningtech/duetto-llvm
cd  duetto-llvm/tools/
git clone https://github.com/leaningtech/duetto-clang clang
cd $DUETTO_SRC
git clone https://github.com/leaningtech/duetto-utils
git clone https://github.com/leaningtech/duetto-newlib
git clone https://github.com/leaningtech/duetto-libcxx
git clone https://github.com/leaningtech/duetto-libcxxabi
git clone https://github.com/leaningtech/duetto-libs
```
# Build Duetto LLVM/clang based compiler

```bash
cd $DUETTO_SRC/duetto-llvm
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/duetto -DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD="ARM;DuettoBackend;X86" ..
make
make install
```
# Build Duetto Utilities

```bash
cd $DUETTO_SRC/duetto-utils
```

## Duetto headers installation
```bash
make -C include install INSTALL_PREFIX=/opt/duetto
```
## Duetto cmake helpers installation
```bash
make -C tools install INSTALL_PREFIX=/opt/duetto
```
## Duetto examples installation
```bash
make -C tests install INSTALL_PREFIX=/opt/duetto
```
# Build Duetto C library (newlib)

```bash
cd $DUETTO_SRC/duetto-newlib/newlib
mkdir build
cd build
../configure --host=duetto --with-cxx-headers=$DUETTO_SRC/duetto-libcxx/include --prefix=/opt/duetto
make
make install
../build-bc-libs.sh
```

# Build Duetto C++ library

```bash
cd $DUETTO_SRC/duetto-libcxx
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/duetto -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=/opt/duetto/share/cmake/Modules/DuettoToolchain.cmake -DLIBCXX_ENABLE_SHARED=OFF  -DLIBCXX_LIBCXXABI_INCLUDE_PATHS=$DUETTO_SRC/duetto-libcxxabi/include -DLIBCXX_CXX_ABI=libcxxabi ..
make
make install
```
# Build Duetto C++ ABI library

```bash
cd $DUETTO_SRC/duetto-libcxxabi
cd lib
export CXX="/opt/duetto/bin/clang -target duetto"
./buildit
cp libcxxabi.bc /opt/duetto/lib/
```

# Build Duetto GLES implementation
```bash
cd $DUETTO_SRC/duetto-libs
make -C webgles install INSTALL_PREFIX=/opt/duetto DUETTO_PREFIX=/opt/duetto
```

# You're done!