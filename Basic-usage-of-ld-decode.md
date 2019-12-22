# Decoding a raw RF LaserDisc sample

The following command example shows how to process a LaserDisc RF image (.lds file).  This command demodulates the sample, separates it into fields and then performs a digital time-base correction.  The output file is suitable for use with a comb-filter included in the tools subdirectory:

`python3 ld-decode.py input.lds output -s 1 -l 25`

`python3 ld-decode.py input.lds output --start 1 --length 25`

`python3 ld-decode.py input.lds output --pal -start 1 --length 25`

The syntax is input-file, output-file, start-offset (in frames) and frames-to-decode.  So the example above starts at the beginning of the input file and processes 25 frames.  Note that ld-decode.py automatically adds the .tbc extension to the output video file.

For NTSC disks, the default black level is 7.5IRE (used on US disks).  For Japanese disks which use 0 IRE, set the --NTSCJ option.  (On some LD players, --NTSCJ is called D-EXT)

Note that, if you would like to redirect the output from ld-decode to a log file you can use the following syntax:

`python3 -u ld-decode.py [decode options] 2>&1 | tee ld-decode.log`

In addition to the video file, the ld-decode.py command will also output a .pcm file containing the analog audio information (if present).  The .pcm audio output file is a raw PCM in 16-bit, 48KHz, 2 channel, little-endian format sound file.

When processing a .lds file into .tbc ld-decode will also produce a .tbc.json file containing JSON metadata used by the ld-decode-tools (in the tools/ directory) when further processing the output.

You can view the raw field output from ld-decode.py using the 'display' command:

NTSC: `display -size 910x263 -depth 16 gray:output.tbc`

PAL: `display -size 1135x313 -depth 16 gray:output.tbc`

## Other lddecode options
### Seeking
The --seek (-S) option attempts to seek to an exact frame #.  (--start is currently still used in conjunction for the starting raw location, and can be helpful when seeking in a full disk.)

### EFM
EFM (digital data/audio decoding) is selected by default.  Use --noEFM to disable EFM output when not required.

### Analogue Audio
Analogue audio is selected by default.  Use --daa to disable analogue PCM audio when not required.

### Video drop-out detection
Video drop-out detection is enabled by default.  Use --noDOD to disable when not required.

### Halt on lead-out
By default ld-decode will stop decoding when a lead-out field is detected (typically found at the end of a disc).  Use --ignoreleadout to disable this check.

# Comb filter

To process the output file from ld-decode.py into a raw RGB file use the following command:

`ld-chroma-decoder outputntsc.tbc outputntsc.rgb`

Use the --help option for more options.  Pipes are supported for both input and output.

Afterwards, you can view the raw RGB output from the comb filter using the following command:

NTSC: `display -size 760x488 -depth 16 rgb:output.rgb`

PAL: `display -size 928x576 -depth 16 rgb:output.rgb`

# Converting the RGB output into standard format pictures and video

To convert NTSC video into a series of PNG frames use the following example command:

`convert -size 760x488 -depth 16 rgb:outputntsc.rgb ~/decodeout/frame$i.png`

The example is similar for PAL:

`convert -size 928x576 -depth 16 rgb:outputpal.rgb ~/decodeout/frame$i.png`

# CX Decoder

_NOTE: cx-expander.py is still in an alpha state.  Quality and performance should improve in rev7_

The rev6 version of the CX decoder uses standard input/output exclusively, works with the 44.1khz .pcm output from ld-decode, and has no options.

`python3 cx-expander.py < in.pcm > decoded.pcm`