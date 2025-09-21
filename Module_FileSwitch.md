# Module: FileSwitch

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/fileswitchnew.html)

## Discovered features


* Has application environment
* Has directory access
* Has dynamic code
* Has file access
* Has nvram state
* Has services
* Has services fast
* Sets variables
* Uses console input
* Uses console output
* Uses dynamic area
* Uses heap dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Back` |
| :black_square_button:      | :black_square_button:       | `*CDir` |
| :black_square_button:      | :black_square_button:       | `*Cat` |
| :black_square_button:      | :black_square_button:       | `*Configure FileSystem` |
| :black_square_button:      | :black_square_button:       | `*Configure Truncate` |
| :black_square_button:      | :black_square_button:       | `*Copy` |
| :black_square_button:      | :black_square_button:       | `*Count` |
| :black_square_button:      | :black_square_button:       | `*Dir` |
| :black_square_button:      | :black_square_button:       | `*EnumDir` |
| :black_square_button:      | :black_square_button:       | `*Ex` |
| :black_square_button:      | :black_square_button:       | `*FileInfo` |
| :black_square_button:      | :black_square_button:       | `*Info` |
| :black_square_button:      | :black_square_button:       | `*LCat` |
| :black_square_button:      | :black_square_button:       | `*LEx` |
| :black_square_button:      | :black_square_button:       | `*Lib` |
| :black_square_button:      | :black_square_button:       | `*NoDir` |
| :black_square_button:      | :black_square_button:       | `*NoLib` |
| :black_square_button:      | :black_square_button:       | `*NoURD` |
| :black_square_button:      | :black_square_button:       | `*Rename` |
| :black_square_button:      | :black_square_button:       | `*Run` |
| :black_square_button:      | :black_square_button:       | `*SetType` |
| :black_square_button:      | :black_square_button:       | `*Shut` |
| :black_square_button:      | :black_square_button:       | `*ShutDown` |
| :black_square_button:      | :black_square_button:       | `*Stamp` |
| :black_square_button:      | :black_square_button:       | `*URD` |
| :black_square_button:      | :black_square_button:       | `*Up` |
| :black_square_button:      | :black_square_button:       | `*Wipe` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_CloseFile` |
| :black_square_button:      | :black_square_button:       | `Service_DiscDismounted` |
| :black_square_button:      | :black_square_button:       | `Service_Memory` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartUpFS` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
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
| :black_square_button:      | :black_square_button:       | `Service_CloseFile` |
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
| :black_square_button:      | :black_square_button:       | `Service_LookupFileType` |
| :black_square_button:      | :black_square_button:       | `Service_NewApplication` |


### Vectors


*None*


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_ModifyingFile` |
| :black_square_button:      | :black_square_button:       | `UpCall_NewApplication` |


### Modules


* `MessageTrans`
* `Territory`
* `Wimp`


