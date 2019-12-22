# ld-decode.py

The ld-decode.py application accepts RF capture input in '10-bit packed' format.  This is a bit-stream of 10-bit unsigned integers produced by the Domesday Duplicator's capture GUI (typically with the .lds file extension).  The input bit-stream is expected to be the raw LaserDisc RF captured at 40 Million Samples Per Second (MSPS) with each sample being 10-bits.

The output from ld-decode.py is a stream of 16-bit unsigned values; each value representing a single grey-scale value.  The file extension used by ld-decode is .tbc for both NTSC and PAL decodes.

PAL output is 1135x625 16-bit values.

NTSC output is 910x525 16-bit values.

The 16-bit greyscale values used by the output format are scaled representations of the standard 8-bit digital component values (i.e. an 8-bit right shift of the value will provide the standard 8-bit digital component intensity values).

# ld-chroma-decoder

The NTSC and PAL chroma-decoders (a.k.a. comb filters) accept .tbc files from the ld-decode.py application and produces a raw RGB bit-stream with 16 bits per color value in the order RGB16-16-16 giving 48-bits per pixel.  The file extension is .rgb (and can be used by applications such as ffmpeg by specifying the raw RGB format with a depth of 16.

# Example file sizes

The following file sizes show the typical disc usage consumed by an end-to-end capture and decode of a LaserDisc.  Individual decodes will vary from disc-to-disc:

* NPE - PAL CAV disc with 54348 frames
* NPE - LDS (RF Capture 40MSPS 10-bit packed) = 109.4GB
* NPE - TBC (Indexed16) = 77.1GB
* NPE - PCM (48K little Endian 16-bit signed) = 417.4MB
* NPE - RGB (RGB 16-16-16) = 175.6GB
* NPE - AVI (36min 13sec mp4) = 4.1GB

# FLAC compression

ld-decode fully supports FLAC compressed files as input.  Files can be suffixed with .raw.oga as shown here, or .ldf.  ld-decode will automatically uncompress the input file during processing.

(compression_level 11 takes about twice as long as level 5, and produces 6-7% smaller files.)

There is a script in the ld-decode/scripts directory for performing compression of .lds files.  Simply use:

```
ld-compress.sh <filename>.tbc
```

This script will write a .ldf compressed version of the .lds file to the same directory as the original .lds file.