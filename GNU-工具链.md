## GNU Toolchain
- make
- gcc
- gdb
- Autotools
  - autoscan
  - autoheader
  - aclocal
  - autoconf
- Binutils
  - **ld**
  - **as**
  - addr2line 
  - **ar** 
  - c++filt
  - dlltool 
  - gold
  - gprof
  - nlmconv 
  - nm 
  - objcopy 
  - **objdump** 
  - ranlib 
  - **readelf**
  - size 
  - strings 
  - strip
  - windmc 
  - windres 

## gcc
gcc其实不是一个工具，它在编译过程中调用了很多工具：

|调用工具|说明
|----|----
|cpp|预处理
|cc1|编译器
|as|汇编器
|ld|链接器

    gcc是广义上的编译器。cc1是狭义上的编译器，它将源码编译成汇编代码。
>cc1不在环境变量$PATH中，它在gcc安装目录下。使用的时候，要写全路径