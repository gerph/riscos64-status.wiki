# Module: DrawFile

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/drawfile.html)

## Discovered features


* Can print
* Has argument parsing
* Has services
* Has services fast
* Has swis
* Is c
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Image conversion |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Render` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `DrawFile_Render` (&45540) |
| :white_check_mark:      | :black_square_button:       | `DrawFile_BBox` (&45541) |
| :white_check_mark:      | :black_square_button:       | `DrawFile_DeclareFonts` (&45542) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |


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
| :white_check_mark:      | :black_square_button:       | `Service_DrawObjectDeclareFonts` |
| :white_check_mark:      | :black_square_button:       | `Service_DrawObjectRender` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `ConvertPNG`
* `Draw`
* `Font`
* `FontMap`
* `ImageFileConvert`
* `JPEG`
* `MessageTrans`
* `PDriver`
* `SharedCLibrary`
* `Territory`
* `Wimp`


