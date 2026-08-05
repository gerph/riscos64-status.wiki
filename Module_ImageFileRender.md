# Module: ImageFileRender

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ImageFileRender | ROM modules | - | Functional | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ImageFileRender](https://ro64status.riscos.online/Module_ImageFileRender-01-6c704074ac78c5ab.png)



### Completeness

| Commands | SWIs | Uses Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

ImageFileRender is the pluggable image-renderer registry and common rendering API. Renderer modules register/deregister capabilities; callers render, obtain bounds, transform images, declare fonts and enumerate renderer metadata without knowing a particular file format.



## Relationships

![Diagram from Module_ImageFileRender](https://ro64status.riscos.online/Module_ImageFileRender-02-aff02fc29abb9e36.png)

![Diagram from Module_ImageFileRender](https://ro64status.riscos.online/Module_ImageFileRender-03-ba44670b423e3d18.png)


## Discovered features


* Can print
* Has swis
* Is c
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*ImageFileRenderers` |
| :white_check_mark:      | :black_square_button:       | `*ImageFileViewer` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ImageFileRender_Render` (&562C0) |
| :white_check_mark:      | :black_square_button:       | `ImageFileRender_BBox` (&562C1) |
| :white_check_mark:      | :black_square_button:       | `ImageFileRender_Transform` (&562C2) |
| :white_check_mark:      | :black_square_button:       | `ImageFileRender_DeclareFonts` (&562C3) |
| :white_check_mark:      | :black_square_button:       | `ImageFileRender_Info` (&562C4) |
| :white_check_mark:      | :black_square_button:       | `ImageFileRender_RendererInfo` (&562C5) |
| :white_check_mark:      | :black_square_button:       | `ImageFileRender_Register` (&562C6) |
| :white_check_mark:      | :black_square_button:       | `ImageFileRender_Deregister` (&562C7) |
| :white_check_mark:      | :black_square_button:       | `ImageFileRender_EnumerateRenderers` (&562C8) |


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
| :white_check_mark:      | :black_square_button:       | `Service_ImageFileRender_Dying` |
| :white_check_mark:      | :black_square_button:       | `Service_ImageFileRender_RendererChanged` |
| :white_check_mark:      | :black_square_button:       | `Service_ImageFileRender_Started` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `DrawFile`
* `JPEG`
* `MessageTrans`
* `SharedCLibrary`
* `Wimp`


