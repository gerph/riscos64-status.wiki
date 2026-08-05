# Module: ImageFileConvert

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ImageFileConvert | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ImageFileConvert](https://ro64status.riscos.online/Module_ImageFileConvert-01-d9b27c13e9eb9903.png)



### Completeness

| Functionality | Commands | SWIs | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

ImageFileConvert is the companion pluggable image-converter registry. It lets converter modules register their formats and lets callers convert/enumerate/query converters through one API; it tracks ImageFileRender lifetime because conversion can require rendering support.



## Relationships

![Diagram from Module_ImageFileConvert](https://ro64status.riscos.online/Module_ImageFileConvert-02-e4a808fe071ad9d1.png)

![Diagram from Module_ImageFileConvert](https://ro64status.riscos.online/Module_ImageFileConvert-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses dynamic area
* Uses image conversion

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Image rendering |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*ImageFileConverters` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ImageFileConvert_Convert` (&56840) |
| :white_check_mark:      | :black_square_button:       | `ImageFileConvert_MiscOp` (&56841) |
| :white_check_mark:      | :black_square_button:       | `ImageFileConvert_ConverterInfo` (&56842) |
| :white_check_mark:      | :black_square_button:       | `ImageFileConvert_Register` (&56843) |
| :white_check_mark:      | :black_square_button:       | `ImageFileConvert_Deregister` (&56844) |
| :white_check_mark:      | :black_square_button:       | `ImageFileConvert_EnumerateConverters` (&56845) |


### Services


*None*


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
| :white_check_mark:      | :black_square_button:       | `Service_ImageFileConvert_ConverterChanged` |
| :white_check_mark:      | :black_square_button:       | `Service_ImageFileConvert_Dying` |
| :white_check_mark:      | :black_square_button:       | `Service_ImageFileConvert_Started` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ImageFileConvert`
* `ImageFileRender`
* `MessageTrans`
* `SharedCLibrary`


