# Overview

The following is a series of notes about how to use ffmpeg to convert the output from ld-decode (and the ld-decode comb filter) into usable video that can be watched using any compatible video player such as VLC.

Information is compiled from a number of sources; however the project would like to thank Stephen Neal for his valuable advice on this subject.

# PAL video formats

The following text uses the EBU standard descriptions for video formats wherever possible.  So PAL SD interlaced video is written as 576/i25 - whereas (in earlier descriptions) it was typically described as 576/50i.

In the EBU notation, if the letter is first then the following number is always frames. If the letter is last then the number is either fields (for interlaced video) or frames (for progressive video).

So, for example, PAL SD progressive film source is 576p25 2:2-ed in a 576i25 frame - but that would have been described as 576/25p in a 576/50i signal in the old format.

PAL SD progressive deinterlaced is 576p50 (which isn't a broadcast standard outside of Australia...) however, 576p50 is a lot easier for computers to handle than 576i25 as it removes the need for them to deinterlace - which many PC based players often can't do, or don't do well.

# Conversion of PAL video using ffmpeg

To convert RGB48 (aka RGB 16-16-16) to playable video you need to do two or three things in ffmpeg.

1. Telling ffmpeg about the input format
2. Telling ffmpeg if/how you want to process the video (deinterlace, 3:2 removal etc.)
3. Telling ffmpeg the required output format

These three subjects are covered in more detail below.

## Telling ffmpeg about the input format

`ffmpeg -f rawvideo -r 25 -pix_fmt rgb48 -s 928x576 -i "input.rgb"`
This will take a PAL 'input.rgb' source - tell it the source is raw video, at 25 frames per second, in RGB48 format and 928x576 resolution

## Telling ffmpeg if/how you want to process the video

`-vf "w3fdif=complex:all"` (or `-filter:v "w3fdif=complex:all"` in the new nomenclature) will do a BBC R&D Weston 3-field deinterlace - taking the 576i25 (i.e. 50 x 288 line fields sampled 1/50th second apart) and create a 576p50 (i.e. 50 x 576 line frames)  Complex forces it to use the complex VT co-efficients, all forces it to deinterlace all frames (not just those flagged as interlaced - which the rawvideo won't be)  This is only required if you want to avoid your display solution deinterlacing.

if you want to scale to a standard resolution you can do this with `-vf "scale=768:576"` or you can do a pad and scale to 720 x 576 standard SD video resolution (TBC as I need to work out exact options to this as 4:3 analogue video should be in the central 702x576 area within a 720x576 frame, but a quick and dirty would be to ignore the 9 samples of blanking each side and scale to 720x576 using `-vf "scale=720:576"`

If you keep things interlaced then you may need a `-vf "scale=interl=1"` in the path to ensure 4:2:0 interlace aware chroma scaling.

## Telling ffmpeg the required output format

`-pix_fmt yuv420p -vcodec libx264 -crf 0 -aspect 768:576 'colourbars.mp4'`

h.264 using the x264 encoder is a good solution for playback on consumer devices (it's the Blu-ray format and used for HDTV in most of Europe)  For compatibility with consumer video devices you need to go from 4:4:4 16bit to 4:2:0 8-bit - which `-pix_fmt yuv420p` will flag. 

`-vcodec libx264` (or `-c:v libx264 `in new nomenclature) will signal to use the x264 codec.  -crf = constant rate factor.  0 is mathematically lossless, 18 is deemed near-transparent and visually close-to-lossless.  Default is 23. (Order of magnitude - decreasing crf by 6 doubles file size, increasing crf by 6 halves file size approx)

`-aspect 768:576`  This flags the display aspect ratio as square pixel 'PAL' but leaves the video as 928x576 within the codec. It's then up to the player to handle the scaling.  I keep the vertical resolution the same to avoid a vertical scale.   Effectively the two different figures let the player calculate the pixel aspect ratio - as its non-square for most SD video formats - 4fsc and Rec.601 4:3 or 16:9.

If you haven't deinterlaced to 50p with a deinterlacer and want native interlaced output then :

`-pix_fmt yuv420p -vcodec libx264 -crf 0 -flags +ildct+ilme -aspect 768:576 'colourbars.576i.mp4'`

The `-flags +ildct+ilme` force x264 to encode native interlaced (using interlaced DCT and motion estimation) rather than progressive.

# Complete ffmpeg examples

## Encode without deinterlacing

To encode mp4 video without deinterlacing (note that the '-top 1' switch tells ffmpeg that the video is first field first; this hint is required for players to correctly de-interlace the video during playback.  If the original LaserDisc is second field first, this switch should be removed) :

`ffmpeg -f rawvideo -r 25 -pix_fmt rgb48 -s 928x576 -i "input.rgb"  -pix_fmt yuv420p -top 1 -vcodec libx264 -crf 18 -flags +ildct+ilme -aspect 768:576 "output.576i25.mp4"`

To add PCM analogue audio to the encoding add the following parameters before the initial -f in the command above:

`-f s16le -ar 44.1k -ac 2 -i input.pcm`

In order to comb-filter the .tbc file and combine analogue sound (pcm) with the video, use the following command line:

`ld-chroma-decoder input.tbc | ffmpeg -f s16le -ar 44.1k -ac 2 -i input.pcm -f rawvideo -r 25 -pix_fmt rgb48 -s 928x576 -i - -pix_fmt yuv420p -top 1 -vcodec libx264 -crf 18 -flags +ildct+ilme -aspect 768:576 output.576i25.mp4`

For upload to YouTube it is recommended to scale the video to 4:3 1536x1152 to prevent YouTube's own re-encoding from badly degrading the image quality.  An example command is as follows:

`ld-chroma-decoder input.tbc | ffmpeg -f s16le -ar 44.1k -ac 2 -i input.pcm -f rawvideo -r 25 -pix_fmt rgb48 -s 928x576 -i - -pix_fmt yuv420p -top 1 -vcodec libx264 -vf scale=1536x1152:flags=lanczos -crf 16 -flags +ildct+ilme -aspect 768:576 output.YT.mp4`

## Encode with deinterlacing

`ffmpeg -f rawvideo -r 25 -pix_fmt rgb48 -s 928x576 -i "input.rgb" -vf "w3fdif=complex:all" -pix_fmt yuv420p -vcodec libx264 -crf 18 -aspect 768:576 "output.576p50.mp4"`

In order to comb-filter the .tbc file, deinterlace with w3fdif, combine analogue sound (pcm) with the video, use the following command line:

`ld-chroma-decoder input.tbc | ffmpeg -f s16le -ar 44.1k -ac 2 -i input.pcm -f rawvideo -r 25 -pix_fmt rgb48 -s 928x576 -i - -vf "w3fdif=complex:all" -pix_fmt yuv420p -vcodec libx264 -crf 18 -aspect 768:576 "output.576p50.mp4"`

Note: you can use -c:v instead of -vcodec and -filter:v instead of -vf as recommended by the new ffmpeg standards.

In order to comb-filter the .tbc file, deinterlace with bwdif, combine analogue sound (pcm) with the video, use the following command line (note: bwdif has motion detection so seems to work better with mixed-source IV LaserDisc output):

`ld-chroma-decoder input.tbc | ffmpeg -f s16le -ar 44.1k -ac 2 -i input.pcm -f rawvideo -r 25 -pix_fmt rgb48 -s 928x576 -i - -pix_fmt yuv420p -vcodec libx264 -vf "bwdif=1" -crf 16 -flags +ildct+ilme -aspect 768:576 output.576p50.mp4`

For upload to YouTube (with deinterlacing) it is recommended to scale the video to 4:3 1536x1152 to prevent YouTube's own re-encoding from badly degrading the image quality.  An example command is as follows:

`ld-chroma-decoder input.tbc | ffmpeg -f s16le -ar 44.1k -ac 2 -i input.pcm -f rawvideo -r 25 -pix_fmt rgb48 -s 928x576 -i - -pix_fmt yuv420p -vcodec libx264 -vf "bwdif=1,scale=1536x1152:flags=lanczos" -crf 16 -flags +ildct+ilme -aspect 768:576 output.YT.mp4`

## Bilingual or dual-mono sound
Some LaserDiscs provide bilingual/dual-mono sound. This is where the stereo audio is two independent mono tracks.  To map this correctly through ffmpeg use a command similar to the following:

`ffmpeg -i stereo.wav -map_channel 0.0.0 left.wav -map_channel 0.0.1 right.wav`
