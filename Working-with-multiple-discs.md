# Overview
Working with multiple disc sources allows the use of some specific ld-decode features that can greatly enhance the final video produced from LaserDisc sources.  This wiki page aims to explain the available tools and how to use them.

Note that multiple disc source tools are largely new and experimental and may not work for all types and formats of discs (especially NTSC CAV sources that contain pulldown frames).

# Preparing disc images
All required sources must first be decoded using ld-decode.  It's recommended that you clearly label source .tbc files to make it clear which disc is which.  In this example we will use 4 copies of the Dragon's Lair (NTSC CAV with pulldown) discs named as follows:

    dragonslair_ds1.tbc
    dragonslair_ds2.tbc
    dragonslair_ds3.tbc
    dragonslair_ds4.tbc

Once you have the disc images decoded it is possible to use ld-analyse (specifically the SNR and DO graphs) to work out how good each copy is.  Rank them in order of best to worse.  In this wiki we will assume that ds1 is the best copy and ds4 is the worst.

# Process the VBI
It is very important that the VBI metadata is as good as possible for any discs used with combinational tools.  Ensure the ld-process-vbi is used with all source .tbc files:

    ld-process-vbi dragonslair_ds1.tbc
    ld-process-vbi dragonslair_ds2.tbc
    ld-process-vbi dragonslair_ds3.tbc
    ld-process-vbi dragonslair_ds4.tbc

# Disc mapping
Disc mapping is the process of mapping out a source disc to ensure that the VBI frame numbering is correct and there are no missing or repeating frames in the .tbc.  Basically all source copies must be 'aligned' so the tool chain knows which frames are identical across all source copies.

As there can be many capture issues (especially with damaged/rotten discs) combined with complexities such as pulldown frames (which are not numbered in the VBI) - disc mapping is not a fool-proof task.  The ld-discmap tool is designed to warn you if things don't look right, but it can't spot every possible issue.

Another important note is around VBI frame number rewriting.  If a disc contains pulldown frames (i.e. NTSC CAV discs) the disc mapper will rewrite all frame numbers to ensure that even the pulldown frames are numbered in sequence.  This will mean that the resulting VBI isn't the same as the original disc (more about this later).

All sources must be successfully disc mapped before any other combinational tool can be used:

    ld-discmap dragonslair_ds1.tbc dragonslair_ds1_mapped.tbc
    ld-discmap dragonslair_ds2.tbc dragonslair_ds2_mapped.tbc
    ld-discmap dragonslair_ds3.tbc dragonslair_ds3_mapped.tbc
    ld-discmap dragonslair_ds4.tbc dragonslair_ds4_mapped.tbc

# Differential Dropout Detection
TBA