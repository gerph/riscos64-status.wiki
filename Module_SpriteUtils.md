# Module: SpriteUtils

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SpriteUtils | ROM modules | Stub | Stub | Gerph |  | 32-bit built, 64-bit built, tests disabled in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SpriteUtils](https://ro64status.riscos.online/Module_SpriteUtils-01-3c71e471e932eb41.png)



### Completeness

| Functionality | Commands | Vectors | TOTAL |
| --- | --- | --- | --- |
|   0.00% | 100.00% |   0.00% |  88.24% |


## Summary

SpriteUtils is a sprite manipulation utility module. It claims an OS vector and provides shared sprite functions used by graphical clients, with separate message and workspace support.



## Relationships

![Diagram from Module_SpriteUtils](https://ro64status.riscos.online/Module_SpriteUtils-02-ef61c1f41e0c91f2.png)

![Diagram from Module_SpriteUtils](https://ro64status.riscos.online/Module_SpriteUtils-03-ba44670b423e3d18.png)


## Discovered features


* Has nvram state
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

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*SChoose` |
| :white_check_mark:      | :white_check_mark:       | `*SCopy` |
| :white_check_mark:      | :white_check_mark:       | `*SDelete` |
| :white_check_mark:      | :white_check_mark:       | `*SFlipX` |
| :white_check_mark:      | :white_check_mark:       | `*SFlipY` |
| :white_check_mark:      | :white_check_mark:       | `*SGet` |
| :white_check_mark:      | :white_check_mark:       | `*SInfo` |
| :white_check_mark:      | :white_check_mark:       | `*SList` |
| :white_check_mark:      | :white_check_mark:       | `*SLoad` |
| :white_check_mark:      | :white_check_mark:       | `*SMerge` |
| :white_check_mark:      | :white_check_mark:       | `*SNew` |
| :white_check_mark:      | :white_check_mark:       | `*SRename` |
| :white_check_mark:      | :white_check_mark:       | `*SSave` |
| :white_check_mark:      | :white_check_mark:       | `*ScreenLoad` |
| :white_check_mark:      | :white_check_mark:       | `*ScreenSave` |


### SWIs


*None*


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `SpriteV` |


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


* `MessageTrans`


