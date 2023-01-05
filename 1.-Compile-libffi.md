# 1. Create libffi directory

```shell
$ cd /home/<user>
$ mkdir libffi
$ cd libffi
```

# 2. Clone repo

```shell
# /home/<user>/libffi
$ git clone git@github.com:foss-for-synopsys-dwc-arc-processors/libffi.git source
$ cd source
$ git checkout nuno_arc_wip
```

# 3. Run autogen

```shell
# /home/<user>/libffi/source
$ module load autotools/autoconf/2.71
$ ./autogen.sh
$ module unload autotools/autoconf/2.71
```

# 4. Create build directory

```shell
# /home/<user>/libffi/source
$ cd ..
$ mkdir build
$ cd build
```

# 5. Compile, Install and Test

- ARC

```shell
# /home/<user>/libffi/build
$ mkdir arc
$ cd arc
$ module load qemu
$ module load arc_gcc_linux
$ export ARC_TOOLCHAIN_INSTALL_DIR=/opt/arc_gcc_linux/20220926
$ ../../source/configure CC=arc-linux-gnu-gcc                      \
                         CXX=arc-linux-gnu-g++                     \
                         --host=arc                                \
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
$ ../../source/configure CC=arc32-linux-gnu-gcc                      \
                         CXX=arc32-linux-gnu-g++                     \
                         --host=arc                                  \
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
$ ../../source/configure CC=arc64-linux-gnu-gcc                      \
                         CXX=arc64-linux-gnu-g++                     \
                         --host=arc                                  \
                         --prefix=/home/<user>/libffi/install/arc64
$ make
$ make install
$ make check
```
