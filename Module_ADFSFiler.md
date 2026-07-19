# Module: ADFSFiler

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ADFSFiler | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Discovered features


* Has argument parsing
* Has disc access
* Has nvram state
* Has services
* Has services fast
* Is desktop application
* Sets variables
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Desktop filer icon |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Desktop_ADFSFiler` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FilerDying` |
| :black_square_button:      | :black_square_button:       | `Service_MessageFileClosed` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartFiler` |
| :black_square_button:      | :black_square_button:       | `Service_StartedFiler` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCallV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_EnumerateFormats` |
| :black_square_button:      | :black_square_button:       | `Service_IdentifyDisc` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ADFS`
* `FileCore`
* `MessageTrans`
* `ShareFS`
* `Territory`
* `Wimp`


