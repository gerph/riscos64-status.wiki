# Module: ConvertBMP

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ConvertBMP | ROM modules | - | Built | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ConvertBMP](https://ro64status.riscos.online/Module_ConvertBMP-01-a418958c7343c0c4.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

ConvertBMP is an ImageFileConvert plugin that converts BMP/DIB images to RISC OS sprites and can produce BMP from sprites. It registers its capability through the common ImageFileConvert interface rather than imposing a format-specific API on applications.



## Relationships

![Diagram from Module_ConvertBMP](https://ro64status.riscos.online/Module_ConvertBMP-02-1a7c29c53b987437.png)

![Diagram from Module_ConvertBMP](https://ro64status.riscos.online/Module_ConvertBMP-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Image conversion |
| :white_check_mark:      | :black_square_button:       | License info |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ConvertBMP_CreateSpriteFromDIB` (&58940) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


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
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `ImageFileConvert`
* `MessageTrans`
* `SharedCLibrary`


