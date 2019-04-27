(NOTE:  these are notes I'm taking before hopefully the last rewrite of this code, and will hopefully cover the design of said rewrite before this is done :) )

## Framing Overview

Common background for both NTSC and PAL:

- A normal line starts with a 4.7usec HSYNC pulse, followed by the front porch and color burst, ending with the back porch.
- The vertical sync period begins and ends with equalization pulses, which are essentially half-lines.  The HSYNC pulse is 2.3usec for NTSC, 2.35 for PAL.
- The main vertical sync pulses are basically the inverse of the equalization pulses.
- Interlacing/field order is determined by where the first and last equalization pulses are relative to their respective display lines.

### Terms

- #H - a multiple of the regular horizontal frequency.


## Standard-specific details

Field ordering and line number counting gets very confusing, especially since PAL and NTSC handle it completely differently.

### NTSC

- Line numbering begins with the equalization pulse 1H after the last display HSYNC.
- The first field has an EQ pulse at 9.5H.
  
For color NTSC, there is a 4 field sequence:  (table goes here) 

Field 1: First field, positive chroma phase at on even lines
Field 2: Second field, negative chroma phase at on even lines
Field 3: First field, negative chroma phase at on even lines
Field 4: Second field, positive chroma phase at on even lines

### PAL

- Line counting begins with the first vertical sync pulse.


There is an 8 field chroma burst sequence, but detecting that in ld-decode is not implemented yet.

## ld-decode rev5 implementation details

- For line counting purposes in ld-decode, the equalization pulses in the middle of a line (including/especially the one in the middle of the first/last displayed lines) are ignored.



## References

- CCIR 624-4: https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-BT.624-4-1990-PDF-E.pdf
(includes data for both NTSC and PAL framing)

- Video Demystified (1st edition is best for analog, but later ones are easier to get digitally...)


