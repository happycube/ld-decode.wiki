# Overview
EFM-decoder is a collection of tools for handling EFM (Eight-to-Fourteen Modulation) data as used on Compact Discs and LaserDiscs.

Note: **The EFM decoder tools are mostly untested - please consider using and reporting any issues found.  If you need something more robust, use the ld-process-efm tool instead.**

The supported EFM data and structures are defined by the ECMA-130 (issue 2) specification "Data interchange on read-only 120 mm optical data disks (CD-ROM)" which was written to enhance the original (audio-only) specification IEC 60908 (second edition 1999-02) "Audio recording -
Compact disc digital audio system".

[ECMA-130 Specification](https://ecma-international.org/publications-and-standards/standards/ecma-130/)

The EFM decoder is split into a number of individual tools, each providing functionality at different layers of the decoding process.

# TL;DR - How do I get digital audio from Disney's Bambi?
Assuming that you have decoded the LaserDisc using ld-decode (and you specified the output as bambi_1) you will have a EFM file called bambi_1.efm (for side 1).

The following commands will decode into a 44.1KHz Stereo 16-bit wav file along with an Audacity label file (metadata) that can be used to understand the contents of the resulting audio:

```
efm-decoder-f2 ./bambi_1.efm ./bambi_1.f2s
efm-decoder-d24 ./bambi_1.f2s ./bambi_1.d24
efm-decoder-audio ./bambi_1.d24 ./bambi.wav --audacity-labels
```

This process will leave you with two files, bambi_1.wav (which contains the audio) and bambi_1.txt (which contains the labels).









