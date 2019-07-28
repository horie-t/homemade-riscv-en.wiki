# How to install of tools in "Chapter 3 Introduction of FPGA"

## Install of OpenJDK
```bash
sudo apt install openjdk-8-jdk
```

## Install of sbt

```bash
echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
sudo apt-get update
sudo apt-get install sbt
```

## Install of Verilator

First, install packages which Verilator depends on. Run following command on Terminal.

```bash
sudo apt-get install git make autoconf g++ flex bison
```

Clone Git repository of Verilator, checkout 3.922.

```bash
git clone http://git.veripool.org/git/verilator
cd verilator
git pull
git checkout -b verilator_3_922 refs/tags/verilator_3_922
```

Build Verilator, and then install it.

```bash
unset VERILATOR_ROOT
autoconf
./configure
make
sudo make install
```

## Install of Vivado

Download Vivado from Xilinx [Downloads](https://japan.xilinx.com/support/download.html)

make the installer executable, and run it as following example

```bash
cd ~/Downloads
chmod +x Xilinx_Vivado_SDK_Web_2018.2_0614_1954_Lin64.bin
sudo ./Xilinx_Vivado_SDK_Web_2018.2_0614_1954_Lin64.bin
```

When installation is completed, add the following to the ~ /.bachrc file.

```bash
source /opt/Xilinx/Vivado/2018.2/settings64.sh
alias xsdk='env SWT_GTK3=0 xsdk'
alias vivado='env SWT_GTK3=0 vivado'
```

Finally install the driver.

```bash
cd /opt/Xilinx/Vivado/2018.2/data/xicom/cable_drivers/lin64/install_script/install_drivers/
sudo ./install_drivers
```

## Install of FPGA board file.

There are the board files used by Vivado to add support for Digilent system boards. [Download](https://github.com/Digilent/vivado-boards/archive/master.zip), and copy to the directory of Vivad board file difinition.

```bash
cd ~/Downloads/
unzip vivado-boards-master.zip
cd vivado-boards-master/new/board_files/
sudo cp -r * /opt/Xilinx/Vivado/2018.2/data/boards/board_files/
```

## Download of template of constraint file of FPGA.

We need a constraint file that define mapping our configuration of FPGA circuite to the port of FPGA chip. We can get the template of it from [GitHub](https://github.com/Digilent/digilent-xdc/) of Digilent. Download Nexys-4-DDR-Master.xdc file.

## Creating project for Chisel

There is a starter template for Chisel programing on [GitHub](https://github.com/ucb-bar/project-template). We clone and modify.

```bash
mkdir ~/ChiselProjects
cd ~/ChiselProjects
git clone https://github.com/ucb-bar/chisel-template.git LightLED
cd LightLED
```

