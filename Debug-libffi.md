# 1. Compile libffi for debugging

- ARC

```shell
# /home/<user>/libffi/build
$ mkdir arc
$ cd arc
$ module load qemu
$ module load arc_gcc_linux
$ export ARC_TOOLCHAIN_INSTALL_DIR=/opt/arc_gcc_linux/20220926
$ ../../source/configure CC=arc-linux-gnu-gcc                            \
                         CXX=arc-linux-gnu-g++                           \
                         --host=arc                                      \
                         --enable-debug CPPFLAGS=-DDEBUG 'CFLAGS=-g -O0' \
                         --prefix=/home/<user>/libffi/install/arc
$ make
$ make install
$ make check
```

- ARC64

```shell
# /home/<user>/libffi/build
$ mkdir arc64
$ cd arc64
$ module load qemu
$ module load arc64_gcc_linux
$ export ARC64_TOOLCHAIN_INSTALL_DIR=/opt/arc64_gcc_linux/20220926
$ ../../source/configure CC=arc64-linux-gnu-gcc                          \
                         CXX=arc64-linux-gnu-g++                         \
                         --host=arc                                      \
                         --enable-debug CPPFLAGS=-DDEBUG 'CFLAGS=-g -O0' \
                         --prefix=/home/<user>/libffi/install/arc64
$ make
$ make install
$ make check
```
