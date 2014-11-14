The following instructions will guide you in building the lastest version of cheerp on Windows systems.

# Requirements

* [Git](http://git-scm.com/download/win)
* [Python](https://www.python.org) (please select "Add Python to PATH" when asked)  
* Microsoft Visual Studio 2012, with the [latest update](http://www.microsoft.com/en-us/download/details.aspx?id=39305)
* [CMake](http://www.cmake.org)  

# Get the sources

save follows as a bat file and run it.

```cmd
if not exist cheerp md cheerp
cd cheerp
set CHEERP_SRC=%CD%
git clone https://github.com/leaningtech/cheerp-llvm
cd  cheerp-llvm/tools/
git clone https://github.com/leaningtech/cheerp-clang clang
cd %CHEERP_SRC%
git clone https://github.com/leaningtech/cheerp-utils
git clone https://github.com/leaningtech/cheerp-newlib
git clone https://github.com/leaningtech/cheerp-libcxx
git clone https://github.com/leaningtech/cheerp-libcxxabi
git clone https://github.com/leaningtech/cheerp-libs
```
# Create Cheerp LLVM/clang project

save follows as a bat file ,
change CMAKE_PATH as your environment
and run it.

```cmd
cd cheerp
set CHEERP_SRC=%CD%

set CMAKE_PATH=X:\cmake\bin
cd %CHEERP_SRC%/cheerp-llvm
if not exist build md build
cd build
%CMAKE_PATH%\cmake -DCMAKE_INSTALL_PREFIX=c:/cheerp -DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD="ARM;CheerpBackend;X86" ..

```
if you already installed VS2012 , it will generate a project files in cheerp\cheerp-llvm\build\
the code has a hard code path "c:/cheerp" , so you can't install to other path.

# Improved compatibility

use UltraEdit(or other text editor) to batch replace \*.vcxproj files in cheerp\cheerp-llvm\build\  
from **"\<PlatformToolset\>v110\</PlatformToolset\>"** to **"\<PlatformToolset\>v110_xp\</PlatformToolset\>"**  
from **"\<RuntimeLibrary\>MultiThreadedDLL\</RuntimeLibrary\>"** to **"\<RuntimeLibrary\>MultiThreaded\</RuntimeLibrary\>"**  
first line make the exe file can run it win xp/2k3.  
second line make the exe file can run without a installing VS2012 runtime library.  

# Build projects
open cheerp\cheerp-llvm\build\LLVM.sln  
and BUILD_ALL