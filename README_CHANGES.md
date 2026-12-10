# Changes in can4vscp-vilnius

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Documentation: removed docs/start.md, an old start page with broken links that was not in the menu
- Documentation: replaced dead links and restored missing pictures

## v1.1.0 - 2026-12-09

- Build with XC8 v4.00 (was XC8 1.21). The peripheral library (plib) is not part of newer XC8 versions: the Timer0, A/D converter, data EEPROM and other functions the firmware used are now in xc8-compat.c. They do what the plib functions did, with the same constants
- The interrupt routine is now at the high priority vector (0x808 behind the bootloader). Interrupt priorities are not enabled, so all interrupts go there; before, the routine was at the low priority vector and was reached by running through empty flash
- On the PIC18F26K80 the ECAN receive flags are read from PIR5 (the PIC18F2580 has them in PIR3)
- vscp-firmware.c and its headers are taken from vscp-firmware/src (the common folder was renamed); the old vscp-firmware/pic/common folder is no longer on the include path, because its inttypes.h conflicts with the compiler's
- Fixed firmware bugs: decision matrix flags read from the originating address byte, page 2 (decision matrix) writes checked page 3, page 1 EEPROM overlap (channel 3 event class, now after the decision matrix), A/D value registers writable, alarm zone/subzone, alarm status bits (now bit 1 low, bit 2 high as in the manual), measurement float sent little endian and read LSB first, class bit 8 added 512, I/O value data coding, Sync only for sensor index 0xF_, I/O direction not set at start, high alarm hysteresis wrap, decision-matrix CAN filter read from the wrong EEPROM and built wrongly.
- Fixed measurement data coding in events.md, duplicate remote variable rows and a duplicate abstraction name in the MDF.
- Corrected spelling in documentation, MDF and comments, the CAN4VSCP bus name and mailto links.
- Updated license to CERN (0d5865e)
- Fixed cover page (6f6c2e4)
- Cleanup (df59896)
- Moved documentation to Markdown (f230ff4)
- Added missing nojekyll (33f3fbd)
- Added new manual skeleton (49988a2)
- Updated readme to have the same info as other can4vscp modules (2880076)
- Changed license to MIT (9354a7c)
- Adopted files to new naming convention (3e9c1df)
- Converted schemas to KiCad (3d3fa06)
- DM on page 3 in header is wrong, should be 2 (30add5f)
- Updated MDF version (55cc534)
- DM matrix pointer to register page 3 should be 2 (d887372)
- Fixed errors in mdf (e7663e6)
- Updated firmware (477fe52)

## v1.04 - 2020-05-15

- init timeout set to 2500 ms (5ff7da9)
- Updated paths for firmware, picture and manual (5703bc8)
- Added new link to bit timing (f32ff54)
- RA4 set to input to prevent collision with VCAP circuits in PIC18F2580. Brown out raised to maximum (3V & 4.6V). Valuable input from Anders Forsgren, AJE Electronics AB. (2f73abb)
- Changed value of C14 to 10uF (e929abc)
- Delete Vilnius.X.production.hex (ed0b368)
