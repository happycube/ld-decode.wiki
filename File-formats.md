# lddecode.py

The lddecode.py application accepts RF capture input in '10-bit packed' format.  This is a bit-stream of 10-bit unsigned integers produced by the Domesday Duplicator's capture GUI (typically with the .lds file extension).  The input bit-stream is expected to be the raw LaserDisc RF captured at 40 Million Samples Per Second (MSPS) with each sample being 10-bits.

The output from lddecode.py is a stream of 16-bit unsigned values; each value representing a single grey-scale value.  The file extension used by lddecode is .tbc for both NTSC and PAL decodes.

PAL output is 1052x610 16-bit values.

NTSC output is 844x505 16-bit values.

Note that the shortened PAL and NTSC scan-lines are due to the TBC automatically removing the sync-tip from the output (for both NTSC and PAL).  The line starts from the breezeway (meaning there is a 0.6us gap to the color-burst for NTSC and 0.9us for PAL).  The scan-line then continues to the beginning of the next sync-tip (the sync-tip start is determined by 50% of the sync-level and 0 IRE).

The 16-bit greyscale values used by the output format are scaled representations of the standard 8-bit digital component values (i.e. an 8-bit right shift of the value will provide the standard 8-bit digital component intensity values).

# comb-ntsc

The NTSC comb filter accepts .tbc files from the lddecode.py application and produces a raw RGB bit-stream with 16 bits per color value in the order RGB16-16-16 giving 48-bits per pixel.  The file extension is .rgb (and can be used by applications such as ffmpeg by specifying the raw RGB format with a depth of 16.