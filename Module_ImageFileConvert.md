# Module: ImageFileConvert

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


