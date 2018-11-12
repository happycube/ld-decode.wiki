# NTSC

The available command line switches for the NTSC comb-filter are as follows:

## Essential switches:

-i    input filename

-o    output filename

-d    1, 2 or 3 (use 1d/2d/3d comb filtering)

-I    IRE level (7.5 for US, 0 for Japan - 0 is D-EXT)

## Other switches (possibly not working)

-c    Coring of 3D comb filter differences between frames (default 0, or 1.25 IRE in non-opticalflow mode)

-r    Range of 3D comb filter levels (default 0.5, or 5.5 IRE in non-OF mode).  Reduce this to as low as 0.1 for discs/sequences with a lot of motion/changes in the same luma area (i.e. JSC)

-R    non OF: Coring max when 2D comb filter difference is detected (default 2 IRE)
8-10IRE greatly reduces S&W comb artifacts, while producing some in the Ballerina scene (but less than if -c is raised to 8-10)

-B    B&W output

-f    use separate file for each frame

-p    Progressive CAV mode - uses white flag/frame # for pulldown

-l    debug selected line - extra diagnostic prints for that line, and blacks it out

-h    usage()

-8    RGB24 output (may not work)

-D    f_debug2d=true

-O    f_oneframe=true

-v    copy in VBI area in black and white.  Changes # of output lines from 480 to 505.

-b    ?

-n    noise reduction (0 off, 1 default, 5 used in CED players, useful for very noisy disks ;) )

-m    Monitor mode - displays frames as they are decoded.

-F    do not use optical flow motion detection (3d comb filter only).

# PAL

Go to https://github.com/simoninns/ld-colourfilter for the PAL colour filter.