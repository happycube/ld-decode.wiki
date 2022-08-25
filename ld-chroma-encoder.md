## ld-chroma-encoder
This application does the opposite of ld-chroma-**de**coder: it reads a stream of RGB 16-16-16 frames, and encodes them into PAL or NTSC composite video, writing a TBC file as output. It's mostly useful for testing and development purposes -- for example, you can use it to generate TBC files from standard test videos, then look at the effects of decoding them with different options in ld-analyse or ld-chroma-decoder.

Syntax:

ld-chroma-encoder \<options> \<input RGB file name> \<output TBC file name> [\<output chroma TBC file name>]

Specify the input filename as `-` to make it read from standard input. 

```
Options:
  -h, --help                   Displays help on commandline options.
  --help-all                   Displays help including Qt specific options.
  -v, --version                Displays version information.
  -d, --debug                  Show debug
  -q, --quiet                  Suppress info and warning messages
  -c, --sc-locked              Output samples are subcarrier-locked. PAL only.
                               (default: line-locked)
  -f, --system <system>        Select color system, PAL or NTSC. (default PAL)
  --chroma-mode <chroma-mode>  NTSC only. Chroma encoder mode to use
                               (wideband-yuv, wideband-yiq, narrowband-q;
                               default: wideband-yuv)
  --no-setup                   NTSC only. Do not add 7.5 IRE setup (as in
                               NTSC-J)

Arguments:
  input                        Specify input RGB file (- for piped input)
  output                       Specify output TBC file
  chroma                       Specify chroma output TBC file (optional)
```
