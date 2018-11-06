# Purpose

The ld-decode project is made up of a series of tools which form a processing tool-chain for capturing, processing, analysing and combining LaserDisc RF samples.  In order for each tool in the chain to communicate in an efficient manner a JSON metadata file is used to store and communicate information about the capture and any data that has been determined.  Tools should (as appropriate) be able to accept metadata as well as output metadata.

This document describes the metadata format to be used by all tools in the tool-chain.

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

When producing a JSON metadata file the application/utility will use its normal file extension with '.json' added.  For example, ld-decode producing a .tbc file will also produce a .tbc.json file containing the metadata.

All metadata should be considered as optional.  Each tool will add metadata as appropriate but should be able to handle the case when metadata is not available.

## Invalid fields

A field with a null or -1 value (for integers) should be considered as invalid.

## Object numbering

Frame numbers (including unique sequential frame numbers) start from 1 (this is to ensure sequential frame numbering and VBI frame numbering match as appropriate).  Scan-lines start from 1 (i.e. a PAL decode contains scan-lines 1 to 625 and NTSC 1 to 525).  In both cases a value of 0 should be considered as invalid.

# Objects

## metaData

| **Name** | **Type** |
| --- | --- |
| captureParameters | Object captureParameters |
| videoParameters | Object videoParameters |
| pcmAudioParameters | Object pcmAudioParameters |
| frames | Array frame |

## captureParameters

Note: Capture parameters are user-supplied and could possibly be incorrect.

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| discTitle | String | The disc title |
| discType | Integer | 0 = unknown, 1 = source is CAV, 2 = source is CLV |
| discFormat | Integer | 0 = unknown, 1 = source is PAL, 2 = source is NTSC |
| discSide | Integer | The disc side |
| notes | String | User-supplied notes |
| lddbReference | String | LDDB reference number |
| rawFileName | String | The raw source file name (optional, and usually only correct on the host) |

## videoParameters

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| numberOfSequentialFrames | Integer | The total number of frames decoded |
| isSourcePal | Boolean | true = source is PAL, false = source is NTSC |
| isFrameOrderEvenOdd | Boolean | true = Even-Odd frame order, false Odd-Even |
| colourBurstStart | Integer | Position (in pixels) of the colour-burst start |
| colourBurstEnd | Integer | Position (in pixels) of the colour-burst end |
| blackLevelStart | Integer | Position (in pixels) of the black-level start |
| blackLevelEnd | Integer | Position (in pixels) of the black-level end |
| activeVideoStart | Integer | Position (in pixels) of the start of the active video line |
| activeVideoEnd | Integer | Position (in pixels) of the end of the active video line |
| white16bIre | Integer | The white level IRE in a 16-bit scale |
| black16bIre | Integer | The black level IRE in a 16-bit scale |
| samplesPerUs | Real number | The number of pixel samples per uS of time |
| frameWidth | Integer | The width of each frame in pixels |
| frameHeight | Integer | The height of each frame in scan-lines |
| sampleRate | Integer | The sample rate in Hz (17734476 for ld-decode) |
| fsc | Integer | The Fsc in Hz (4433619 for PAL, 3579545 for NTSC) |

Note: The 'blackLevelStart' and 'blackLevelEnd' parameters point to a recommended section of the scan-line from which the average black level IRE can be determined.  This is typically from the end of the colour-burst (with some safety margin) to the beginning of the active video (again with some safety margin).

## pcmAudioParameters

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| sampleRate | Integer | The sample rate in Hz |
| isLittleEndian | Boolean | true = sample is little endian, false = sample is big endian |
| isSigned | Boolean | true = sample data is signed, false = sample data is unsigned |
| bits | Integer | The number of bits used per sample (i.e. 16) |

