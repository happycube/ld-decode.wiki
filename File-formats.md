# ld-decode.py

The ld-decode.py application accepts RF capture input in '10-bit packed' format.  This is a bit-stream of 10-bit unsigned integers produced by the Domesday Duplicator's capture GUI (typically with the .lds file extension).  The input bit-stream is expected to be the raw LaserDisc RF captured at 40 Million Samples Per Second (MSPS) with each sample being 10-bits.

The output from ld-decode.py is a stream of 16-bit unsigned values; each value representing a single grey-scale value.  The file extension used by ld-decode is .tbc for both NTSC and PAL decodes.

PAL output is 1135x625 16-bit values.

NTSC output is 910x525 16-bit values.

The 16-bit greyscale values used by the output format are scaled representations of the standard 8-bit digital component values (i.e. an 8-bit right shift of the value will provide the standard 8-bit digital component intensity values).

# ld-comb-pal and ld-comb-ntsc

The NTSC and PAL comb filters accept .tbc files from the ld-decode.py application and produces a raw RGB bit-stream with 16 bits per color value in the order RGB16-16-16 giving 48-bits per pixel.  The file extension is .rgb (and can be used by applications such as ffmpeg by specifying the raw RGB format with a depth of 16.

# Example file sizes

The following file sizes show the typical disc usage consumed by an end-to-end capture and decode of a LaserDisc.  Individual decodes will vary from disc-to-disc:

* NPE - PAL CAV disc with 54348 frames
* NPE - LDS (RF Capture 40MSPS 10-bit packed) = 109.4GB
* NPE - TBC (Indexed16) = 77.1GB
* NPE - PCM (48K little Endian 16-bit signed) = 417.4MB
* NPE - RGB (RGB 16-16-16) = 175.6GB
* NPE - AVI (36min 13sec mp4) = 4.1GB

# FLAC compression

In rev6, ld-decode fully supports FLAC compressed files via the ld-ldf-reader helper program, which uses libavcodec/libavformat (i.e. ffmpeg).  Files can be suffixed with .raw.oga as shown here, or .ldf.  Eventually (but not yet!) the audio sample rate will represent the sampling frequency in khz (i.e. 40khz = 40msps)

(compression_level 11 takes about twice as long as level 5, and produces 6-7% smaller files.)

The following commands can be used to perform FLAC compression of .lds files (produced by the capture application):

encode: 

`dddconv -u -i ralf.lds |  ffmpeg -f s16le -ar 40k -ac 1 -i - -compression_level 11 ralf.raw.oga`

decode: 

`ffmpeg -i ralf.raw.oga -f s16le -c:a pcm_s16le - | dddconv -p -o ralf.lds`

Encode w/FLAC app (may cause data corruption):

`dddconv -u -i ralf.lds | ffmpeg -f s16le -ar 40k -ac 1 -i - -acodec flac -compression_level 11 ralf.raw.oga`

Decode w/FLAC app (may cause data corruption):

`flac -d --force-raw-format --endian=little --sign=signed --output-name=- ralf.oga | dddconv -p -o ralf.oga.lds`

Note: the dddconv application is part of the Domesday Duplicator GUI (so you will need to download and install it from the Domesday Duplicator [github](https://github.com/simoninns/DomesdayDuplicator). It is recommended to use md5 checksumming to ensure that FLAC compression works successfully.