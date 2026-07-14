# Direwolf_Adjustments
Linux changes to get direwolf to work after every boot Direwolf + Digirig Lite + BTECH UV-Pro Setup Notes
## 1. Installed Direwolf with CM108 PTT support
Verified Direwolf was built with:
Includes optional support for: gpsd cm108-ptt
- Check with:
- `direwolf -h | grep -i cm108`
- If cm108-ptt is missing, install/build Dire Wolf with CM108 PTT support enabled.

## 2. Configured Dire Wolf audio and PTT
- File: ~/direwolf.conf, Important lines:
  - ADEVICE plughw:3,0
  - CHANNEL 0
  - MODEM 1200
  - PTT CM108 
- Notes:
    - ADEVICE points to the Digirig USB audio interface. 
    - PTT CM108 enables the Digirig GPIO PTT control. 
    - The card number (3) may change between computers. A future improvement would be creating a fixed ALSA name. 

## 3. Added user to the audio group
The user account needs access to audio devices.
- Check:
   - `groups`
   - The account should include:
   - `audio`
   - If needed:
   - `sudo usermod -aG audio $USER`
   - `Log out/in afterward.`

## 4. Fixed Digirig CM108 HID permissions with udev
- This was the key permanent fix.
- The Digirig Lite contains two USB functions:
    - 1. USB Audio 
    - 2. CM108 HID GPIO PTT control 
- The HID device was not getting persistent permissions after reboot.
- The Digirig HID identity was found:
  - `Vendor ID: 0d8c`
  - `Product ID: 0012`
- Created:
`- sudo nano /etc/udev/rules.d/99-digirig.rules`
- Added:
- `SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0012", MODE="0660", GROUP="audio"`
- Reloaded udev:
- `sudo udevadm control --reload-rules`
- `sudo udevadm trigger`
-  Then unplugged/reconnected the Digirig.`

## 5. Verified the Digirig HID device
- Find the device:
- `ls -l /dev/hidraw*`
- Identify it: 
  - `udevadm info -a -n /dev/hidrawX | grep -m 5 -E "idVendor|idProduct"`
  - Expected:
  - ATTRS{idVendor}=="0d8c"
  - ATTRS{idProduct}=="0012"
  - Expected permissions:
  - crw-rw---- 1 root audio
- Important:
- Do not assume it will always be /dev/hidraw3.
- Linux may assign:
    - hidraw0 
    - hidraw1 
    - hidraw2 
    - hidraw3 
- depending on USB enumeration order.
- The udev rule follows the hardware, not the device number.

## 6. PipeWire conflict investigation
- The Digirig audio device was being grabbed by PipeWire:
- Example:
- `/dev/snd/pcmC3D0p pipewire`
- This caused:
  - Could not open audio device plughw:3,0
  - Device or resource busy
  - The solution was to reserve the APRS audio device for Direwolf.
  - (We did not end up needing a PipeWire blacklist rule because after correcting the setup and restarting, Direwolf could access the device.)

## 7. Verification commands for a new installation
- After installing on another computer, check:
  - USB devices
  - `lsusb`
  - Look for:
  - 0d8c:0012 C-Media Electronics
- Audio devices
  - `aplay -l`
  - `arecord -l`
- HID devices
  - `ls -l /dev/hidraw*`
- Digirig identity
  - `udevadm info -a -n /dev/hidrawX | grep -m 5 -E "idVendor|idProduct"`
- Run Direwolf
  - `direwolf`
- Successful output should include:
- Audio device for both receive and transmit
- Using /dev/hidrawX GPIO 3 for channel 0 PTT control.

- The "minimum install checklist" for another computer
    - 1. Install Dire Wolf with CM108 support. 
    - 2. Add user to audio group. 
    - 3. Create `/etc/udev/rules.d/99-digirig.rules`. 
    - 4. Reload `udev`. 
    - 5. Configure direwolf.conf:
      -  `ADEVICE plughw:X,0`
      -  `PTT CM108`
    - 6. Verify with Direwolf startup messages.
