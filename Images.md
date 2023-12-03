# How to format images

Background size: `360 x 360`
Center image: `40 x 40`
Pointer size: `40 x 200`

## Image naming
Images have an index in the json file. 3 refers to 003.png and 33 refers to 033.png.

## Image placing
Center image:
```
"SecCenterImage": {
 "X": 160,
 "Y": 160,
 "ImageIndex": 2
}
```
Seconds, minutes and hours pointer:
```
"Hours": {
 "OnlyBorder": false,
 "Color": "0x00000000",
 "CenterOffset": {
  "X": 0,
  "Y": 0
 },
 "Image": {
  "X": 22,
  "Y": 180,
  "ImageIndex": 1
 }
},
"Minutes": {
 "OnlyBorder": false,
 "Color": "0x00000000",
 "CenterOffset": {
  "X": 0,
  "Y": 0
 },
 "Image": {
  "X": 22,
  "Y": 180,
  "ImageIndex": 3
 }
},
"Seconds": {
 "OnlyBorder": false,
 "Color": "0x00000000",
 "CenterOffset": {
  "X": 0,
  "Y": 0
 },
 "Image": {
  "X": 22,
  "Y": 180,
  "ImageIndex": 4
 }
}