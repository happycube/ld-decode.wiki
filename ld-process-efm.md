## ld-process-efm
This application processes the .efm output from ld-decode into either digital audio or data.  The application implements both audio and data error detection and correction.  Audio output is a stereo 44.1KHz 16-bit PCM file.

Syntax:

ld-process-efm \<options> \<input EFM file name> \<output data file name>
  
```
Options:
  -h, --help             Displays help on commandline options.
  --help-all             Displays help including Qt specific options.
  -v, --version          Displays version information.
  -d, --debug            Show debug
  -q, --quiet            Suppress info and warning messages
  -c, --conceal          Conceal corrupt audio data (default)
  -s, --silence          Silence corrupt audio data
  -g, --pass-through     Pass-through corrupt audio data
  -p, --pad              Pad start of audio from 00:00 to match initial disc
                         time
  -b, --data             Decode F1 frames as data instead of audio
  -t, --time             Non-standard audio decode (no time-stamp information)
  --debug-efmtof3frames  Show EFM To F3 frame decode detailed debug
  --debug-syncf3frames   Show F3 frame synchronisation detailed debug
  --debug-f3tof2frames   Show F3 To F2 frame decode detailed debug
  --debug-f2tof1frame    Show F2 to F1 frame detailed debug
  --debug-f1toaudio      Show F1 to audio detailed debug
  --debug-f1todata       Show F1 to data detailed debug

Arguments:
  input                  Specify input EFM file
  output                 Specify output file

```

CLI options:
* Audio
  * Conceal corrupt audio data - Attempts to conceal corrupt audio data using the concealment type selected in the following section
  * Silence corrupt audio data - Silences any corrupt samples
  * Pass-through corrupt audio data - Passes any corrupt samples through to the output as-is
* Concealment type
  * Linear interpolation - Interpolates between last-good and next-good samples to conceal errors
* Options
  * Pad start of audio from 00:00 to match initial disc time - Pads the start of the input sample to ensure the output starts from the 00:00 time of the disc.  Useful for assembling partial captures.
  * Decode F1 frames as audio - Decode F1 frames as audio data
  * Decode F1 frames as data - Decode F1 frames as data
  * Non-standard audio decode (no time-stamp information in input EFM)
* Detailed debugging for development
  * EFM to F3 Frame debug
  * F3 and section debug
  * F3 to F2 Frame decoding debug
  * F2 to F1 Frame decoding debug
  * F1 Frame to audio samples debug
  * F1 Frame to data sector debug

