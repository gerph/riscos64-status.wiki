# Module: ColourTrans

## Development status

```mermaid
---
    # Frontmatter config, YAML comments
    displayMode: compact
    config:
        theme: forest
        themeCSS: |
            #automated { fill: #903498; }
            #automated_started { fill: #903498; opacity: 72%; }
            #automated_expected { fill: #903498; opacity: 72%; }
            #automated_none { fill: #903498; opacity: 33%; }
            #automated_expected-text { fill: none; }
            #built { fill: #90BC1A; }
            #built_started { fill: #90BC1A; opacity: 72%; }
            #built_expected { fill: #90BC1A; opacity: 72%; }
            #built_none { fill: #90BC1A; opacity: 33%; }
            #built_expected-text { fill: none; }
            #complete { fill: #21B534; }
            #complete_started { fill: #21B534; opacity: 72%; }
            #complete_expected { fill: #21B534; opacity: 72%; }
            #complete_none { fill: #21B534; opacity: 33%; }
            #complete_expected-text { fill: none; }
            #functional { fill: #0095AC; }
            #functional_started { fill: #0095AC; opacity: 72%; }
            #functional_expected { fill: #0095AC; opacity: 72%; }
            #functional_none { fill: #0095AC; opacity: 33%; }
            #functional_expected-text { fill: none; }
            #internals { fill: #1F64AD; }
            #internals_started { fill: #1F64AD; opacity: 72%; }
            #internals_expected { fill: #1F64AD; opacity: 72%; }
            #internals_none { fill: #1F64AD; opacity: 33%; }
            #internals_expected-text { fill: none; }
            #investigate { fill: #E03524; }
            #investigate_started { fill: #E03524; opacity: 72%; }
            #investigate_expected { fill: #E03524; opacity: 72%; }
            #investigate_none { fill: #E03524; opacity: 33%; }
            #investigate_expected-text { fill: none; }
            #prototype { fill: #FFC200; }
            #prototype_started { fill: #FFC200; opacity: 72%; }
            #prototype_expected { fill: #FFC200; opacity: 72%; }
            #prototype_none { fill: #FFC200; opacity: 33%; }
            #prototype_expected-text { fill: none; }
            #stub { fill: #F07C12; }
            #stub_started { fill: #F07C12; opacity: 72%; }
            #stub_expected { fill: #F07C12; opacity: 72%; }
            #stub_none { fill: #F07C12; opacity: 33%; }
            #stub_expected-text { fill: none; }
            #tested { fill: #4040A0; }
            #tested_started { fill: #4040A0; opacity: 72%; }
            #tested_expected { fill: #4040A0; opacity: 72%; }
            #tested_none { fill: #4040A0; opacity: 33%; }
            #tested_expected-text { fill: none; }

            .grid text { text-anchor: start !important;}
            g text.sectionTitle:first-child { font-style: italic; }
            #heading { rx: 0px; stroke: #487e3a; stroke-width: 1px; }

            .section0 { fill: #ffffff }
        gantt:
            useWidth: 800
            rightPadding: 0
            leftPadding: 150
            topAxis: true  #false
            numberSectionStyles: 2
---
gantt
    title ColourTrans development
    dateFormat YYYY
    axisFormat  
    tickInterval 12month

    section Phase / Status
    Investigate         : investigate,      1901, 1y
    Stub                : stub,             1902, 1y
    Prototype           : prototype,        1903, 1y
    Built               : built,            1904, 1y
    Internals           : internals,        1905, 1y
    Functional          : functional,       1906, 1y
    Complete            : complete,         1907, 1y
    Tested              : tested,           1908, 1y
    Automated           : automated,        1909, 1y


    section Current status

    section Phase #2
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y

    section Phase #3
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y

    section Phase #4
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |




## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/colourtrans.html)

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


