# TestStand firmware

Firmware releases for the TestStand wireless rocket motor test stand
(Controller and Sample Box).

**Install page: https://robertdehate.github.io/TestStand-firmware/**

- **Controller** (Heltec Vision Master E290): install from the page in Chrome or Edge on a computer.
- **Sample Box** (Adafruit Feather RP2040 RFM): download the `.uf2` from the page, hold BOOT while
  plugging in USB, and drag the file onto the RPI-RP2 drive.

Always update both units to the same version. After an update both units start on radio
channel 0. Never update with an igniter connected, and do a test-light check before the next
live firing.

This repository only holds the released firmware files and the install page.
