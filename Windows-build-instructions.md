1.0 version is only for windows Vista or higher.
If you need to run in Windows XP/2003,or else you want to run the latest version.
follows may be help for you.

# Tools prepare

install git
install Python [https://www.python.org](https://www.python.org) (please select "add Python to PATH" when install)  
install Microsoft Visual Studio 2012  
install Microsoft Visual Studio 2012 Update 1 [http://support.microsoft.com/kb/2797915]  (http://support.microsoft.com/kb/2797915/).
VS2012 Update 1 add a new platform toolset which can made your exe file compatibility with winxp/2k3  
install cmake [http://www.cmake.org](http://www.cmake.org)  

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

#code change for VS 2012  
some latest code can not be compiled in VS2012.  
**I think most of them will disappear later.**  
here are some example of convertion.  
1.
```cpp
if (std::isdigit(s.front()) 
```
in VS2012 std::isdigit is declared as 
```cpp
bool (isdigit)(_Elem _Ch, const locale& _Loc);
```
so change it as follows , or use a macro to instead.
```cpp
if (s.front() >= '0' && s.front() <= '9')
```
2.
```cpp
std::set< useValuePair, std::greater< useValuePair > > allGlobalValues;
```
if you need to use std::greater , you should add a #include in vs2012
```cpp
#include <functional>
```

3.
```cpp
auto it=edgeNamemap.find({ edgeContext.fromBB, edgeContext.toBB, registerize.getRegisterId(I)});
```
{...} -> struct / class , this convert seems not supported in vs 2012,so change as follows.
```cpp
InstOnEdge tmp = { edgeContext.fromBB, edgeContext.toBB, registerize.getRegisterId(I)};
auto it=edgeNamemap.find(tmp);
```
notices: many code will have this convert.

4.
```cpp
char buf[12];
snprintf(buf,12,".a%u",i);
```
VS2012 has snprintf,but it redefined as _snprintf in llvm\Support\Format.h,so is got a error
```cpp
#ifdef _MSC_VER
// FIXME: This define is wrong:
//  - _snprintf does not guarantee that trailing null is always added - if
//    there is no space for null, it does not report any error.
//  - According to C++ standard, snprintf should be visible in the 'std' 
//    namespace - this define makes this impossible.
#define snprintf _snprintf
#endif
```
since it is a head file,if you won't to rebuild whole project , just change it to sprintf_s
```cpp
char buf[12];
sprintf_s(buf,12,".a%u",i);
```
notices: snprintf and sprintf_s have different effect , but in this case,they have a same effect,so you can simply replace it.

5.
```cpp
explicit operator POINTER_KIND() const
{
	return (POINTER_KIND)kind;
}
```
got a compile error , I think VS2012 does not deal enum as a storage class.
```cpp
POINTER_KIND toPOINTER_KIND() const
{
	return (POINTER_KIND)kind;
}
```
notices: you need change the code also in cpp files.

6.
```cpp
struct demangler_iterator : std::iterator< 
	std::forward_iterator_tag,
	llvm::StringRef,
	std::ptrdiff_t,
	const char *,
	llvm::StringRef>
{
	demangler_iterator() {}
	//...

	bool isNested;
	bool hasFailed = false;
};
```
VS2012 does not support set value in class declaration,move them to constructor.

```cpp
struct demangler_iterator : std::iterator< 
	std::forward_iterator_tag,
	llvm::StringRef,
	std::ptrdiff_t,
	const char *,
	llvm::StringRef>
{
	demangler_iterator() : hasFailed (false) {}
	//...

	bool isNested;
	bool hasFailed;
};
```
 
7.
```cpp
class SmallVectorTemplateCommon : public SmallVectorBase {
private:
  template <typename, unsigned> friend struct SmallVectorStorage;
  //...
};
```
got a template expansion error. just add a "N" after "unsigned"
```cpp
class SmallVectorTemplateCommon : public SmallVectorBase {
private:
  template <typename, unsigned N> friend struct SmallVectorStorage;
  //...
};
```

8.
```cpp
struct JSSymbols
{
	//...
	static const std::set< StringRef > reserved_names;
};
const std::set< StringRef > JSSymbols::reserved_names = {
	"byte",
	"case",
	"char",
	"do",
	"else",
	"enum",
	"for",
	"goto",
	"if",
	"in",
	"int",
	"let",
	"new",
	"this",
	"top",
	"try",
	"var",
	"void",
	"with"
};
```
VS 2012 did not support initialize the set with above expression.
and I did not read the whole code, so i just simply add a global class to initialize the set.
remove const definition of  reserved_names , and add struct JSSymbols_reserved_names_init as follows.
(the code is ugly , but it works.)

```cpp
struct JSSymbols
{
	//...
	static std::set< StringRef > reserved_names;
};
std::set< StringRef > JSSymbols::reserved_names;

struct  JSSymbols_reserved_names_init
{
	JSSymbols_reserved_names_init()
	{
		JSSymbols::reserved_names.insert("byte");
		JSSymbols::reserved_names.insert("case");
		JSSymbols::reserved_names.insert("char");
		JSSymbols::reserved_names.insert("do");
		JSSymbols::reserved_names.insert("else");
		JSSymbols::reserved_names.insert("enum");
		JSSymbols::reserved_names.insert("for");
		JSSymbols::reserved_names.insert("goto");
		JSSymbols::reserved_names.insert("if");
		JSSymbols::reserved_names.insert("in");
		JSSymbols::reserved_names.insert("int");
		JSSymbols::reserved_names.insert("let");
		JSSymbols::reserved_names.insert("new");
		JSSymbols::reserved_names.insert("this");
		JSSymbols::reserved_names.insert("top");
		JSSymbols::reserved_names.insert("try");
		JSSymbols::reserved_names.insert("var");
		JSSymbols::reserved_names.insert("void");
		JSSymbols::reserved_names.insert("with");
	}
};
JSSymbols_reserved_names_init g_JSSymbols_reserved_names_init;
```