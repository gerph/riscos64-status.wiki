# Module: ScreenModes

## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Is hardware specific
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
| :white_check_mark:      | :black_square_button:       | `*LoadModeFile` |
| :white_check_mark:      | :black_square_button:       | `*VIDCBandwidthLimit` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ScreenModes_ReadInfo` (&487C0) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DisplayChanged` |
| :white_check_mark:      | :black_square_button:       | `Service_EnumerateScreenModes` |
| :white_check_mark:      | :black_square_button:       | `Service_ModeExtension` |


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
| :white_check_mark:      | :black_square_button:       | `?` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`


