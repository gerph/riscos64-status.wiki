# Module: WindowManager (Text rendering)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Wimp:TextRender | ROM modules | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-textrender) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_WindowManager_TextRender](https://ro64status.riscos.online/Module_WindowManager_TextRender-01-08b1e93cdc1cb195.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|  58.82% | 100.00% |  66.67% |


## Summary

The text rendering within the WindowManager is a big part of how icons
are drawn, and affects the operations that can be used on the rest of the
system. Text rendering can be initially implemented in the form of the
`Wimp_TextOp` operations, and then expanded to be used by other parts of
the system.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Text rendering |
| :white_check_mark:      | :white_check_mark:       | Text sizing |
| :white_check_mark:      | :white_check_mark:       | Text colouring |
| :white_check_mark:      | :white_check_mark:       | Text uses WimpSymbols font |
| :black_square_button:      | :black_square_button:       | Render flags: Bit 31: right justify |
| :black_square_button:      | :black_square_button:       | Render flags: Bit 30: align baseline to system font |
| :black_square_button:      | :black_square_button:       | Render flags: Bit 29: offsets within redraw window |
| :black_square_button:      | :black_square_button:       | Render flags: Bit 28: centre vertically |
| :black_square_button:      | :black_square_button:       | Sizing flags: Bit 31: coverage |
| :white_check_mark:      | :white_check_mark:       | `Wimp$Font*` honoured |
| :white_check_mark:      | :white_check_mark:       | System font rendering |
| :white_check_mark:      | :white_check_mark:       | System font rendering with scaling |
| :white_check_mark:      | :white_check_mark:       | Default font from NVRAM |
| :white_check_mark:      | :white_check_mark:       | Truncate with ellipsis |
| :white_check_mark:      | :white_check_mark:       | Read split point |
| :black_square_button:      | :black_square_button:       | Handle right-to-left text |
| :black_square_button:      | :black_square_button:       | Frees fonts on shutdown |


### Commands

*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Wimp_TextColour` (&400F0) |
| :white_check_mark:      | :white_check_mark:       | `Wimp_SetFontColours` (&400F3) |
| :white_check_mark:      | :white_check_mark:       | `Wimp_TextOp` (&400F9) |
| :white_check_mark:      | :white_check_mark:       | `Wimp_ReadSysInfo 8` (&400F2) |


### Services


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `Font`
