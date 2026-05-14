# Users
The **[[User Guide]]** is here!

# Developers
Building the firmware primarily uses the [PlatformIO](https://docs.platformio.org/en/latest/core/installation/methods/installer-script.html) toolchain. 

- Run `pio run` from the repo root to build both default targets: app & bootloader.
  - The app build runs `tools/makesyx.py` and writes a `*.syx` file for the MIDI bootloader.
  - You'll also get a combined app+bootloader HEX file for upload with an ISP tool.
- You might have to run `pip install intelhex` once locally, possibly using `~/.platformio/penv/Scripts/pip`.
- You might need to use `pio run -t clean` after making code changes, to ensure freshness.

### Arduino IDE (optional)
Install [Arduino IDE](https://www.arduino.cc/en/software) and [Teensyduino](https://www.pjrc.com/teensy/td_download.html) (adds Teensy boards). Open `src/src.ino`, set **Tools → Board → Teensy++ 2.0** and CPU speed 4 MHz, then compile. Use the script `tools/hex2sysex.py` to convert the compiled `firmware.hex` file to SysEx data for the MIDI bootloader.

## Forks

If you fork the repo and _enable GitHub Actions workflows_ on your fork, the server will build it for you when code changes are pushed. Anyone logged in to GH can [download the artifact files](https://github.com/djphazer/OS-303/actions/workflows/firmware.yml).

Keep an eye on the [**SuperOS-303**](https://github.com/bjornlustic/SuperOS-303) project - it lives up to the name!