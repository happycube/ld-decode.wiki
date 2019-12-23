# Overview

The following is a series of notes about how to use ffmpeg to convert the output from ld-decode (and the ld-decode comb filter) into usable video that can be watched using any compatible video player such as VLC.

# NTSC video formats

Somebody who uses NTSC should really write this section...  Feel free to volunteer!

Some form of interlaced mp4 format (used in the ralf decode example):

`ffmpeg -f s16le -ar 44.1k -ac 2 -i ralf.dig.pcm -f rawvideo -r 30000/1001 -pix_fmt rgb48 -s 760x488 -i ralf.rgb -b:v 15000k -aspect 4:3 -vcodec mpeg4 -flags +ilme+ildct ralf.avi`

Another example... Using YUV color-space conversion (but otherwise lossless):

`ld-chroma-decoder -qf ntsc2d input.doc.tbc | ffmpeg -f rawvideo -r 30000/1001 -pix_fmt rgb48 -s 760x488 -i - -f s16le -r 44.1k -ac 2 -i input.efm.pcm -vcodec ffv1 -acodec flac -compression_level 11 -pix_fmt yuv444p -aspect 4:3 output.mkv`

You could also use yuv420p for smaller files (with less color-space resolution).

If you want to ivtc (inverse telecine) it straight, add -vf fieldmatch=order=tff:field=bottom,decimate

Decode and deinterlace (with 60p output):

`ld-dropout-correct --output-json demo.doc.tbc.json demo.tbc | ld-chroma-decoder -l 6938 --input-json demo.tbc.json -qf ntsc2d - | ffmpeg -f rawvideo -r 30000/1001 -pix_fmt rgb48 -s 760x488 -i - -f s16le -r 44.1k -ac 2 -i demo.efm.pcm -vcodec ffv1 -acodec flac -compression_level 11 -vf yadif=mode=send_field:parity=tff,mcdeint=parity=0 -pix_fmt yuv422p -aspect 4:3 -shortest demo.yadif.mcdeint.mkv -y`

vapoursynth script (for qtgmc alone):

`import vapoursynth as vs

import havsfunc as haf

core = vs.get_core()

clip = core.ffms2.Source(source='demo.mkv')

clip = haf.QTGMC(clip,Preset='slow',TFF=True)

clip.set_output()`

