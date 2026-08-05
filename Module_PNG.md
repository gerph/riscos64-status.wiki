# Module: PNG

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| PNG | ROM modules | - |  | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_PNG](https://ro64status.riscos.online/Module_PNG-01-b61fac6b325c2a13.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

PNG is the RISC OS PNG codec module, exposing SWIs to inspect PNG signatures/chunks/metadata, configure decoding and process image data. It requires ZLib for deflate compression and integrates with Wimp task lifecycle for task-associated processing.



## Relationships

![Diagram from Module_PNG](https://ro64status.riscos.online/Module_PNG-02-5e5adf24ccf258b2.png)

![Diagram from Module_PNG](https://ro64status.riscos.online/Module_PNG-03-ba44670b423e3d18.png)


## Discovered features


* Has file access
* Has services
* Has services fast
* Has swis
* Is c
* Uses dynamic area
* Uses heap dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | License info |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `PNG_Version` (&53BC0) |
| :white_check_mark:      | :black_square_button:       | `PNG_Signature` (&53BC1) |
| :white_check_mark:      | :black_square_button:       | `PNG_Structure` (&53BC2) |
| :white_check_mark:      | :black_square_button:       | `PNG_Chunk` (&53BC3) |
| :white_check_mark:      | :black_square_button:       | `PNG_Info` (&53BC4) |
| :white_check_mark:      | :black_square_button:       | `PNG_Time` (&53BC5) |
| :white_check_mark:      | :black_square_button:       | `PNG_Set` (&53BC6) |
| :white_check_mark:      | :black_square_button:       | `PNG_Compression` (&53BC7) |
| :white_check_mark:      | :black_square_button:       | `PNG_GetChunkInfo` (&53BC8) |
| :white_check_mark:      | :black_square_button:       | `PNG_SetChunkInfo` (&53BC9) |
| :white_check_mark:      | :black_square_button:       | `PNG_Functions` (&53BCA) |
| :white_check_mark:      | :black_square_button:       | `PNG_Greyscale` (&53BCB) |
| :white_check_mark:      | :black_square_button:       | `PNG_Process` (&53BCC) |
| :white_check_mark:      | :black_square_button:       | `PNG_Memory` (&53BCD) |
| :white_check_mark:      | :black_square_button:       | `PNG_GetInfo` (&53BCE) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |
| :white_check_mark:      | :black_square_button:       | `Service_WimpCloseDown` |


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


* `MessageTrans`
* `SharedCLibrary`
* `ZLib`


