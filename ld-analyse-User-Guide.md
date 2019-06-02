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



