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

## Invalid data fields

A field with a null or -1 value (for integers) should be considered as invalid.

## Object numbering

VBI Frame numbers and sequential field numbers start from 1.  Scan-lines and field-lines start from 1 (i.e. a PAL decode contains scan-lines 1 to 625 and NTSC 1 to 525).  In both cases a value of 0 should be considered as invalid.

# Objects

## metaData

| **Name** | **Type** |
| --- | --- |
| videoParameters | Object videoParameters |
| pcmAudioParameters | Object pcmAudioParameters |
| fields | Array field |

## videoParameters

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| numberOfSequentialFields | Integer | The total number of fields decoded |
| isSourcePal | Boolean | true = source is PAL, false = source is NTSC |
| isFieldOrderValid | Boolean | true = isFieldOrderEvenOdd is valid, false = isFieldOrderEvenOdd is invalid |
| isFieldOrderEvenOdd | Boolean | true = field order is even/odd, false = odd/even |
| colourBurstStart | Integer | Position (in pixels) of the colour-burst start |
| colourBurstEnd | Integer | Position (in pixels) of the colour-burst end |
| blackLevelStart | Integer | Position (in pixels) of the black-level start |
| blackLevelEnd | Integer | Position (in pixels) of the black-level end |
| activeVideoStart | Integer | Position (in pixels) of the start of the active video line |
| activeVideoEnd | Integer | Position (in pixels) of the end of the active video line |
| white16bIre | Integer | The white level IRE in a 16-bit scale |
| black16bIre | Integer | The black level IRE in a 16-bit scale |
| samplesPerUs | Real number | The number of pixel samples per uS of time |
| fieldWidth | Integer | The width of each field in pixels |
| fieldHeight | Integer | The height of each field in scan-lines |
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

## field

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| sequentialFieldNumber | Integer | The unique sequential field number for the field |
| isFieldEven | Boolean | true = even field, false = odd field |
| vsyncConfidencePercentage | Integer | 0 = poor, 100 = perfect - The confidence of the sync point determination |
| vits | Object vits | The VITS information |
| vbi | Object vbi | The VBI information |
| ntscSpecific | Object ntscSpecific | NTSC specific information |
| dropOuts | Array dropOut | The detected RF drop-outs in the field |
| rawSampleLocation | Integer | The sample # in the input file where decoding of the field begins |

Note: rawSampleLocation is for debug purposes and should not be used by any applications.

## vits

Note: The VITS object contains data obtained by analysing the VITS field lines

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| snr | real number | The Signal to Noise ratio for the field |

Note: This object is incomplete; more fields will be added.

## vbi

Note: See IEC 60857-1986 and IEC 60856-1986 for details.

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| vbi16 | Integer | The field line 16 raw VBI data |
| vbi17 | Integer | The field line 17 raw VBI data |
| vbi18 | Integer | The field line 18 raw VBI data |
| discType | Enum discTypes (integer) | The disc type (CAV or CLV) |
| isLeadIn | Boolean | true = field is lead-in |
| isLeadOut | Boolean | true = field is lead-out |
| userCode | String | The reported user-code for the field |
| pictureNumber | Integer | The picture number |
| pictureStopCode | Boolean | true = field has stop-code set |
| chapterNumber | Integer | The chapter number |
| clvProgrammeTimeCode | Object clvProgrammeTimeCode | The CLV programme time code |
| programmeStatusCode | Object programmeStatusCode | The programme status code |
| programmeStatusCodeAm2 | Object programmeStatusCodeAm2 | The programme status code (according to IEC amendment 2) |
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
| isTeletextPresent | Boolean | true = teletext data is present on the disc |
| isProgrammeDump | Boolean | See IEC specification |
| isFmFmMultiplex | Boolean | See IEC specification |
| isVideoDigital | Boolean | See IEC specification |
| soundMode | Enum – soundModes (integer) | Current sound mode |
| isParityCorrect | Boolean | true = parity confirmed as correct, false = parity not confirmed |

Note: The contents of this object are only valid if 'isValid' is set to true.

## programmeStatusCodeAm2

Note: See IEC 60857-1986 Amendment 2 and IEC 60856-1986 Amendment 2 for details.

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| isValid | Boolean | true = programme status code is valid |
| isCxOn | Boolean | true - CX is on |
| isTwelveInchDisk | Boolean | true = disc is 12", false = disc is 8" |
| isFirstSide | Boolean | true = side 1, false = side 2 |
| isTeletextPresent | Boolean | true = teletext data is present on the disc |
| isCopyAllowed | Boolean | See IEC specification |
| isVideoSignalStandard | Boolean | true = standard, false = future use |
| soundMode | Enum – soundModes (integer) | Current sound mode |
| isParityCorrect | Boolean | true = parity confirmed as correct, false = parity not confirmed |

