# Overview

The following is a series of notes about how to use ffmpeg to convert the output from ld-decode (and the ld-decode comb filter) into usable video that can be watched using any compatible video player such as VLC.

# NTSC video formats

Somebody who uses NTSC should really write this section...  Feel free to volunteer!

Some form of interlaced mp4 format (used in the ralf decode example):
```
ffmpeg -f s16le -ar 44.1k -ac 2 -i ralf.dig.pcm -f rawvideo -r 30000/1001 -pix_fmt rgb48 -s 760x488 -i ralf.rgb -b:v 15000k -aspect 4:3 -vcodec mpeg4 -flags +ilme+ildct ralf.avi
```