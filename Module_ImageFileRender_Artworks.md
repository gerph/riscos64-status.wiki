# Module: ImageFileRender_Artworks


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ImageFileRender_Artworks | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Relationships

![Diagram from Module_ImageFileRender_Artworks](https://ro64status.riscos.online/Module_ImageFileRender_Artworks-01-db4a915e52c401b5.png)

![Diagram from Module_ImageFileRender_Artworks](https://ro64status.riscos.online/Module_ImageFileRender_Artworks-02-ba44670b423e3d18.png)


## Discovered features


* Can print
* Has dynamic code
* Has services
* Has services fast
* Has swis
* Is c
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Image rendering |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `IFRArtworks_Render` (&56880) |
| :white_check_mark:      | :black_square_button:       | `IFRArtworks_BBox` (&56881) |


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


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `AWRender`
* `ImageFileRender`
* `MessageTrans`
* `PDriver`
* `SharedCLibrary`
* `Wimp`


