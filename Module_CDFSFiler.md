# Module: CDFSFiler

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| CDFSFiler | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Discovered features


* Has services
* Has services fast
* Is c
* Is desktop application
* Sets variables
* Uses logging
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Desktop filer icon |
| :white_check_mark:      | :black_square_button:       | Resourcefs files |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Desktop_CDFSFiler` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DiscDismounted` |
| :white_check_mark:      | :black_square_button:       | `Service_FilerDying` |
| :white_check_mark:      | :black_square_button:       | `Service_Memory` |
| :white_check_mark:      | :black_square_button:       | `Service_MessageFileClosed` |
| :white_check_mark:      | :black_square_button:       | `Service_Reset` |
| :white_check_mark:      | :black_square_button:       | `Service_StartFiler` |
| :white_check_mark:      | :black_square_button:       | `Service_StartedFiler` |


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


* `CD`
* `CDFS`
* `MessageTrans`
* `ResourceFS`
* `SharedCLibrary`
* `SysLog`
* `Territory`
* `Wimp`


