**This note is only for developer(myself). It is not for players to read.**

# Chapter Creation
[![Chapter Creation](https://img.youtube.com/vi/MghwGVvKYoI/0.jpg)](https://www.youtube.com/watch?v=MghwGVvKYoI)

# Tool Memo
## Decrease Color
- FEB Core (Recommended): Needs .Net. Needs `libgdiplus` on non-Windows.
- FEA Core: Needs Java. [Patch for Map](https://github.com/laqieer/fe7-jp-stunning-tribble/blob/master/tool/map/MapImage.patch).

## Convert Voice
- [CKBtoWav](http://www.mediafire.com/file/s9wbc3bct1spb1a/CKBtoWav.zip): Only works on Windows (including WSL).
- [cktool](https://github.com/laqieer/ck/tree/2388e4e94dd96c331364ee03e70a8a00c8b67fe1): Includes Visual Studio project for Windows, XCode project for Mac and Makefile for Linux.

## Convert Animation
- [ssbp-Viewer](https://github.com/Deefunct/ssbp-Viewer): `Shift + Q`
  - [pival13's fork](https://github.com/pival13/ssbp-Viewer): `E`
- [ssbp2gif](https://github.com/laqieer/ssbp2gif)

## Space Analysis
- [MapViewer](https://github.com/govind-mukundan/MapViewer) (Recommended)
- [amap](https://www.sikorskiy.net/info/prj/amap/)

### Report for [v6.1](https://github.com/laqieer/fe7-jp-stunning-tribble/releases/tag/v6.1)

From: [analyze_map.py](https://github.com/laqieer/FEHR/blob/master/tool/analyze_map.py)

|Resource|Amount|Size (byte)|Percentage|
|---|---|---|---|
|Map|339|10,487,256|62.5%|
|Animation|64|1,548,115|9.2%|
|BG|79|1,225,188|7.3%|
|Voice|296|1,052,112|6.3%|
|BGM|121|514,488|3.1%|
|Text|NA|487,240|2.9%|