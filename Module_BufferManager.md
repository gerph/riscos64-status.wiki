# Module: BufferManager

## Discovered features


* Has services
* Has services fast
* Has swis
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


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Buffer_Create` (&42940) |
| :black_square_button:      | :black_square_button:       | `Buffer_Remove` (&42941) |
| :black_square_button:      | :black_square_button:       | `Buffer_Register` (&42942) |
| :black_square_button:      | :black_square_button:       | `Buffer_Deregister` (&42943) |
| :black_square_button:      | :black_square_button:       | `Buffer_ModifyFlags` (&42944) |
| :black_square_button:      | :black_square_button:       | `Buffer_LinkDevice` (&42945) |
| :black_square_button:      | :black_square_button:       | `Buffer_UnlinkDevice` (&42946) |
| :black_square_button:      | :black_square_button:       | `Buffer_GetInfo` (&42947) |
| :black_square_button:      | :black_square_button:       | `Buffer_Threshold` (&42948) |
| :black_square_button:      | :black_square_button:       | `Buffer_InternalInfo` (&42949) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `CNPV` |
| :black_square_button:      | :black_square_button:       | `INSV` |
| :black_square_button:      | :black_square_button:       | `REMV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_BufferStarting` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCallV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_InputFull` |
| :black_square_button:      | :black_square_button:       | `Event_OutputEmpty` |


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_BufferEmptying` |
| :black_square_button:      | :black_square_button:       | `UpCall_BufferFilling` |


### Modules


* `MessageTrans`


