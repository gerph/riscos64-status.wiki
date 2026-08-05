# Module: DOSFS

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DOSFS | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_DOSFS](https://ro64status.riscos.online/Module_DOSFS-01-50ac0b81f111fc5c.png)



### Completeness

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

DOSFS is a MultiFS image filing system for mounting and accessing PC DOS/FAT discs (or images). It translates DOS names, timestamps and on-disc layout into RISC OS filing-system operations and participates in the format-identification protocol.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/dosfsnew.html)


## Relationships

![Diagram from Module_DOSFS](https://ro64status.riscos.online/Module_DOSFS-02-d4416c98e758ec28.png)

![Diagram from Module_DOSFS](https://ro64status.riscos.online/Module_DOSFS-03-ba44670b423e3d18.png)


## Discovered features


* Has disc access
* Has file access
* Has services
* Has services fast
* Has swis
* Is c
* Sets variables
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Disc layouts |
| :white_check_mark:      | :black_square_button:       | Image filesystem |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*CopyBoot` |
| :white_check_mark:      | :black_square_button:       | `*DOSMap` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `DOSFS_DiscFormat` (&44B00) |
| :white_check_mark:      | :black_square_button:       | `DOSFS_LayoutStructure` (&44B01) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_CloseFile` |
| :white_check_mark:      | :black_square_button:       | `Service_DisplayFormatHelp` |
| :white_check_mark:      | :black_square_button:       | `Service_EnumerateFormats` |
| :white_check_mark:      | :black_square_button:       | `Service_FSRedeclare` |
| :white_check_mark:      | :black_square_button:       | `Service_IdentifyDisc` |
| :white_check_mark:      | :black_square_button:       | `Service_IdentifyFormat` |
| :white_check_mark:      | :black_square_button:       | `Service_LookupFileType` |
| :white_check_mark:      | :black_square_button:       | `Service_Memory` |
| :white_check_mark:      | :black_square_button:       | `Service_Reset` |
| :white_check_mark:      | :black_square_button:       | `Service_StartUpFS` |
| :white_check_mark:      | :black_square_button:       | `Service_WimpSaveDesktop` |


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


* `ADFS`
* `FileCore`
* `MessageTrans`
* `MimeMap`
* `SharedCLibrary`


