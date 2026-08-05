# Module: FontManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FontManager | ROM modules | Stub | Stub | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FontManager](https://ro64status.riscos.online/Module_FontManager-01-b6abba03b4f7b3ef.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

Fonts is the Font Manager: it manages font resources and rendering/printing support, reacts to mode, reset, Wimp error and territory changes, and issues the internationalisation service used by other text/rendering components.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/fontmanager.html)


## Relationships

![Diagram from Module_FontManager](https://ro64status.riscos.online/Module_FontManager-02-dc4a11898f267772.png)

![Diagram from Module_FontManager](https://ro64status.riscos.online/Module_FontManager-03-ba44670b423e3d18.png)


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
| :black_square_button:      | :black_square_button:       | Anti-aliased rendering (up to 16 shades) |
| :black_square_button:      | :black_square_button:       | Sub-pixel positioning |
| :black_square_button:      | :black_square_button:       | Internal millipoint precision (1/72000 inch) |
| :black_square_button:      | :black_square_button:       | Understands font qualifiers |
| :arrow_forward:      | :black_square_button:       | Supports Encodings |
| :black_square_button:      | :black_square_button:       | Parses Paint control sequences |
| :black_square_button:      | :black_square_button:       | Executes Paint control sequences |
| :black_square_button:      | :black_square_button:       | Control: Move (9) |
| :black_square_button:      | :black_square_button:       | Control: Move (11) |
| :black_square_button:      | :black_square_button:       | Control: Matrix (27) |
| :black_square_button:      | :black_square_button:       | Control: Matrix (28) |
| :black_square_button:      | :black_square_button:       | Control: GCOL (17) |
| :black_square_button:      | :black_square_button:       | Control: GCOL (18) |
| :black_square_button:      | :black_square_button:       | Control: RGB (19) |
| :black_square_button:      | :black_square_button:       | Control: Comment (21) |
| :black_square_button:      | :black_square_button:       | Control: Underline (25) |
| :black_square_button:      | :black_square_button:       | Control: Font (26) |
| :black_square_button:      | :black_square_button:       | Supports current font on SWI bits |
| :black_square_button:      | :black_square_button:       | Caches font bitmaps |
| :black_square_button:      | :black_square_button:       | Future RGB after sizing |
| :black_square_button:      | :black_square_button:       | Future font after sizing |
| :black_square_button:      | :black_square_button:       | Sizing strings |
| :black_square_button:      | :black_square_button:       | Sizing: Covered area |
| :black_square_button:      | :black_square_button:       | Sizing: Ending baseline |
| :black_square_button:      | :black_square_button:       | Sizing: Use OS units |
| :black_square_button:      | :black_square_button:       | Sizing: Use matrix |
| :black_square_button:      | :black_square_button:       | Sizing: Return matrix |
| :black_square_button:      | :black_square_button:       | Sizing: For caret position |
| :black_square_button:      | :black_square_button:       | Line split point calculation |
| :black_square_button:      | :black_square_button:       | Render: Matrix |
| :black_square_button:      | :black_square_button:       | Render: Clipped |
| :black_square_button:      | :black_square_button:       | Render: Justified |
| :black_square_button:      | :black_square_button:       | Render: Rubout |
| :black_square_button:      | :black_square_button:       | Render: Kerning |
| :black_square_button:      | :black_square_button:       | Render: Writing direction |
| :black_square_button:      | :black_square_button:       | Render: Use OS units |
| :black_square_button:      | :black_square_button:       | ListFonts enumeration |
| :black_square_button:      | :black_square_button:       | Reads RISC OS fonts |
| :black_square_button:      | :black_square_button:       | Supports outline fonts |
| :black_square_button:      | :black_square_button:       | Supports bitmap fonts |
| :arrow_forward:      | :black_square_button:       | Creates font menus |
| :black_square_button:      | :black_square_button:       | Decodes font menus |
| :black_square_button:      | :black_square_button:       | Convert font path to draw paths |
| :black_square_button:      | :black_square_button:       | Font redirection to memory (Draw format) |
| :arrow_forward:      | :black_square_button:       | Font caret rendering |
| :black_square_button:      | :black_square_button:       | Character bounding box calculations |
| :black_square_button:      | :black_square_button:       | String bounding box calculations |
| :black_square_button:      | :black_square_button:       | Supports font substitution |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Configure FontMax` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax1` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax2` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax3` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax4` |
| :black_square_button:      | :black_square_button:       | `*Configure FontMax5` |
| :black_square_button:      | :black_square_button:       | `*Configure FontSize` |
| :black_square_button:      | :black_square_button:       | `*FontCat` |
| :black_square_button:      | :black_square_button:       | `*FontInstall` |
| :black_square_button:      | :black_square_button:       | `*FontLibrary` |
| :black_square_button:      | :black_square_button:       | `*FontList` |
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


