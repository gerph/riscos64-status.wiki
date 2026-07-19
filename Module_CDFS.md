# Module: CDFS

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| CDFS | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_CDFS](https://ro64status.riscos.online/Module_CDFS-01-6c69b69d120d0732.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Discovered features


* Has cd access
* Has nvram state
* Has services
* Has services fast
* Has swis
* Sets variables
* Uses console output
* Uses dynamic area
* Uses heap dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Filesystem |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Bye` |
| :black_square_button:      | :black_square_button:       | `*CDDevices` |
| :black_square_button:      | :black_square_button:       | `*CDFS` |
| :black_square_button:      | :black_square_button:       | `*CDSpeed` |
| :black_square_button:      | :black_square_button:       | `*Configure CDROMBuffers` |
| :black_square_button:      | :black_square_button:       | `*Configure CDROMDrives` |
| :black_square_button:      | :black_square_button:       | `*Dismount` |
| :black_square_button:      | :black_square_button:       | `*Drive` |
| :black_square_button:      | :black_square_button:       | `*Eject` |
| :black_square_button:      | :black_square_button:       | `*Lock` |
| :black_square_button:      | :black_square_button:       | `*Mount` |
| :black_square_button:      | :black_square_button:       | `*Play` |
| :black_square_button:      | :black_square_button:       | `*PlayList` |
| :black_square_button:      | :black_square_button:       | `*PlayMSF` |
| :black_square_button:      | :black_square_button:       | `*Stop` |
| :black_square_button:      | :black_square_button:       | `*Supported` |
| :black_square_button:      | :black_square_button:       | `*Unlock` |
| :black_square_button:      | :black_square_button:       | `*Whichdisc` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `CDFS_ConvertDriveToDevice` (&41E80) |
| :black_square_button:      | :black_square_button:       | `CDFS_SetBufferSize` (&41E81) |
| :black_square_button:      | :black_square_button:       | `CDFS_GetBufferSize` (&41E82) |
| :black_square_button:      | :black_square_button:       | `CDFS_SetNumberOfDrives` (&41E83) |
| :black_square_button:      | :black_square_button:       | `CDFS_GetNumberOfDrives` (&41E84) |
| :black_square_button:      | :black_square_button:       | `CDFS_GiveFileType` (&41E85) |
| :black_square_button:      | :black_square_button:       | `CDFS_DescribeDisc` (&41E86) |
| :black_square_button:      | :black_square_button:       | `CDFS_WhereIsFile` (&41E87) |
| :black_square_button:      | :black_square_button:       | `CDFS_Truncation` (&41E88) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |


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
| :black_square_button:      | :black_square_button:       | `Service_DiscDismounted` |


### Vectors


*None*


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_MediaNotPresent` |
| :black_square_button:      | :black_square_button:       | `UpCall_MediaSearchEnd` |


### Modules


* `CD`
* `CDFS`
* `MessageTrans`
* `MimeMap`


