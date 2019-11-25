# Linux

## Installation
Setup of Vivado etc. so that our makefile can build and flash the whole FPGA project. Tested with Kubuntu and Manjaro.

- At some point it will complain about missing libtinfo, I can't remember when. Install libtinfo5 (Debian/Ubuntu).

1. Install Vivado:
    1. Register for a Xilinx account.
    1. Go to [Xilinx downloads](https://www.xilinx.com/support/download.html) and download Vivado Design Suite net installer.
    1. Run the installer file as root (sudo).
    1. Product: Select "Vivado" and then "Vivado HL WebPACK".
    1. Components: Select Vivado and support for "7 Series" devices (if you're using an Artix 7).
    1. Install to `/opt/Xilinx`.
1. Install the cable drivers:
    1. Go to `/opt/Xilinx/Vivado/<version>/data/xicom/cable_drivers/lin64/install_script/install_drivers`.
    1. Run `install_drivers` as root. (Maybe run one of the other scripts too, they seem to do the same thing.)
1. Install verilator.
1. Install yosys.
1. Install sbt (package or [manually](https://www.scala-sbt.org/1.x/docs/Installing-sbt-on-Linux.html)).
1. Install firrtl (package or [manually](https://github.com/freechipsproject/firrtl)) (requires verilator, yosys and sbt).
    1. If manually installed, add `/opt/firrtl/utils/bin` (or wherever you installed it) to PATH.

## Building and Uploading

1. Build it: Run `make` inside the repo.
1. Connect the Xilinx flasher. The light should glow orange when not connected to the board and green when connected to the board. It may not light up until after you've tried to flash it once.
1. Run `make upload` or `make flash`.
    1. `upload` writes to the FPGA, but the program gets deleted when the board loses power
    1. `flash` writes to the FLASH chip, making it the default program when the FPGA starts. This takes some time.
    1. If it complains about an incompatible bitstream, you're probably trying to flash it with the bitfile for the dev kit, or vice versa.
    1. If it can't find the device, try again. Try another USB port. Then try turning the board off and on again.