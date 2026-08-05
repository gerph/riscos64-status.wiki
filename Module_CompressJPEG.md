# Module: CompressJPEG

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| CompressJPEG | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_CompressJPEG](https://ro64status.riscos.online/Module_CompressJPEG-01-4c6c76e7d7287d6b.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

CompressJPEG is the JPEG compression module, adapting the Independent JPEG Group codec to RISC OS module/SWI use. It is the compression-side counterpart to JPEG decoding/rendering components.



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/compressjpeg.html)


## Relationships

![Diagram from Module_CompressJPEG](https://ro64status.riscos.online/Module_CompressJPEG-02-6cb1afc96fc71645.png)

![Diagram from Module_CompressJPEG](https://ro64status.riscos.online/Module_CompressJPEG-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses dynamic area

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
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_Start` (&4A500) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_WriteLine` (&4A501) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_Finish` (&4A502) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_Comment` (&4A503) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_WriteLineExtended` (&4A504) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_5` (&4A505) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_6` (&4A506) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_7` (&4A507) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_8` (&4A508) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_9` (&4A509) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_10` (&4A50A) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_11` (&4A50B) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_12` (&4A50C) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_13` (&4A50D) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_14` (&4A50E) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_15` (&4A50F) |
| :white_check_mark:      | :black_square_button:       | `CompressJPEG_Transcode` (&4A510) |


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
* `CompressJPEG`
* `ImageFileConvert`
* `MessageTrans`
* `SharedCLibrary`