## frame

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| sequentialFrameNumber | Integer | The unique sequential frame number for the frame |
| vsyncConfidencePercentage | Integer | 0 = poor, 100 = perfect - The confidence of the sync point determination |
| snr | Real number | The Signal to Noise Ratio average for the frame |
| even0Vbi | Integer | The field line 16 raw VBI data (from the even field) |
| even1Vbi | Integer | The field line 17 raw VBI data (from the even field) |
| even2Vbi | Integer | The field line 18 raw VBI data (from the even field) |
| odd0Vbi | Integer | The field line 279/329 raw VBI data (from the odd field NTSC/PAL) |
| odd1Vbi | Integer | The field line 280/330 raw VBI data (from the odd field NTSC/PAL) |
| odd2Vbi | Integer | The field line 281/331 raw VBI data (from the odd field NTSC/PAL) |
| decodedVbi | Object decodedVbi | The decoded VBI information |
| dropOuts | Array dropOut | The detected RF drop-outs in the frame |
| rawSampleLocation | Integer | The sample # in the input file where decoding of the frame begins |


Note: There are 6 VBI lines (3 in the even field and 3 in the odd field) - the exact line numbering is dependent on the input format (NTSC or PAL) so, in the metadata, they are referred to as even0Vbi, even1Vbi and even2Vbi and then the same for the odd field.  If any VBI line is not -1, the VBI should be considered valid.

Note: rawSampleLocation is for debug purposes and should not be used by any applications.

## decodedVbi

Note: See IEC 60857-1986 and IEC 60856-1986 for details.

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| discType | Enum discTypes (integer) | The disc type (CAV or CLV) |
| isLeadIn | Boolean | true = frame is lead-in |
| isLeadOut | Boolean | true = frame is lead-out |
| userCode | String | The reported user-code for the frame |
| pictureNumber | Integer | The picture number |
| pictureStopCode | Boolean | true = frame has stop-code set |
| chapterNumber | Integer | The chapter number |
| clvProgrammeTimeCode | Object clvProgrammeTimeCode | The CLV programme time code |
| programmeStatusCode | Object programmeStatusCode | The programme status code |
| clvPictureNumber | Object clvPictureNumber | The CLV picture number |

## programmeTimeCode

Note: See IEC 60857-1986 and IEC 60856-1986 for details.

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| hours | Number (integer) | Current hours value |
| minutes | Number (integer) | Current seconds value |

## clvProgrammeTimeCode

Note: See IEC 60857-1986 and IEC 60856-1986 for details.

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| hours | Number (integer) | Current hours value |
| minutes | Number (integer) | Current seconds value |

## programmeStatusCode

Note: See IEC 60857-1986 and IEC 60856-1986 for details.

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| isValid | Boolean | true = programme status code is valid |
| isCxOn | Boolean | true - CX is on |
| isTwelveInchDisk | Boolean | true = disc is 12", false = disc is 8" |
| isFirstSide | Boolean | true = side 1, false = side 2 |
| isTeletextPresent | Boolean | true = teletext data is present in the frame |
| isProgrammeDump | Boolean | See IEC specification |
| isFmFmMultiplex | Boolean | See IEC specification |
| isVideoDigital | Boolean | See IEC specification |
| soundMode | Enum – soundModes (integer) | Current sound mode |
| isParityCorrect | Boolean | true = parity confirmed as correct, false = parity not confirmed |

Note: The contents of this object are only valid if 'isValid' is set to true.

## clvPictureNumber

Note: See IEC 60857-1986 and IEC 60856-1986 for details.

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| seconds | Number (integer) | Current seconds value |
| pictureNumber | Number (integer) | Current frame number (1-25 for PAL, 1-30 for NTSC) |

## dropOut

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| startx | Integer | The start pixel of the detected drop-out |
| endx | Integer | The end pixel of the detected drop-out |
| scanLine | Integer | The scan-line on which the drop-out occurs |

# Enums

## VBI Disc types

discTypes
number (32-bit integer)

| **Name** | **Value** |
| --- | --- |
| unknownDiscType | 0 |
| clv | 1 |
| cav                 | 2 |

## VBI Sound Modes

soundModes
number (32-bit integer)

Note: See IEC 60857-1986 and IEC 60856-1986 for details.

| **Name** | **Value** |
| --- | --- |
| stereo | 0 |
| mono | 1 |
| audioSubCarriersOff | 2 |
| bilingual | 3 |
| stereo\_stereo | 4 |
| stereo\_bilingual | 5 |
| crossChannelStereo | 6 |
| bilingual\_bilingual | 7 |
| mono\_dump | 8 |
| stereo\_dump | 9 |
| bilingual\_dump | 10 |
| futureUse | 11 |

