# Linux
Tested with Kubuntu, but Arch etc. is probably the same. Please correct or fill in any wrong/forgotten steps.

## Installation
- At some point it will complain about missing libtinfo, I can't remember when. Install libtinfo5 (Debian/Ubuntu).

1. Install Vivado:
    1. [Downloads](https://www.xilinx.com/support/download.html).
    1. Download the web installer for "Vivado Design Suite - HLx Editions - 2019.1  Full Product Installation".
    1. Install to `/opt/Xilinx`.
    1. Choose the no-cost/webpack option (the first one).
1. Install the cable drivers:
    1. Go to `/opt/Xilinx/Vivado/2019.1/data/xicom/cable_drivers/lin64/install_script/install_drivers`.
    1. Run `install_drivers` and `setup_pcusb` as root (they seem to do the same thing).
1. Install verilator.
1. Install yosys.
1. Install [sbt](https://www.scala-sbt.org/1.x/docs/Installing-sbt-on-Linux.html).
1. Install [FIRRTL](https://github.com/freechipsproject/firrtl) (requires verilator, yosys and sbt).
    1. Add `/opt/firrtl/utils/bin` (or wherever you installed it) to PATH.

## Building and Uploading
Note: The updated branch for building and uploading to The Effect Box IV is not merged into master yet.

1. Build it: Run `make` inside the repo.
1. Connect the Xilinx flasher. The light should glow orange when not connected to the board and green when connected to the board. It may not light up until after you've tried to flash it once.
1. Run `make upload` or `make flash`.
    1. `upload` writes to the FPGA, but the program gets deleted when the board loses power
    1. `flash` writes to the FLASH chip, making it the default program when the FPGA starts. This takes some time.
    1. If it complains about an incompatible bitstream, you're probably trying to flash it with the bitfile for the dev kit, or vice versa.
    1. If it can't find the device, try again. Try another USB port. Then try turning the board off and on again.