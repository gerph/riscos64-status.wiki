# Module: BufferManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| BufferManager | ROM modules | Internals | Internals | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_BufferManager](https://ro64status.riscos.online/Module_BufferManager-01-032c81e012e4a11f.png)



### Completeness

| SWIs | Services | Vectors | Others | Uses Services | Uses Vectors | Uses Events | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  95.00% |   0.00% |  50.00% |  80.00% | 100.00% | 100.00% | 100.00% | 100.00% |  82.86% |


## Summary

BufferManager owns shared character buffers used by DeviceFS-backed drivers. It links devices to buffers, schedules filling/emptying, and drives the BufferFilling/BufferEmptying upcall path used by serial and parallel-style devices.



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/bufferman.html)


## Relationships

![Diagram from Module_BufferManager](https://ro64status.riscos.online/Module_BufferManager-02-c68ed055700b1eae.png)

![Diagram from Module_BufferManager](https://ro64status.riscos.online/Module_BufferManager-03-ba44670b423e3d18.png)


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
| :white_check_mark:      | :white_check_mark:       | `Buffer_Create` (&42940) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_Remove` (&42941) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_Register` (&42942) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_Deregister` (&42943) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_ModifyFlags` (&42944) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_LinkDevice` (&42945) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_UnlinkDevice` (&42946) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_GetInfo` (&42947) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_Threshold` (&42948) |
| :white_check_mark:      | :black_square_button:       | `Buffer_InternalInfo` (&42949) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `CNPV` |
| :white_check_mark:      | :black_square_button:       | `INSV` |
| :white_check_mark:      | :black_square_button:       | `REMV` |


### Events


*None*


### UpCalls


*None*


### Others


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Call device for wakeup |
| :black_square_button:      | :black_square_button:       | Call device for owner change |
| :white_check_mark:      | :white_check_mark:       | System buffer `SerialIn` (1) |
| :white_check_mark:      | :white_check_mark:       | System buffer `SerialOut` (2) |
| :white_check_mark:      | :white_check_mark:       | System buffer `Keyboard` (0) |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `InsertByte`   (0)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `InsertBlock`  (1)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `RemoveByte`   (2)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `RemoveBlock`  (3)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `ExamineByte`  (4)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `ExamineBlock` (5)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `UsedSpace`    (6)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `FreeSpace`    (7)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `PurgeBuffer`  (8)  |
| :black_square_button:      | :black_square_button:       | Fast dispatch `NextBlock`    (9)  |


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Service_BufferStarting` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `UpCallV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Event_InputFull` |
| :white_check_mark:      | :white_check_mark:       | `Event_OutputEmpty` |


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `UpCall_BufferEmptying` |
| :white_check_mark:      | :white_check_mark:       | `UpCall_BufferFilling` |


### Modules


* `MessageTrans`


