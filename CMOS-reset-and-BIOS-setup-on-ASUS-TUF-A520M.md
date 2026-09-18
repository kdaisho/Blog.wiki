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

## 3. RAM speed: enable D.O.C.P.

After the reset the RAM runs at the default **2400 MHz** because `D.O.C.P.` is `Disabled`.
The RAM can run faster than that, but only with its D.O.C.P. profile turned on.

* In EZ Mode, find **D.O.C.P.** (left side, below DRAM Status)
* Change `Disabled` to **D.O.C.P. Profile 1**
* `F10` Save & Exit
* Go back into the BIOS and check that the memory speed now matches the RAM's rated speed

> D.O.C.P. is ASUS's name for AMD memory profiles (like Intel XMP). Enable it again after every CMOS reset or battery swap.

## 4. Replace the CMOS battery (CR2032)

The battery socket (`BATTERY`) sits **right below the PCIe x16 slot**, so the graphics card has to come out first.

* Shut down, turn the PSU off and unplug the power cable
* Press the power button once to drain leftover power
* Lay the tower flat on its side
* Touch the metal case to discharge static
* Unplug the GPU power cables (if any) and remove the bracket screws on the back
* Press the **PCIe retention latch** at the end of the slot and lift the GPU straight out
* Push the small metal clip beside the battery. The CR2032 pops up
* Put in the new CR2032 with the **`+` side facing up**
* Put the GPU back in until the latch clicks, then screw the bracket and reconnect power cables
* Boot into the BIOS, then set the **date/time** and **D.O.C.P.** again

Pulling the battery wipes the BIOS settings, the same as a CMOS reset.