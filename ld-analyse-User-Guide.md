# Introduction

ld-analyse is a graphical application designed to assist with the analysis of LaserDisc images decoded by ld-decode.  The primary file-type is .tbc (time-base corrected) video files containing the raw NTSC or PAL fields.  The application also presents video metadata (supplied by JSON files) that provide additional details about the .tbc file.

# Opening a time-base corrected video file (.tbc)

To open a .tbc file for analysis, click on the File menu and select open

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_file-menu.png)

This will display a list of available files filtered by the .tbc extension

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_file_selection.png)

# The ld-analyse main window

Once a .tbc file is opened the main window provides a view of the currently selected video frame as well as information about the current frame.  There are two primary views selected by the 'Source' and 'Comb Filter' radio buttons.

When 'Source' is selected the main window displays the raw frame data (which is grey-scale) including both visible and non-visible picture information:

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_main-window.png)

When 'Comb Filter' is selected the main window displays the frame data after processing with the comb-filter (the comb-filter is responsible for processing the raw frame into a colour image):

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_comb_filter.png)

The displayed frame (source or comb-filtered) is made up of two fields that form alternate 'lines' of the image.  These fields are referred to as 'first' and 'second' fields denoting the order in which they should be interlaced in order to form the desired image.

The main window shows information about the first and second field including the field number, the 'sync conf' (a measure of how confident ld-decode was that the sync decoding was accurate), the number of drop-outs (temporary loss of signal from the LaserDisc), the drop-out length and the VBI raw data (from field lines 16 to 17).

The decoded frame is made up of several distinct areas.  The following diagram shows the location of the main areas (please see the PAL and NTSC specification documents for more detailed descriptions of the frame contents):

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_area-labels.png)

## Highlight dropouts

Dropouts are temporary losses of signal caused by dirt, damage, scratches or other defects on the originally sampled LaserDisc.  ld-decode detects areas of dropouts during the decoding process.  These detected areas are shown in the currently selected frame.  Red lines represent drop-outs in the first field of the frame and blue lines represent drop-outs in the second field.

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_do-highlighted.png)

## Show active video extent

The 'show active video extent' option overlays two rectangles on the currently selected frame.  The largest box represents the expected visible area of the frame based on the PAL or NTSC timings provided by the appropriate specification.  The smaller box represents the maximum possible viewing area of the Philips VP415 LaserDisc player (used by the BBC Domesday LaserDisc system). 

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_video-extent.png)

## Reverse field order

Some NTSC discs are mastered with the expected field order reversed.  This causes ld-analyse to combine the wrong fields and the resulting frame is a mix of two adjacent frames:

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_fieldorder_normal.png)

For discs mastered with reversed field-order, select the 'reverse field order' option to inform ld-analyse that the field order should be corrected:

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_fieldorder_rev.png)

Note that switching the field order will cause ld-analyse to return to the first frame of the TBC file.

# The File menu

The file menu contains 4 options.

## Open TBC file

This option opens a new TBC file as described above.

## Save frame as PNG

This option saves the currently selected frame as a PNG image.  The image saved contains both the visible and non-visible frame image.  The option saves the currently displayed image (however, drop-out highlighting and visible extent borders are not included).

## Save VITS as CSV

The TBC file typically contains a large amount of data collected by ld-decode from the VITS (Vertical Interval Test Signals) that can be used to assist with the analysis of decoded LaserDiscs.  ld-analyse supports visualising some of the VITS data but, for more detailed analysis, this option saves the VITS metadata (for the entire TBC) as a comma-separated values (CSV) file, suitable for import into a spreadsheet application.

## Exit

This option quits ld-analyse and closes all windows.

# The View Menu

The view menu contains the one option.

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_view-menu.png)

## 1:1 Frame Size

The 1:1 Frame Size option causes the main window to resize the frame viewer to the actual size of the captured frame (i.e. a 1:1 pixel representation).  The frame view can be resized by resizing the window up to the extents of the available display.  Selecting this option will return the view to the default 1:1 size.

# The Window Menu

The Window menu contains 7 options.

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_window-menu.png)

## Line scope

The line scope provides an oscilloscope style view of a video line.  The current video line can be selected by clicking on the current frame (this will also open the line scope window if required).  Once the line scope window is open you can also use the 'previous' and 'next' buttons to select another line or simply type the required line in the spin-box provided.

The view is divided into sections by several vertical lines.  The sections are as follows:

* Pilot/Vertical Sync
* Colour burst
* Front-porch
* Visible line
* Back porch

