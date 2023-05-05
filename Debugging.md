## Steps

On the ["/.debug"](../blob/master/.debug/) folder you'll find interface configuration files for debug boards. Choose one and copy it to the ```%IDF_TOOLS_PATH%\tools\openocd-esp32\{version}\openocd-esp32\share\openocd\scripts\interface``` folder.

Boards:

* [CJMCU-FTDI-2232HL](https://www.aliexpress.com/wholesale?SearchText=cjmcu+2232hl)

Driver configuration:

1. Install the latest [FTDI VPC Driver](https://www.ftdichip.com/Drivers/VCP.htm).
2. Plug the debug board.
3. Open [Zadig](https://zadig.akeo.ie/) and replace the ```Dual RS232-HS (Interface 0)``` driver with WinUSB (```Options->List all devices```).

