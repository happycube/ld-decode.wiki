# Overview

The following is a series of notes about how to use ffmpeg to convert the output from ld-decode (and the ld-decode chroma-decoder) into usable video that can be watched using any compatible video player such as VLC.

# NTSC video formats

NTSC video is displayed at 29.97 frames per second, that is, 59.94 fields per second on television (each frame being made of two fields). Except for progressive 29.97 (commonly referred to as 30p) material, properly viewing it on modern displays will require some form of deinterlacing, and the form of deinterlacing required depends on the source.

The two most common formats would be 59.94i material (commonly called 60i) recorded with TV cameras, and telecined film material 23.976p (commonly called 24p) [pulled down in a 3:2 pattern](https://en.wikipedia.org/wiki/Three-two_pull_down) into 29.97i. Note that some material can have a combination of both.

To identify what kind of material you have, look for an object in motion, and examine the lines. If every frame has interlacing, then it is 59.94i.

![59.94i example](assets/ntscguide/60i.gif "59.94i")

If there are two frames with interlacing and three without, it is telecined.

![pulldown example](assets/ntscguide/pulldown.gif "Pulldown")

If you see no interlacing, it is 29.97p (this is not common).

# Deinterlacing and encoding 59.94i material with ffmpeg

59.97i material will look smoothest deinterlaced to 59.94p. Generally the best deinterlacer for this is QTGMC, which is an avisynth/vapoursynth script and is not available in ffmpeg.

A fair subtitute using ffmpeg-only filters is:

`ld-chroma-decoder input.tbc -qf ntsc2d - | ffmpeg -f rawvideo -r 30000/1001 -pix_fmt rgb48 -s 760x488 -i - -f s16le -r 44.1k -ac 2 -i input.efm.pcm -vcodec libx264 -preset slow -crf 16 -acodec flac -compression_level 8 -vf dedot=m=rainbows,yadif=mode=send_field:parity=tff,mcdeint=parity=0 -pix_fmt yuv420p -aspect 4:3 output.yadif.mcdeint.mp4 -y`

This will output a 59.94p h264 mp4 file. To output 29.97p, change `yadif=mode=send_field` to `yadif=mode=send_frame`

`dedot=m=rainbows` is a de-rainbowing filter, and should be removed when ld-chroma-decoder has improved NTSC decoding, as it may cause artifacts.


Pull-down material will look best restored to its original 23.976 framerate. This process is called inverse telecine, or IVTC for short. ffmpeg has an ivtc filter ported from avisynth and can do a fair job in most cases.

`ld-chroma-decoder input.tbc -qf ntsc2d - | ffmpeg -f rawvideo -r 30000/1001 -pix_fmt rgb48 -s 760x488 -i - -f s16le -r 44.1k -ac 2 -i input.efm.pcm -vcodec libx264 -preset slow -crf 16 -acodec flac -compression_level 8 -vf dedot=m=rainbows,fieldmatch=order=tff:field=bottom,decimate -pix_fmt yuv420p -aspect 4:3 output.ivtc.mp4 -y`

This will output a 23.976p h264 mp4 file.

If there are many messages stating that fields are still interlaced and you see interlaced lines in the output, try changing `order=tff:field=bottom` to different combinations of that and `order=bff:field=top` and/or add `,yadif` after decimate.

`dedot=m=rainbows` is a derainbowing filter, and should be removed when ld-chroma-decoder has improved ntsc decoding, as it may cause artifacts.

Caevat: not all telecined sources are easy to work with. If there was mishandling in the mastering process, there can be blending of fields, which is more difficult to restore. Such sources can be identified by transparent-looking interlace lines. Either treat it as 59.97i material, or see the vapoursynth examples below.

Some form of interlaced mp4 format (used in the ralf decode example) is show below:

![field-blended example](assets/ntscguide/blended.gif "blended")

# (Mostly) Lossless export

While ffmpeg's video filters are convenient, for better results, it can compress the video losslessly to be worked on with more powerful video software.

`ld-chroma-decoder -qf ntsc2d input.doc.tbc | ffmpeg -f rawvideo -r 30000/1001 -pix_fmt rgb48 -s 760x488 -i - -f s16le -r 44.1k -ac 2 -i input.efm.pcm -vcodec ffv1 -acodec flac -compression_level 11 -pix_fmt yuv444p -aspect 4:3 output.mkv`

This example will resample the video from rgb48 to 8-bit yuv444, then compress it losslessly with ffv1. replace `ffv1` with `huffyuv` for faster compression with larger file sizes.

# Advanced filtering with vapoursynth

Simple scripts for [vapoursynth](http://www.vapoursynth.com/), a powerful cross-platform video processing framework. Refer to the lossless export section above for getting your source ready for processing with vapoursynth..

For 59.94i material:

qtgmc.vpy:
```
import vapoursynth as vs
import havsfunc as haf
core = vs.get_core()
clip = core.ffms2.Source(source='input.mkv') # Specify input video here.
clip = haf.QTGMC(clip,Preset='slow',TFF=True)
#clip = clip[::2] # Un-comment for 29.97p output, otherwise leave commented for 59.94p
clip.set_output()
```

`vspipe qtgmc.vpy - -y | ffmpeg -i - -f s16le -r 44.1k -ac 2 -i input.efm.pcm -vcodec libx264 -preset slow -crf 16 -acodec flac -compression_level 8 -pix_fmt yuv420p -aspect 4:3 output.qtgmc.mp4 -y`


For pull-down material:

ivtc.vpy:
```
import vapoursynth as vs
core = vs.get_core()
clip = core.ffms2.Source(source='input.mkv') # Specify input video here.
clip = core.vivtc.VFM(clip,order=1,field=0) # If results are poor, try combinations between this and order=0,field=1.
clip = core.vivtc.VDecimate(clip)
clip.set_output()
```

`vspipe ivtc.vpy - -y | ffmpeg -i - -f s16le -r 44.1k -ac 2 -i input.efm.pcm -vcodec libx264 -preset slow -crf 16 -acodec flac -compression_level 8 -pix_fmt yuv420p -aspect 4:3 output.ivtc.mp4 -y`

Requires [havsfunc](https://github.com/HomeOfVapourSynthEvolution/havsfunc) and its dependencies. 


Field-blend restoration script:

deblend.vpy:
```
import vapoursynth as vs
import havsfunc as haf
clip = core.ffms2.Source(source='input.mkv') # Specify input video here.
clip = haf.QTGMC(clip,Preset='slow',TFF=True)
clip = haf.srestore(clip,frate=24.000/1.001,speed=-1,thresh=8) # Try frate=25 if the material might have original come from a PAL source.
clip.set_output()
```

`vspipe deblend.vpy - -y | ffmpeg -i - -f s16le -r 44.1k -ac 2 -i input.efm.pcm -vcodec libx264 -preset slow -crf 16 -acodec flac -compression_level 8 -pix_fmt yuv420p -aspect 4:3 output.deblended.mp4 -y`

Requires [havsfunc](https://github.com/HomeOfVapourSynthEvolution/havsfunc) and its dependencies. 