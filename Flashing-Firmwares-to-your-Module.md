# How to Flash a UF2 Firmware file to your module

The following instructions are to help with the installation of a new firmware onto your device.

## UF2 Files
The KO Clock, same as all RP2040-using modules, accept firmwares in the [UF2 Format](https://makecode.com/blog/one-chip-to-flash-them-all). In short, it's a very convenient method of firmware flashing that's resilient, user-friendly, and doesn't require any external tools or hardware.


## Installation Steps
***:warning: IMPORTANT: Be careful not to plug in any eurorack-level signals while the module isn't powered by the rack! :warning:***

- **Step one:** Download the firmware
  - Start by heading to the [Release Page](https://github.com/PlutonModular/KO-Clock-FW/releases) and downloading the most recent firmware version
- **Step two:** Plug the module into your computer
  - The KO Clock's USB port is on the back, as a standard USB-C port on the AORTA board, you may have to carefully pop the module out of the case to access it. If you do this, it's best to leave the rack powered off during the update process. (or better yet, just unplug the module and take it to the computer)
- **Step three:** Hit the reset button on the AORTA board
  - This is the only button on the back of the module
  - If the module has an alternate firmware or something unfortunate has occurred and the module is softlocked, you can hold down the button while plugging it into USB to force it into firmware mode.
- **Step four:** Drag the file over!
  - The module should pop and like a portable storage device (wow!)
  - Simply drag the .UF2 file into the root of the device, and it will disconnect and load the new firmware! :smile: 
- Remember that the module will not be fully functional without being plugged into a powered rack, so if it seems like it's not working, that's probably why.