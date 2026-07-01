# Module: Zipper

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Owner | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Zipper | ROM modules | - |  |  |  | not built in repo, not tested in repo |
| Zipper | Libraries | - | Built | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Zipper](https://ro64status.riscos.online/Module_Zipper-01-aa46389fe156ab75.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | License info |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipOpen` (&559C0) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipClose` (&559C1) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipInfo` (&559C2) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipEnumerate` (&559C3) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileInfo` (&559C4) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileOpen` (&559C5) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileClose` (&559C6) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileRead` (&559C7) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileEOF` (&559C8) |
| :white_check_mark:      | :black_square_button:       | `Zipper_9` (&559C9) |
| :white_check_mark:      | :black_square_button:       | `Zipper_10` (&559CA) |
| :white_check_mark:      | :black_square_button:       | `Zipper_11` (&559CB) |
| :white_check_mark:      | :black_square_button:       | `Zipper_12` (&559CC) |
| :white_check_mark:      | :black_square_button:       | `Zipper_13` (&559CD) |
| :white_check_mark:      | :black_square_button:       | `Zipper_14` (&559CE) |
| :white_check_mark:      | :black_square_button:       | `Zipper_15` (&559CF) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipOpen` (&559D0) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipClose` (&559D1) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipFileOpen` (&559D2) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipFileClose` (&559D3) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipFileWrite` (&559D4) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |
| :white_check_mark:      | :black_square_button:       | `Service_WimpCloseDown` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `MimeMap`
* `SharedCLibrary`
* `Territory`
* `ZLib`


