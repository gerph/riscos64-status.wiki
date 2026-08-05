# Module: DrawFile

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DrawFile | ROM modules | - | Built | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_DrawFile](https://ro64status.riscos.online/Module_DrawFile-01-aedff05fbe533bbb.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

DrawFile provides the stable SWI interface for rendering Draw files, calculating their bounding boxes and declaring their fonts. It is the consumer-facing wrapper around Draw module rendering.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/drawfile.html)


## Relationships

![Diagram from Module_DrawFile](https://ro64status.riscos.online/Module_DrawFile-02-2ed1ffae9e23c5ed.png)

![Diagram from Module_DrawFile](https://ro64status.riscos.online/Module_DrawFile-03-ba44670b423e3d18.png)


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
| :white_check_mark:      | :black_square_button:       | Render paths |
| :white_check_mark:      | :black_square_button:       | Uses font tables |
| :white_check_mark:      | :black_square_button:       | Render text |
| :white_check_mark:      | :black_square_button:       | Render text areas |
| :white_check_mark:      | :black_square_button:       | Render transformed text |
| :white_check_mark:      | :black_square_button:       | External render unknown objects |
| :white_check_mark:      | :black_square_button:       | Render object bounding boxes |
| :white_check_mark:      | :black_square_button:       | Can calculate the bounding box |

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


