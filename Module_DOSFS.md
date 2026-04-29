# Module: DOSFS

## Development status

![Diagram from Module_DOSFS](https://ro64status.riscos.online/Module_DOSFS-01-85793a4fd7c43a38.png)



### Completeness

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/dosfsnew.html)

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


