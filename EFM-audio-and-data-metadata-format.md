# Purpose

Note: This is depreciated and is included for reference only.  The rev6 ld-process-efm doesn't require post-processing to produce usable audio or data files.

The ld-decode project is made up of a series of tools which form a processing tool-chain for capturing, processing, analysing and combining LaserDisc RF samples.  In order for each tool in the chain to communicate in an efficient manner a JSON metadata file is used to store and communicate information about the capture and any data that has been determined.  Tools should (as appropriate) be able to accept metadata as well as output metadata.

This document describes the metadata format to be used by tools processing decoded EFM output.

The ld-process-efm tool processes eight-to-fourteen bit modulation data (decoded by ld-decode) into digital audio data in a raw PCM format as well as data.  The EFM metadata includes information about the audio track contained in the subcode channels; the EFM data metadata contains information about the data contained in the sector headers.  This data is interpreted by ld-process-efm and is output into a JSON metadata file.  Note that this JSON metadata is not associated with the primary ld-decode JSON output (which is general purpose and used by all tools).

# Conventions

## Supported JSON data types

| **Name** | **Qt Equivalent** | **Description** |
| --- | --- | --- |
| String | QString | String of UTF-8 characters |
| Number | qint32 or qreal | Integer or real number |
| JSON object | Object | Object |
| Array | Vector | Vector of another type |
| Boolean | Qbool | Boolean value of true or false |

##  File names

When producing an EFM audio JSON metadata file the application/utility will use its output file extension with 'subcode.json' added.  For example, ld-process-efm producing a .pcm file will also produce a .pcm.subcode.json file containing the metadata.

When producing an EFM data metadata file the application/utility will use its output file extension with 'data.json' added.  For example, ld-process-efm producing a .dat file will also produce a .dat.data.json file containing the metadata.

All metadata should be considered as optional.

## Invalid data fields

A field with a null or -1 value (for integers) should be considered as invalid.

## Object numbering

Objects are numbered sequentially starting from 0.

# Objects

## Subcode metaData

| **Name** | **Type** |
| --- | --- |
| subcode | Object subcode |
| subcodeNo | The sequential number of the subcode object |

## subcode

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| qControl | Object | The Q-channel control information object |
| qData | Object | The Q-channel data information object |

## qControl

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| isAudio | boolean | A flag indicating if the data is audio (true) or data (false) |
| isStereo | boolean | A flag indicating if the audio is stereo (true) or dual-mono (false) |
| isNoPreemp | boolean | A flag indicating if the audio is not pre-emphasized (true) or pre-emphasized (false) |
| isCopyProtected | boolean | A flag indicating if the audio is copy protected (true) or not (false) |

## qData

The contents of the qData object are based on the qMode field.

### qData - qMode 0

Not supported

### qData - qMode 1 and 4

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| qMode | Number | The Q Mode number |
| isLeadIn | boolean | A flag indicating if the encoding is lead-in (true) or not (false) |
| isLeadOut | boolean | A flag indicating if the encoding is lead-out (true) or not (false) |
| trackNumber | Number | The current track number |
| point | Number | The current POINT value (see EMCA-130) |
| x | Number | The current X value (see EMCA-130) |
| trackTime | String | The current track time in MM:SS.FF |
| discTime | String | The absolute disc time in MM:SS.FF |

### qData - qMode 2

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| qMode | Number | The Q Mode number |
| catalogueNumber | Number | The unique disc ID (see EMCA-130) |
| aFrame | Number | The absolute frame number |

### qData - qMode 3

Not supported

## Data metadata

| **Name** | **Type** |
| --- | --- |
| sector | Object sector |

## sector

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| sectorNo | Number | The sequential number of the sector object |
| mode | Number | The sector mode (see EMCA-130) |
| address | String | The sector address in MM:SS.FF |
| isCorrected | Boolean | true = the sector was error corrected, false = the sector was valid on disc |

