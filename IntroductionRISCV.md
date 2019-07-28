# Chapter 6 Introduction to RISC-V

## Install QEMU

First, install the package that QEMU depends on.

```bash
sudo apt-get install pkg-config libglib2.0-dev zlib1g-dev libpixman-1-dev
```

Next, clone the source code and build and install it.

```bash
git clone --recursive https://github.com/riscv/riscv-qemu.git
cd riscv-qemu
./configure \
    --target-list=riscv64-softmmu,riscv32-softmmu,riscv64-linux-user,riscv32-linux-user
make -j4
sudo make install
```
## Install the RISC-V toolchain

To develop software for RISC-V, we need a toolchain including a compiler for RISC-V.

First, install the package that the toolchain depends on.

```bash
sudo apt-get install autoconf automake autotools-dev curl libmpc-dev libmpfr-dev libgmp-dev libusb-1.0-0-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev device-tree-compiler pkg-config libexpat-dev
```

Next, clone the source code and build and install it.

```bash
git clone https://github.com/riscv/riscv-tools.git
cd riscv-tools/
git submodule update --init --recursive
export RISCV=/usr/local/share/riscv
sudo -E ./build.sh
```

Finally, add the following content to the $HOME/.bashrc file:

```bash
export PATH=$PATH:/usr/local/share/riscv/bin
```
