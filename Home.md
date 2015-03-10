This repository contains the scripts to flash a generic RZA1 board.

Clone the repository

    git clone https://github.com/baltoboard/J-Link_QSPI_Programs.git

Run the script and follow the instruction:

    Program_QSPI.bat    # for windows users
    ./Program_QSPI.sh   # for linux users

To flash the Balto XIP demo included in the scripts, you have to run points 1, 2, 4, and 5.

Remember that if you have a TFT LCD 800x480, at u-boot prompt you have to set

    setenv panel 0
    saveenv

while if you have a LVDS LCD 800x480, at u-boot prompt you have to set

    setenv panel 1
    saveenv
