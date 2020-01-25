# Introduction

ld-analyse is a graphical application designed to assist with the analysis of LaserDisc images decoded by ld-decode.  The primary file-type is .tbc (time-base corrected) video files containing the raw NTSC or PAL fields.  The application also presents video metadata (supplied by JSON files) that provide additional details about the .tbc file.

# Opening a time-base corrected video file (.tbc)

To open a .tbc file for analysis, click on the File menu and select open

![](assets/ld-analyse-rev6/open_a_tbc_file1.png)

This will display a list of available files filtered by the .tbc extension

![](assets/ld-analyse-rev6/open_a_tbc_file2.png)

# The ld-analyse main window

Once a .tbc file is opened the main window provides a view of the currently selected video frame as well as information about the current frame.  There are three primary frame views selected by the 'Source' button which changes to 'Chroma' and then 'LPF' to indicate the currently selected mode.

When 'Source' is selected the main window displays the raw frame data (which is grey-scale) including both visible and non-visible picture information:

![](assets/ld-analyse-rev6/main_window_source.png)

When 'Chroma' is selected the main window displays the frame data after processing with the chroma-decoder (the chroma-decoder is responsible for processing the raw frame into a colour image):

![](assets/ld-analyse-rev6/main_window_chroma.png)

When 'LPF' is selected the main window displays the frame data after processing with a low-pass filter (which turns the frame into a black and white image):

![](assets/ld-analyse-rev6/main_window_LPF.png)

The displayed frame (source, chroma-decoder or LPF) is made up of two fields that form alternate 'lines' of the image.  These fields are referred to as 'first' and 'second' fields denoting the order in which they should be interlaced in order to form the desired image.

The main window shows information about the first and second field including the field numbers in the main window's status bar.

The decoded frame is made up of several distinct areas.  The following diagram shows the location of the main areas (please see the PAL and NTSC specification documents for more detailed descriptions of the frame contents):

![](assets/ld-analyse-rev6/distinct_areas_of_video_annotated.png)

The most common controls are present on the main window under the frame slider-bar.  The functions of the various buttons are shown in the following diagram:

![](assets/ld-analyse-rev6/main_window_control_buttons.png)

If the source disc contains chapter numbers the start and end frame buttons will move back/forth one chapter at a time.

Note that clicking on the 'interactive oscilloscope' button opens the line scope.  When the interactive oscilloscope button is activated it is possible to click in the frame viewer to highlight the required line in the line scope.  It is also possible to click-drag the mouse to interactively display video lines.

![](assets/ld-analyse-rev6/oscilloscope_view.png)

## Highlight dropouts

Dropouts are temporary losses of signal caused by dirt, damage, scratches or other defects on the originally sampled LaserDisc.  ld-decode detects areas of dropouts during the decoding process.  These detected areas are shown in the currently selected frame.  Red lines represent drop-outs in the first field of the frame and blue lines represent drop-outs in the second field.

Dropouts are highlighted by clicking on the 'Dropouts Off' button which will then change to 'Dropouts On' (clicking again reverses this action):

![](assets/ld-analyse-rev6/highlight_dropouts.png)

## Normal/Reverse field order

Some LaserDiscs discs are mastered with the expected field order reversed.  This causes ld-analyse to combine the wrong fields and the resulting frame is a mix of two adjacent frames.  Clicking on the 'Normal Field-order' button reverses the displayed field order:

![](assets/ld-analyse-rev6/reverse_field_order_on.png)

Clicking again on the same button will revert back to normal field order.  Note that switching the field order will cause ld-analyse to return to the first frame of the TBC file.

# The File menu

The file menu contains options for handling the loading and saving of various files.

## Open TBC file

This option opens a new TBC file as described above.

## Reload TBC

This option reloads the current TBC file (this is useful when checking a TBC file that is still being decoded in order to view any new frames that have decoded since the file was originally loaded).

## Save frame as PNG

This option saves the currently selected frame as a PNG image.  The image saved contains both the visible and non-visible frame image.  The option saves the currently displayed image (however, drop-out highlighting is not included).

## Save VITS as CSV

The TBC file typically contains a large amount of data collected by ld-decode from the VITS (Vertical Interval Test Signals) that can be used to assist with the analysis of decoded LaserDiscs.  ld-analyse supports visualising some of the VITS data but, for more detailed analysis, this option saves the VITS metadata (for the entire TBC) as a comma-separated values (CSV) file, suitable for import into a spreadsheet application.

## Save VBI as CSV

