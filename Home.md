![ld-decode logo](assets/logo/ld-decode%20logo%20512px.png)

Welcome to the ld-decode Wiki.

ld-decode is an open-source effort to provide a "software defined LaserDisc player".  

The project aims to take raw FM RF captures of LaserDiscs, Captured by the [Domesday Duplicator](Domesday-Duplicator) hardware and software but can also take captures from outher RF capture devices such as the [CX Cards](https://github.com/oyvindln/vhs-decode/wiki/CX-Cards) using the [CXADC driver](https://github.com/oyvindln/vhs-decode/wiki/CX-Cards) and decode the RF back into usable component parts such as video, analogue audio and digital data and audio too.

The decoding process (like a real LaserDisc player) is a multi-stage process.  The raw RF must be demodulated (from the original FM signal) and filtered into video, audio and EFM data.  This data is then framed and passed through a digital time-base correction (TBC) process which attempts to remove errors caused by the mechanical nature of a LaserDisc player during capture.

The resulting lossless TBC output is then run through a chroma-decoder (comb-filter in NTSC speak) which recovers the original color and can output it as a RGB or YUV stream.  

This raw stream can then be with a single command saved as a Y4M file or processed via FFmpeg into video files like ProRes or FFV1 in the mov or mkv containers etc for viewing using media players such as [VLC](https://www.videolan.org/) or [MPC](https://github.com/clsid2/mpc-hc) and are editing/archival ready. 

Please see the [Installation guide](Installation) for details of how to download and install ld-decode and the [basic usage guide](Basic-usage-of-ld-decode) for instructions on how to use ld-decode.

An overview of how a LaserDisc player functions (which can help you to understand the component parts of ld-decode) is available from [this link](https://www.domesday86.com/?page_id=1379).


# Current status


ld-decode revision 7 is the current release of the decoder and associated tools.  ld-decode is capable of decoding a wide-range of PAL and NTSC LaserDiscs with support for both analog and digital sound tracks (as well as EFM data tracks as used in Interactive Video systems such as the BBC Domesday system) 

The tool suite, decoders, and DomesDay Duplicators [capture app](Domesday-Duplicator) now also have self contained builds for [Windows](https://github.com/oyvindln/vhs-decode/Windows-Build), [MacOS](https://github.com/oyvindln/vhs-decode/MacOS-Build) & [Linux](https://github.com/oyvindln/vhs-decode/Linux-Build) bundled alongside with [vhs-decode](https://github.com/oyvindln/vhs-decode/wiki/) (*supports a wide range of tape formats), [cvbs-decode](https://github.com/oyvindln/vhs-decode/wiki/CVBS-Composite-Decode) & [hifi-decode](https://github.com/oyvindln/vhs-decode/hifi-decode) projects.

![](assets/release-highlights/rev6_release.jpg)