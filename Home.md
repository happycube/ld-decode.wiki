![ld-decode logo](assets/logo/ld-decode%20logo%20512px.png)

Welcome to the ld-decode Wiki.

ld-decode is an open-source effort to provide a "software defined LaserDisc player".  The project aims to take raw RF captures of LaserDiscs (produced by the [Domesday Duplicator](Domesday-Duplicator) hardware and software) and decode the RF back into usable component parts such as video, analogue audio and digital data and audio too.

The decoding process (like a real LaserDisc player) is a multi-stage process.  The raw RF must be demodulated (from the original FM signal) and filtered into video, audio and EFM data.  This data is then framed and passed through a digital time-base correction (TBC) process which attempts to remove errors caused by the mechanical nature of a LaserDisc player during capture.

The resulting TBC output is then run through a chroma-decoder (comb-filter in NTSC speak) which recovers the original color as raw RGB.  The raw RGB can then be processed into PNG frames or video files such as mp4 or avi for viewing using open tools such as ffmpeg.

Please see the [Installation guide](Installation) for details of how to download and install ld-decode and the [basic usage guide](Basic-usage-of-ld-decode) for instructions on how to use ld-decode.

An overview of how a LaserDisc player functions (which can help you to understand the component parts of ld-decode) is available from [this link](https://www.domesday86.com/?page_id=1379).

# Current status

ld-decode is currently under development, however both NTSC and PAL decoding of video functions for the majority of LaserDisc titles.  Click on the following thumbnail for a YouTube video sample of the rev4 release of ld-decode working across a variety of LaserDisc types:

[![Rev4 Demonstration Video](http://img.youtube.com/vi/aNAwMmWLFTs/0.jpg)](http://www.youtube.com/watch?v=aNAwMmWLFTs "Domesday Duplicator and ld-decode (rev4) demonstration")

For reference purposes, the old ld-decode documentation is available [from this link](https://docs.google.com/document/d/1n5VArQenHNHE6e7Azq5iAt0L0Cr752LGJs7Vu7OYoRg/edit)
