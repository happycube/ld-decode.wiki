# Decoding a raw RF LaserDisc sample

The following command example shows how to process a LaserDisc RF image (.lds file).  This command demodulates the sample, separates it into fields and then performs a digital time-base correction.  The output file is suitable for use with a comb-filter included in the tools subdirectory:

`python3 ld-decode.py input.lds output -s 1 -l 25`

`python3 ld-decode.py input.lds output --start 1 --length 25`

`python3 ld-decode.py input.lds output --pal -start 1 --length 25`

The syntax is input-file, output-file, start-offset (in frames) and frames-to-decode.  So the example above starts at the beginning of the input file and processes 25 frames.  Note that ld-decode.py automatically adds the .tbc extension to the output video file.

Note that, without --pal specified the input video source is expected to be NTSC (US) with a black level of 7.5IRE.  To process a Japanese NTSC disc (NTSC-J) use the command option --NTSCJ to set the expected black level to 0IRE.

In addition to the video file, the ld-decode.py command will also output a .pcm file containing the analog audio information (if present).  The .pcm audio output file is a raw PCM in 16-bit, 48KHz, 2 channel, little-endian format sound file.

When processing a .lds file into .tbc ld-decode will also produce a .tbc.json file containing JSON metadata used by the ld-decode-tools (in the tools/ directory) when further processing the output.

You can view the raw output from ld-decode.py using the 'display' command:

NTSC: `display -size 910x525 -depth 16 gray:output.tbc`

PAL: `display -size 1135x625 -depth 16 gray:pal2.tbc`

## Other lddecode options
### Seeking
The -S option attempts to seek to an exact frame #.  (-s is currently still used in conjunction for the starting raw location, and can be helpful when seeking in a full disk.)

# Comb filter
## NTSC
To process the output file from ld-decode.py into a raw RGB file use the following command (for a 2D filter):

`ld-comb-ntsc outputntsc.tbc outputntsc.rgb`

or the following command for a 3D filter:

`ld-comb-ntsc --filterdepth 3 outputntsc.tbc outputntsc.rgb`

You can view the raw RGB (NTSC) output from the comb filter using the following command:

`display -size 754x482 -depth 16 rgb:output.rgb`

## PAL
To process the output file from ld-decode.py into a raw RGB file use the following command (for a 2D filter):

`ld-comb-pal outputpal.tbc outputpal.rgb`

You can view the raw RGB (PAL) output from the comb filter using the following command:

`display -size 922x572 -depth 16 rgb:output.rgb`

# Converting the RGB output into standard format pictures and video

To convert NTSC video into a series of PNG frames use the following example command:

`convert -size 754x482 -depth 16 rgb:outputntsc.rgb ~/decodeout/frame$i.png`

The example is similar for PAL:

`convert -size 922x572 -depth 16 rgb:outputpal.rgb ~/decodeout/frame$i.png`

