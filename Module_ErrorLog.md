# Module: ErrorLog


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ErrorLog | ROM modules | - | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |
| ErrorLog | Boot utilities | - | Built | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ErrorLog](https://ro64status.riscos.online/Module_ErrorLog-01-b45bf1072e681a1e.png)



### Completeness

| Functionality | Services | Uses Services | TOTAL |
| --- | --- | --- | --- |
| 100.00% | 100.00% | 100.00% | 100.00% |


## Relationships

![Diagram from Module_ErrorLog](https://ro64status.riscos.online/Module_ErrorLog-02-1d2d365a3eba1fef.png)

![Diagram from Module_ErrorLog](https://ro64status.riscos.online/Module_ErrorLog-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Is c
* Sets variables
* Uses logging

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | License info |
| :white_check_mark:      | :white_check_mark:       | Traps Wimp reported errors to SysLog |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Service_ErrorEnding` |
| :white_check_mark:      | :white_check_mark:       | `Service_ErrorStarting` |
| :white_check_mark:      | :white_check_mark:       | `Service_TaskManagerAcknowledgements` |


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
| :white_check_mark:      | :white_check_mark:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`
* `SysLog`
* `TaskManager`
* `Wimp`


