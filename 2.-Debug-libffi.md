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

- ARC32

```shell
# /home/<user>/libffi/build
$ mkdir arc32
$ cd arc32
$ module load qemu
$ module load arc32_gcc_linux
$ export ARC32_TOOLCHAIN_INSTALL_DIR=/opt/arc32_gcc_linux/20220926
$ ../../source/configure CC=arc32-linux-gnu-gcc                            \
                         CXX=arc32-linux-gnu-g++                           \
                         --host=arc                                      \
                         --enable-debug CPPFLAGS=-DDEBUG 'CFLAGS=-g -O0' \
                         --prefix=/home/<user>/libffi/install/arc32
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

# 2. Debug a test example from testsuite

- ARC

```shell
# /home/<user>/libffi/build/arc
$ cd testsuite

# compile DGTEST=1 from libffi.bhaible
$ arc-linux-gnu-gcc ../../../source/testsuite/libffi.bhaible/test-call.c                  \
                    -g -W -Wall -Wno-psabi -DDGTEST=1 -Wno-unused-variable                \
                    -Wno-unused-parameter -Wno-unused-but-set-variable -Wno-uninitialized \
                    -I/home/<user>/libffi/build/arc/testsuite/../include                  \
                    -I../../../source/testsuite/../include                                \
                    -I/home/<user>/libffi/build/arc/testsuite/../include/..               \
                    -L/home/<user>/libffi/build/arc/testsuite/../.libs                    \
                    -lffi -lm -o ./test-call.exe

# run gdb server
$ qemu-arc -g 1977 -R 3G -cpu archs               \
           -L /home/<user>/libffi/install/arc/lib \
           -L $ARC_TOOLCHAIN_INSTALL_DIR/sysroot  \
           ./test-call.exe

# run gdb client
$ arc-linux-gnu-gdb -q -ex "tar rem :1977" -ex "tui en"     \
                    -ex "b main" -ex "cont" ./test-call.exe
```


- ARC32

```shell
# /home/<user>/libffi/build/arc32
$ cd testsuite

# compile DGTEST=1 from libffi.bhaible
$ arc32-linux-gnu-gcc ../../../source/testsuite/libffi.bhaible/test-call.c                  \
                      -g -W -Wall -Wno-psabi -DDGTEST=1 -Wno-unused-variable                \
                      -Wno-unused-parameter -Wno-unused-but-set-variable -Wno-uninitialized \
                      -I/home/<user>/libffi/build/arc32/testsuite/../include                \
                      -I../../../source/testsuite/../include                                \
                      -I/home/<user>/libffi/build/arc32/testsuite/../include/..             \
                      -L/home/<user>/libffi/build/arc32/testsuite/../.libs                  \
                      -lffi -lm -o ./test-call.exe

# run gdb server
$ qemu-arc64 -g 1977 -R 4G -cpu hs5x                  \
             -L /home/<user>/libffi/install/arc32/lib \
             -L $ARC32_TOOLCHAIN_INSTALL_DIR/sysroot  \
             ./test-call.exe

# run gdb client
$ arc32-linux-gnu-gdb -q -ex "tar rem :1977" -ex "tui en"     \
                      -ex "b main" -ex "cont" ./test-call.exe
```

- ARC64

```shell
# /home/<user>/libffi/build/arc64
$ cd testsuite

# compile DGTEST=1 from libffi.bhaible
$ arc64-linux-gnu-gcc ../../../source/testsuite/libffi.bhaible/test-call.c                  \
                      -g -W -Wall -Wno-psabi -DDGTEST=1 -Wno-unused-variable                \
                      -Wno-unused-parameter -Wno-unused-but-set-variable -Wno-uninitialized \
                      -I/home/<user>/libffi/build/arc64/testsuite/../include                \
                      -I../../../source/testsuite/../include                                \
                      -I/home/<user>/libffi/build/arc64/testsuite/../include/..             \
                      -L/home/<user>/libffi/build/arc64/testsuite/../.libs                  \
                      -lffi -lm -o ./test-call.exe

# run gdb server
$ qemu-arc64 -g 1977 -R 4G -cpu hs6x                  \
             -L /home/<user>/libffi/install/arc64/lib \
             -L $ARC64_TOOLCHAIN_INSTALL_DIR/sysroot  \
             ./test-call.exe

# run gdb client
$ arc64-linux-gnu-gdb -q -ex "tar rem :1977" -ex "tui en"     \
                      -ex "b main" -ex "cont" ./test-call.exe
```