The TBC file typically contains a large amount of frame related information stored in the Vertical Banking Interval (VBI).  This option saves a summary of the VBI information for all frames as a CSV file.  Since this file contains frame numbers, time-codes, chapter numbers, etc. it is useful for external post-processing of video output.

## Exit

This option quits ld-analyse and closes all windows.

# The View Menu

The view menu contains a number of options used to control the main window's frame view.

## Zoom in

This option zooms into the frame image.  Note: if dropout highlighting is selected, highlighting will also zoom to make it easier to see DO areas.

![](assets/ld-analyse-rev6/frame_zoomed_in.png)

## Zoom out

This option zooms out of the frame image.

## Zoom to original size

The zoom to original size option causes the main window to resize the frame viewer to the actual size of the captured frame (i.e. a 1:1 pixel representation).

## Zoom to 2x size

This option zooms the frame viewer to 2 times the original size.

## Zoom to 3x size

This option zooms the frame viewer to 3 times the original size.

# The Window Menu

The Window menu contains a number of options that open additional windows to assist with analysis.

## Dropout analysis

The dropout analysis window shows a graph of dropouts detected in the whole TBC file.  The dropouts are averaged over multiple fields to simplify the view (the number of fields used per average increases as the total number of fields increases).  The graph shows the dropouts on the X axis (represented by the total length in picture 'dots' of all detected dropouts in the field) and the field number on the Y axis:

![](assets/ld-analyse-rev6/dropout_analysis.png)

## SNR analysis

The SNR analysis window shows the reported black peak SNR across the whole TBC video file.  SNR (Signal to Noise Ratio) gives a view of the quality of the original disc (and the capture player).  Higher values represent a better source signal.

* 35-40 - Good signal
* 30-35 - Ok signal
* 25-30 - Poor signal
* 25 and below - rotten or badly damaged disc

Generally the signal will be worst at the beginning of a disc (due to the MTF effect on the optics) and then reach a peak quality around frame 15,000.  Some discs exhibit quality loss towards the end of the disc (as this area is most likely damaged by both handling and edge-rot issues).

![](assets/ld-analyse-rev6/snr_analysis.png)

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

![](assets/ld-analyse-rev6/ld-analyse_vbi-original.png)

## Amendment 2 specification VBI

The amendment 2 tab shows the VBI according to the amendment 2 version of the LaserDisc specifications (and generally covers most LaserDiscs).

* CX - CX audio mode is on/off
* Disc size - 12 or 8 inches
* Disc side - 1 or 2
* Teletext - True if teletext is present anywhere on the disc
* Copy allowed - True if copying is allowed
* Standard video - True if main content is standard video
* Sound mode - Mainly mono, stereo or bilingual (dual-mono)

![](assets/ld-analyse-rev6/ld-analyse_vbi-amend2.png)

## Line scope

The line scope provides an oscilloscope style view of a video line.  The current video line can be selected by clicking on the current frame (this will also open the line scope window if required).  Once the line scope window is open you can also use the 'previous' and 'next' buttons to select another line or simply type the required line in the spin-box provided.

The view is divided into sections by several vertical lines.  The sections are as follows:

* Pilot/Vertical Sync
* Colour burst
* Front-porch
* Visible line
* Back porch

The top horizontal line represents the expected white-level IRE and the bottom horizontal line represents the expected black level IRE.

When in interactive mode a green line shows the position on the line that is selected in the main frame view window.

The YC tick-box shows the combined Y (Luminance) and C (Chrominance) values (the combined YC signal is the actual signal present in the original TBC video):

![](assets/ld-analyse-rev6/ld-analyse_osc-yc.png)

The 'dropouts' tick-box will highlight any drop-outs detected on the line in red (in the YC view).  Unticking this box removes the highlighting:

![](assets/ld-analyse-rev6/ld-analyse_osc-yc-no-do.png)

The Y tick-box filters the original signal to present just the Luminance signal:

![](assets/ld-analyse-rev6/ld-analyse_osc_y.png)

The C tick-box filters the original signal to present just the Chrominance signal:

![](assets/ld-analyse-rev6/ld-analyse_osc-c.png)

If you select YC and Y or C, the YC line will dim to allow easier viewing of the sub-signals:

![](assets/ld-analyse-rev6/ld-analyse_osc-all.png)

## Closed Captions

On some NTSC discs closed caption subtitle information is included.  When the closed caption window is open it is possible to scroll through a contiguous sequence of frames (using the next frame button) - if CC information is present it will be typed out into the closed caption window.  Text in the CC window can be cut and pasted into another application if required.

# The Help menu

The help menu contains an about option that displays information about the application.
