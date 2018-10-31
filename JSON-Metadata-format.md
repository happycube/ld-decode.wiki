# Supported JSON data types

| **Name** | **Qt Equivalent** | **Description** |
| --- | --- | --- |
| String | QString | String of UTF-8 characters |
| Number | qint32 or qreal | Integer or real number |
| JSON object | Object | Object |
| Array | Vector | Vector of another type |
| Boolean | Qbool | Boolean value of true or false |

# Objects

## metaData

| **Name** | **Type** |
| --- | --- |
| videoParameters | Object videoParameters |
| pcmAudioParameters | Object pcmAudioParameters |
| frames | Array frame |

## videoParameters

| **Name** | **Type** |
| --- | --- |
| numberOfSequentialFrames | Integer |
| isSourcePal | Boolean |
| isFrameOrderEvenOdd | Boolean |
| colourBurstStart | Integer |
| colourBurstEnd | Integer |
| blackLevelStart | Integer |
| blackLevelEnd | Integer |
| activeVideoEnd | Integer |
| white16bIre | Integer |
| black16bIre | Integer |
| samplesPerUs | Real number |
| frameWidth | Integer |
| frameHeight | Integer |
| sampleRate | Integer |
| fsc | Integer |

## pcmAudioParameters

| **Name** | **Type** |
| --- | --- |
| sampleRate | Integer |
| isLittleEndian | Boolean |
| isSigned | Boolean |
| bits | Integer |

## frame

| **Name** | **Type** |
| --- | --- |
| sequentialFrameNumber | Integer |
| vsyncConfidencePercentage | Integer |
| snr | Real number |
| line16Vbi | Integer |
| line17Vbi | Integer |
| line18Vbi | Integer |
| decodedVbi | Object decodedVbi |
| dropOuts | Array dropOut |

## decodedVbi

| **Name** | **Type** |
| --- | --- |
| discType | Enum discTypes (integer) |
| isLeadIn | Boolean |
| isLeadOut | Boolean |
| userCode | String |
| pictureNumber | Integer |
| pictureStopCode | Boolean |
| chapterNumber | Integer |
| clvProgrammeTimeCode | Object clvProgrammeTimeCode |
| programmeStatusCode | Object programmeStatusCode |
| clvPictureNumber | Object clvPictureNumber |

## programmeTimeCode

| **Name** | **Type** |
| --- | --- |
| hours | Number (integer) |
| minutes | Number (integer) |

## clvProgrammeTimeCode

| **Name** | **Type** |
| --- | --- |
| hours | Number (integer) |
| minutes | Number (integer) |

## programmeStatusCode

| **Name** | **Type** |
| --- | --- |
| isCxOn | Boolean |
| isTwelveInchDisk | Boolean |
| isFirstSide | Boolean |
| isTeletextPresent | Boolean |
| isProgrammeDump | Boolean |
| isFmFmMultiplex | Boolean |
| isVideoDigital | Boolean |
| soundMode | Enum – soundModes (integer) |
| isParityCorrect | Boolean |

## clvPictureNumber

| **Name** | **Type** |
| --- | --- |
| seconds | Number (integer) |
| pictureNumber | Number (integer) |

## dropOut

| **Name** | **Type** |
| --- | --- |
| startx | Integer |
| endx | Integer |
| scanLine | Integer |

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
