# Module: FontManager

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/fontmanager.html)

## Discovered features


* Has directory access
* Has file access
* Has nvram state
* Has services
* Has services fast
* Has swis
* Sets variables
* Uses console output
* Uses dynamic area
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Graphics extension |
| :black_square_button:      | :black_square_button:       | Graphics output |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Configure FontMax` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax1` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax2` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax3` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax4` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax5` |
| :black_square_button:      | :black_square_button:       | `*FontCat` |
| :black_square_button:      | :black_square_button:       | `*FontInstall` |
| :black_square_button:      | :black_square_button:       | `*FontLibrary` |
| :black_square_button:      | :black_square_button:       | `*FontRemove` |
| :black_square_button:      | :black_square_button:       | `*LoadFontCache` |
| :black_square_button:      | :black_square_button:       | `*SaveFontCache` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Font_CacheAddr` (&40080) |
| :black_square_button:      | :black_square_button:       | `Font_FindFont` (&40081) |
| :black_square_button:      | :black_square_button:       | `Font_LoseFont` (&40082) |
| :black_square_button:      | :black_square_button:       | `Font_ReadDefn` (&40083) |
| :black_square_button:      | :black_square_button:       | `Font_ReadInfo` (&40084) |
| :black_square_button:      | :black_square_button:       | `Font_StringWidth` (&40085) |
| :black_square_button:      | :black_square_button:       | `Font_Paint` (&40086) |
| :black_square_button:      | :black_square_button:       | `Font_Caret` (&40087) |
| :black_square_button:      | :black_square_button:       | `Font_ConverttoOS` (&40088) |
| :black_square_button:      | :black_square_button:       | `Font_Converttopoints` (&40089) |
| :black_square_button:      | :black_square_button:       | `Font_SetFont` (&4008A) |
| :black_square_button:      | :black_square_button:       | `Font_CurrentFont` (&4008B) |
| :black_square_button:      | :black_square_button:       | `Font_FutureFont` (&4008C) |
| :black_square_button:      | :black_square_button:       | `Font_FindCaret` (&4008D) |
| :black_square_button:      | :black_square_button:       | `Font_CharBBox` (&4008E) |
| :black_square_button:      | :black_square_button:       | `Font_ReadScaleFactor` (&4008F) |
| :black_square_button:      | :black_square_button:       | `Font_SetScaleFactor` (&40090) |
| :black_square_button:      | :black_square_button:       | `Font_ListFonts` (&40091) |
| :black_square_button:      | :black_square_button:       | `Font_SetFontColours` (&40092) |
| :black_square_button:      | :black_square_button:       | `Font_SetPalette` (&40093) |
| :black_square_button:      | :black_square_button:       | `Font_ReadThresholds` (&40094) |
| :black_square_button:      | :black_square_button:       | `Font_SetThresholds` (&40095) |
| :black_square_button:      | :black_square_button:       | `Font_FindCaretJ` (&40096) |
| :black_square_button:      | :black_square_button:       | `Font_StringBBox` (&40097) |
| :black_square_button:      | :black_square_button:       | `Font_ReadColourTable` (&40098) |
| :black_square_button:      | :black_square_button:       | `Font_MakeBitmap` (&40099) |
| :black_square_button:      | :black_square_button:       | `Font_UnCacheFile` (&4009A) |
| :black_square_button:      | :black_square_button:       | `Font_SetFontMax` (&4009B) |
| :black_square_button:      | :black_square_button:       | `Font_ReadFontMax` (&4009C) |
| :black_square_button:      | :black_square_button:       | `Font_ReadFontPrefix` (&4009D) |
| :black_square_button:      | :black_square_button:       | `Font_SwitchOutputToBuffer` (&4009E) |
| :black_square_button:      | :black_square_button:       | `Font_ReadFontMetrics` (&4009F) |
| :black_square_button:      | :black_square_button:       | `Font_DecodeMenu` (&400A0) |
| :black_square_button:      | :black_square_button:       | `Font_ScanString` (&400A1) |
| :black_square_button:      | :black_square_button:       | `Font_SetColourTable` (&400A2) |
| :black_square_button:      | :black_square_button:       | `Font_CurrentRGB` (&400A3) |
| :black_square_button:      | :black_square_button:       | `Font_FutureRGB` (&400A4) |
| :black_square_button:      | :black_square_button:       | `Font_ReadEncodingFilename` (&400A5) |
| :black_square_button:      | :black_square_button:       | `Font_FindField` (&400A6) |
| :black_square_button:      | :black_square_button:       | `Font_ApplyFields` (&400A7) |
| :black_square_button:      | :black_square_button:       | `Font_LookupFont` (&400A8) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_Print` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryManagerLoaded` |
| :black_square_button:      | :black_square_button:       | `Service_WimpReportError` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UKPLOTV` |
| :black_square_button:      | :black_square_button:       | `UKVDU23V` |
| :black_square_button:      | :black_square_button:       | `VDUXV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FontsChanged` |
| :black_square_button:      | :black_square_button:       | `Service_International` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `PaletteV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `Draw`
* `Font`
* `Hourglass`
* `InverseTable`
* `MessageTrans`
* `PDriver`
* `Super`
* `Territory`
* `Wimp`


