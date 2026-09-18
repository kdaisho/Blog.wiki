Notes from a CMOS reset, BIOS check, RAM tuning and CMOS battery swap on my desktop.
Writing this down so I don't have to figure it out again.

**Board:** ASUS TUF GAMING A520M-PLUS WIFI (BIOS Ver. 3621)

| Part    | Model                                    |
| ------- | ---------------------------------------- |
| CPU     | AMD Ryzen 5 5600GT with Radeon Graphics  |
| RAM     | Team Group 2 x 8 GB DDR4 (DIMM_A2, DIMM_B2) |
| Storage | Kingston NV3 1 TB NVMe (SNV3S1000G), runs Kali Linux |
| Battery | CR2032 3V coin cell                      |

## 1. CMOS reset (Clear RTC)

The jumper is a 2-pin header labelled `CLRTC`, on the bottom edge of the board, **just left of the `USB_12` header** (between `RGB_HEADER2` and `USB_12`). The case bottom makes it hard to see, so use a flashlight.

* Shut down the PC
* Turn the PSU switch off and **unplug the power cable** (important)
* Short the two `CLRTC` pins with a metal screwdriver for about 5–10 seconds
* Plug the power back in and turn the PSU on
* Boot and press `DEL` (or `F2`) to get into the BIOS

All BIOS settings go back to factory defaults.

## 2. Check the BIOS (EZ Mode)

The UEFI BIOS Utility opens in **EZ Mode**. Check that everything is detected:

* CPU: Ryzen 5 5600GT, 3600 MHz
* Memory: 16384 MB, both sticks show up under **DRAM Status**
* Storage: `M.2: KINGSTON SNV3S1000G (1000.2GB)`
* Boot Priority: `kali (M.2: KINGSTON SNV3S1000G)`