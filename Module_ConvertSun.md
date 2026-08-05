# Module: ConvertSun


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ConvertSun | ROM modules | - | Built | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ConvertSun](https://ro64status.riscos.online/Module_ConvertSun-01-53d35918dbbfad58.png)



### Completeness

| Functionality | Services | Uses Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Relationships

![Diagram from Module_ConvertSun](https://ro64status.riscos.online/Module_ConvertSun-02-aa801b0a09c4c40f.png)

![Diagram from Module_ConvertSun](https://ro64status.riscos.online/Module_ConvertSun-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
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


*None*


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


* `ImageFileConvert`
* `MessageTrans`
* `SharedCLibrary`


