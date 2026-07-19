# Module: WindowManager (Fonts)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Wimp:Fonts | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_WindowManager_Fonts](https://ro64status.riscos.online/Module_WindowManager_Fonts-01-27e4050c2829acd5.png)



### Completeness

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

The Fonts in the Window Manager are handled in a special way because of the use
of system fonts or antialiased fonts, and the use of the C1 control code range
for window furniture. The implementation here will lead into the work towards
the TextRender subcomponent.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | System font character definition |
| :black_square_button:      | :black_square_button:       | NVRAM configuration of font |
| :black_square_button:      | :black_square_button:       | `Wimp$Font` system variable |
| :black_square_button:      | :black_square_button:       | `Wimp$FontSize` system variable |
| :black_square_button:      | :black_square_button:       | `Wimp$FontWidth` system variable |
| :black_square_button:      | :black_square_button:       | System font use |
| :black_square_button:      | :black_square_button:       | Antialiased font use |
| :black_square_button:      | :black_square_button:       | Symbol substitution |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Configure WimpFont` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo` (&400F2) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetFontColours` (&400F3) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetColourMapping` (&400F8) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_SwitchingOutputToSprite` |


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


