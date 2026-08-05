# Module: ColourTrans

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ColourTrans | ROM modules | Stub | Stub | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ColourTrans](https://ro64status.riscos.online/Module_ColourTrans-01-b5bf25deb2d7aa75.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

Colours is the ColourTrans/colour-translation rendering service. It tracks mode, calibration and palette-related changes and is used by rendering clients to map colours correctly between sprites, screen modes and output contexts.



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/colourtrans.html)


## Relationships

![Diagram from Module_ColourTrans](https://ro64status.riscos.online/Module_ColourTrans-02-84e62ab037009cab.png)

![Diagram from Module_ColourTrans](https://ro64status.riscos.online/Module_ColourTrans-03-ba44670b423e3d18.png)


## Discovered features


* Has directory access
* Has dynamic code
* Has file access
* Has services
* Has services fast
* Has swis
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Device-independent RGB colour selection |
| :black_square_button:      | :black_square_button:       | Weighted least-squares colour mapping (R:2, G:4, B:1) |
| :black_square_button:      | :black_square_button:       | Colour calibration for monitors and printers |
| :black_square_button:      | :black_square_button:       | Pixel translation table generation for sprites |
| :black_square_button:      | :black_square_button:       | Anti-aliasing colour range calculation for Font Manager |
| :black_square_button:      | :black_square_button:       | Colour model conversion: RGB to CIE (XYZ) |
| :black_square_button:      | :black_square_button:       | Colour model conversion: RGB to HSV |
| :black_square_button:      | :black_square_button:       | Colour model conversion: RGB to CMYK |
| :black_square_button:      | :black_square_button:       | Calibration table interpolation |
| :black_square_button:      | :black_square_button:       | Colour mapping cache management |
| :black_square_button:      | :black_square_button:       | Support for 2-colour modes |
| :black_square_button:      | :black_square_button:       | Support for 4-colour modes |
| :black_square_button:      | :black_square_button:       | Support for 16-colour modes |
| :black_square_button:      | :black_square_button:       | Support for 256-colour compacted palettes |
| :black_square_button:      | :black_square_button:       | Support for 256-colour fully-specified palettes |
| :black_square_button:      | :black_square_button:       | Support for 16-bit palettes |
| :black_square_button:      | :black_square_button:       | Support for 32-bit palettes |
| :black_square_button:      | :black_square_button:       | PixTrans: Support for targetting 2-colour modes |
| :black_square_button:      | :black_square_button:       | PixTrans: Support for targetting 4-colour modes |
| :black_square_button:      | :black_square_button:       | PixTrans: Support for targetting 16-colour modes |
| :black_square_button:      | :black_square_button:       | PixTrans: Support for targetting 256-colour compacted palettes |
| :black_square_button:      | :black_square_button:       | PixTrans: Support for targetting 256-colour fully-specified palettes |
| :black_square_button:      | :black_square_button:       | PixTrans: Support for targetting 16-bit palettes |
| :black_square_button:      | :black_square_button:       | PixTrans: Support for targetting 32-bit palettes |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*ColourTransLoadings` |
| :black_square_button:      | :black_square_button:       | `*ColourTransMap` |
| :black_square_button:      | :black_square_button:       | `*ColourTransMapSize` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ColourTrans_SelectTable` (&40740) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_SelectGCOLTable` (&40741) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReturnGCOL` (&40742) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_SetGCOL` (&40743) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReturnColourNumber` (&40744) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReturnGCOLForMode` (&40745) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReturnColourNumberForMode` (&40746) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReturnOppGCOL` (&40747) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_SetOppGCOL` (&40748) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReturnOppColourNumber` (&40749) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReturnOppGCOLForMode` (&4074A) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReturnOppColourNumberForMode` (&4074B) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_GCOLToColourNumber` (&4074C) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ColourNumberToGCOL` (&4074D) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReturnFontColours` (&4074E) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_SetFontColours` (&4074F) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_InvalidateCache` (&40750) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_SetCalibration` (&40751) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReadCalibration` (&40752) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ConvertDeviceColour` (&40753) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ConvertDevicePalette` (&40754) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ConvertRGBToCIE` (&40755) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ConvertCIEToRGB` (&40756) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_WriteCalibrationToFile` (&40757) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ConvertRGBToHSV` (&40758) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ConvertHSVToRGB` (&40759) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ConvertRGBToCMYK` (&4075A) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ConvertCMYKToRGB` (&4075B) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_ReadPalette` (&4075C) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_WritePalette` (&4075D) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_SetColour` (&4075E) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_MiscOp` (&4075F) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_WriteLoadingsToFile` (&40760) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_SetTextColour` (&40761) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_SetOppTextColour` (&40762) |
| :black_square_button:      | :black_square_button:       | `ColourTrans_GenerateTable` (&40763) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarted` |
| :black_square_button:      | :black_square_button:       | `Service_SwitchingOutputToSprite` |
| :black_square_button:      | :black_square_button:       | `Service_WimpSaveDesktop` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ColourV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_CalibrationChanged` |
| :black_square_button:      | :black_square_button:       | `Service_InvalidateCache` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ColourV` |
| :black_square_button:      | :black_square_button:       | `PaletteV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `Font`
* `MessageTrans`
* `Squash`