# Examples

## ld-decode output

The following JSON example shows the minimum expected output from ld-decode when processing three frames of PAL RF Capture:

```json
{
    "captureParameters": {
        "discFormat": 1,
        "discSide": 1,
        "discTitle": "This is the CAV disc title",
        "discType": 1,
        "lddbReference": "Unknown",
        "notes": "These are some user-generated notes"
    },
    "frames": [
        {
            "even0Vbi": -1,
            "even1Vbi": -1,
            "even2Vbi": -1,
            "odd0Vbi": -1,
            "odd1Vbi": -1,
            "odd2Vbi": -1,
            "sequentialFrameNumber": 1,
            "snr": -1,
            "vsyncConfidencePercentage": -1
        },
        {
            "even0Vbi": -1,
            "even1Vbi": -1,
            "even2Vbi": -1,
            "odd0Vbi": -1,
            "odd1Vbi": -1,
            "odd2Vbi": -1,
            "sequentialFrameNumber": 2,
            "snr": -1,
            "vsyncConfidencePercentage": -1
        },
        {
            "even0Vbi": -1,
            "even1Vbi": -1,
            "even2Vbi": -1,
            "odd0Vbi": -1,
            "odd1Vbi": -1,
            "odd2Vbi": -1,
            "sequentialFrameNumber": 3,
            "snr": -1,
            "vsyncConfidencePercentage": -1
        }
    ],
    "pcmAudioParameters": {
        "bits": 16,
        "isLittleEndian": true,
        "isSigned": true,
        "sampleRate": 48000
    },
    "videoParameters": {
        "activeVideoEnd": 1025,
        "activeVideoStart": 102,
        "black16bIre": 16128,
        "blackLevelEnd": 93,
        "blackLevelStart": 64,
        "colourBurstEnd": 55,
        "colourBurstStart": 15,
        "frameHeight": 625,
        "frameWidth": 1135,
        "fsc": 4433619,
        "isFrameOrderEvenOdd": true,
        "isSourcePal": true,
        "numberOfSequentialFrames": 100,
        "sampleRate": 17734476,
        "samplesPerUs": 17.734375,
        "white16bIre": 54016
    }
}
```

## Frame data

The following example shows a full set of frame data including decoded VBI and drop-out information:

```json
{
    "captureParameters": {
        "discFormat": 1,
        "discSide": 1,
        "discTitle": "This is the CAV disc title",
        "discType": 1,
        "lddbReference": "Unknown",
        "notes": "These are some user-generated notes"
    },
    "frames": [
        {
            "decodedVbi": {
                "chapterNumber": -1,
                "clvPictureNumber": {
                    "pictureNumber": -1,
                    "seconds": -1
                },
                "clvProgrammeTimeCode": {
                    "hours": -1,
                    "minutes": -1
                },
                "discType": 2,
                "isLeadIn": false,
                "isLeadOut": false,
                "pictureNumber": 1,
                "pictureStopCode": false,
                "programmeStatusCode": {
                    "isCxOn": false,
                    "isFirstSide": true,
                    "isFmFmMultiplex": false,
                    "isParityCorrect": false,
                    "isProgrammeDump": false,
                    "isTeletextPresent": false,
                    "isTwelveInchDisk": true,
                    "isVideoDigital": true,
                    "soundMode": 0
                },
                "userCode": ""
            },
            "dropOuts": [
                {
                    "endx": 116,
                    "scanLine": 258,
                    "startx": 80
                },
                {
                    "endx": 530,
                    "scanLine": 376,
                    "startx": 477
                }
            ],
            "even0Vbi": 9150502,
            "even1Vbi": 15728641,
            "even2Vbi": 15728641,
            "odd0Vbi": 0,
            "odd1Vbi": 9150502,
            "odd2Vbi": 0,
            "sequentialFrameNumber": 1,
            "snr": -1,
            "vsyncConfidencePercentage": -1
        }
```
