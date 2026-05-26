# Module: ErrorLog

## Development status

![Diagram from Module_ErrorLog](https://ro64status.riscos.online/Module_ErrorLog-01-3b27411b88870ba7.png)



### Completeness

| Functionality | Services | Uses Services | TOTAL |
| --- | --- | --- | --- |
| 100.00% | 100.00% | 100.00% | 100.00% |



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


