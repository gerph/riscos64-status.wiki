# Module: WindowManager (Introspection)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Wimp:Introspection | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_WindowManager_Introspection](https://ro64status.riscos.online/Module_WindowManager_Introspection-01-00652c8a7a935fe9.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Summary

The WindowManager provides a few calls for reading information about itself
and the system's configuration. These can largely be implemented before the
functions themselves, providing dummy or error responses.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 0` (Tasks Active) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 1` (Mode) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 2` (Read Sprite Suffix) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 3` (Desktop State) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 4` (Write Direction) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 5` (Current Task) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 6` (Swapping) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 7` (Wimp Version) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 8` (System Font) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 9` (Tool Sprites) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 10` (IconBar) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 11` (App Space Size) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 12` (Messages Debug) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 13` (Memory Debug) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 14` (Translation Tables) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 15` (Iconise Button) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 16` (Base Of Sprites) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 17` (Scroll Pause) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 18` (Task Pollword) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 19` (Base Of Sprites2) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 20` (Special Highlights) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 21` (Text Selections) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 22` (Cursor Colour) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 23` (Drag Move Delay) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 24` (DClick Move Delay) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 25` (Auto-Menu Delays) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 26` (Iconbar Scrolling) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 27` (Edge Notify Delay) |


### Commands

*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo` (&400F2) |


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
