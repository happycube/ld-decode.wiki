(Note: WIP, not complete _or_ reviewed!)

## Framing Overview

Common background for both NTSC and PAL:

- A normal line starts with a 4.7usec HSYNC pulse, followed by the front porch and color burst, ending with the back porch.
- The vertical sync period begins and ends with equalization pulses, which are essentially half-lines.  The HSYNC pulse is 2.3usec for NTSC, 2.35 for PAL.
- The main vertical sync pulses are basically the inverse of the equalization pulses.

Interlaced fields within a frame can be differentiated by the placement of equalization pulses relative to the first and last picture lines.

Field ordering and line number counting gets very confusing, especially since PAL and NTSC handle it completely differently.

### NTSC

Line numbering starts with the equalization pulse one line after the last regular HSYNC.

### PAL

Line numbering starts with the first vertical sync pulse.


## References

- CCIR 624-4: https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-BT.624-4-1990-PDF-E.pdf
(includes data for both NTSC and PAL framing)