The top horizontal line represents the expected white-level IRE and the bottom horizontal line represents the expected black level IRE.

The YC tick-box shows the combined Y (Luminance) and C (Chrominance) values (the combined YC signal is the actual signal present in the original TBC video):

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_osc-yc.png)

The 'dropouts' tick-box will highlight any drop-outs detected on the line in red (in the YC view).  Unticking this box removes the highlighting:

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_osc-yc-no-do.png)

The Y tick-box filters the original signal to present just the Luminance signal:

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_osc_y.png)

The C tick-box filters the original signal to present just the Chrominance signal:

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_osc-c.png)

If you select YC and Y or C, the YC line will dim to allow easier viewing of the sub-signals:

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_osc-all.png)

## VBI

The VBI (Vertical Banking Interval) contains a number of metadata fields providing information about the current frame and LaserDisc such as frame number, audio type and disc type.

* Disc type - CAV or CLV
* Picture number - The current frame number (only for CAV discs)
* CLV time code - The current time code (only for CLV discs)
* Chapter number - The current chapter number
* Lead in - a special flag found at the start of LaserDiscs
* Lead out - a special flag found at the end of LaserDiscs
* User code - a code included by the mastering process
* Picture stop code - a flag indicating the player should pause on the current frame

### Original specification VBI

The original specification VBI tab shows the interpretation of the raw VBI data according to the original LaserDisc specification.  This generally applies to very early LaserDiscs (pre-1986).

* CX - CX audio mode is on/off
* Disc size - 12 or 8 inches
* Disc side - 1 or 2
* Teletext - True if teletext is present anywhere on the disc
* Programme dump - Not defined
* FM/FM Multiplex - Not defined
* Digital - Not defined
* Sound mode - Mainly mono, stereo or bilingual (dual-mono)
* Parity correct - a parity flag for the VBI (programme status part only)

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_vbi-original.png)

## Amendment 2 specification VBI

The amendment 2 tab shows the VBI according to the amendment 2 version of the LaserDisc specifications (and generally covers most LaserDiscs).

* CX - CX audio mode is on/off
* Disc size - 12 or 8 inches
* Disc side - 1 or 2
* Teletext - True if teletext is present anywhere on the disc
* Copy allowed - True if copying is allowed
* Standard video - True if main content is standard video
* Sound mode - Mainly mono, stereo or bilingual (dual-mono)

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_vbi-amend2.png)

## NTSC

The NTSC specific window shows TBC metadata (if present) that is only available on NTSC discs.  For each data the value is shown as first field/second field.

* FM Code data - The raw data from the 40-bit FM code
* First field flag - True if the field is a first field
* White flag - White if the field has a white flag, otherwise black

Note: White flag is used by some early NTSC discs and is not typically reliable.

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_ntsc-specific.png)

## Video metadata

The video metadata window shows some ld-decode specific metadata:

numberOfSequentialFields - The total number of fields available in the TBC file
isSourcePal - True if source video is PAL, false if NTSC
white16IRE - The IRE of the white level (as a 16-bit number)
black16IRE - The IRE of the black level (as a 16-bit number)

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_video-metadata.png)

## VITS Metrics

For details of the VITS Metrics fields please see the JSON metadata description for ld-decode.

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_vits.png)

## Dropout analysis

The dropout analysis window shows a graph of dropouts detected in the whole TBC file.  The dropouts are averaged over multiple fields to simplify the view (the number of fields used per average increases as the total number of fields increases).  The graph shows the dropouts on the X axis (represented by the total length in picture 'dots' of all detected dropouts in the field) and the field number on the Y axis:

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_DO-analysis.png)

## SNR analysis

The SNR analysis window shows the reported black peak SNR across the whole TBC video file.  SNR (Signal to Noise Ratio) gives a view of the quality of the original disc (and the capture player).  Higher values represent a better source signal.

* 35-40 - Good signal
* 30-35 - Ok signal
* 25-30 - Poor signal
* 25 and below - rotten or badly damaged disc

Generally the signal will be worst at the beginning of a disc (due to the MTF effect on the optics) and then reach a peak quality around frame 15,000.  Some discs exhibit quality loss towards the end of the disc (as this area is most likely damaged by both handling and edge-rot issues).

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_snr.png)

# The Help menu

The help menu contains one option.

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_help-menu.png)

## About

The about option displays a window containing details about the ld-analyse application.

![](https://github.com/happycube/ld-decode/blob/master/wiki/ld-analyse/screenshots/ld-analyse_about.png)
