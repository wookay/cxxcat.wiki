Compiling with MinGW/MSYS2
* https://github.com/JuliaLang/julia/blob/master/README.windows.md

```shell
~/head/julia master$ cat Make.user
override CMAKE=/C/Program\ Files\ \(x86\)/CMake/bin/cmake.exe
override LLDB_VER=master
override LLVM_VER=3.6.0
override LLVM_ASSERTIONS=1
override BUILD_LLVM_CLANG=1
override BUILD_LLDB=1
override USE_LLVM_SHLIB=1
override LLDB_DISABLE_PYTHON=1

~/head/julia master$ make -C deps update-llvm

~/head/julia master$ make
```