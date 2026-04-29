# Module: ErrorLog

## Development status

![Diagram from Module_ErrorLog](https://ro64status.riscos.online/Module_ErrorLog-01-f56173980992b9ae.png)



### Completeness

| Functionality | Services | Uses Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |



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
| :white_check_mark:      | :black_square_button:       | License info |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ErrorEnding` |
| :white_check_mark:      | :black_square_button:       | `Service_ErrorStarting` |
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


* `MessageTrans`
* `SharedCLibrary`
* `SysLog`
* `TaskManager`
* `Wimp`