Note: The contents of this object are only valid if 'isValid' is set to true.

## clvPictureNumber

Note: See IEC 60857-1986 and IEC 60856-1986 for details.

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| seconds | Number (integer) | Current seconds value |
| pictureNumber | Number (integer) | Current frame number (1-25 for PAL, 1-30 for NTSC) |

## ntscSpecific

Note: This object contains the field data that is specific to NTSC (and not present in the PAL IEC specifications)

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| fmCode | Number (integer) | The 40-bit FM code data |
| isLeadIn | Boolean | true = field is lead-in |
| isLeadOut | Boolean | true = field is lead-out |
| whiteFlag | Boolean | true = white flag inserted, false = white flag not inserted |
| pictureNumber | Integer | The CAV picture number |
| programmeTimeCode | TBA | TBA |

## dropOut

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| startx | Integer | The start pixel of the detected drop-out |
| endx | Integer | The end pixel of the detected drop-out |
| fieldLine | Integer | The field-line on which the drop-out occurs |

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

The following JSON example shows the minimum expected output from ld-decode when processing two frames of PAL RF Capture:

```json
{
    "fields": [
        {
            "isFieldEven": true,
            "sequentialFieldNumber": 1,
            "snr": 45,
            "vbi16": -1,
            "vbi17": -1,
            "vbi18": -1,
            "vsyncConfidencePercentage": 75
        },
        {
            "isFieldEven": false,
            "sequentialFieldNumber": 2,
            "snr": 45,
            "vbi16": -1,
            "vbi17": -1,
            "vbi18": -1,
            "vsyncConfidencePercentage": 75
        },
        {
            "isFieldEven": true,
            "sequentialFieldNumber": 3,
            "snr": 45,
            "vbi16": -1,
            "vbi17": -1,
            "vbi18": -1,
            "vsyncConfidencePercentage": 75
        },
        {
            "isFieldEven": false,
            "sequentialFieldNumber": 4,
            "snr": 45,
            "vbi16": -1,
            "vbi17": -1,
            "vbi18": -1,
            "vsyncConfidencePercentage": 75
        }
    ],
    "pcmAudioParameters": {
        "bits": 16,
        "isLittleEndian": true,
        "isSigned": true,
        "sampleRate": 48000
    },
    "videoParameters": {
        "activeVideoEnd": 821,
        "activeVideoStart": 67,
        "black16bIre": 16128,
        "blackLevelEnd": 70,
        "blackLevelStart": 60,
        "colourBurstEnd": 51,
        "colourBurstStart": 14,
        "fieldHeight": 263,
        "fieldWidth": 910,
        "fsc": 4433619,
        "isFieldOrderEvenOdd": true,
        "isFieldOrderValid": false,
        "isSourcePal": false,
        "numberOfSequentialFields": 250,
        "sampleRate": 17734476,
        "samplesPerUs": 14.330708661417322,
        "white16bIre": 54016
    }
}
```

## Field data

The following example shows a full set of field data including decoded VBI and drop-out information:

```json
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
        "pictureNumber": 18240,
        "pictureStopCode": false,
        "programmeStatusCode": {
            "isCxOn": true,
            "isFirstSide": true,
            "isFmFmMultiplex": false,
            "isParityCorrect": false,
            "isProgrammeDump": false,
            "isTeletextPresent": false,
            "isTwelveInchDisk": true,
            "isValid": true,
            "isVideoDigital": false,
            "soundMode": 1
        },
        "programmeStatusCodeAm2": {
            "isCopyAllowed": false,
            "isCxOn": true,
            "isFirstSide": true,
            "isTeletextPresent": false,
            "isTwelveInchDisk": true,
            "isValid": true,
            "isVideoSignalStandard": true,
            "soundMode": 1
        },
        "userCode": ""
    },
    "dropOuts": [
        {
            "endx": 473,
            "fieldLine": 192,
            "startx": 437
        }
    ],
    "isFieldEven": false,
    "sequentialFieldNumber": 98,
    "snr": 45,
    "vbi16": 9289758,
    "vbi17": 16351808,
    "vbi18": 16351808,
    "vsyncConfidencePercentage": 75
}
```
