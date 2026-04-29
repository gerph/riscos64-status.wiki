# Module: FilerAct

## Development status

![Diagram from Module_Filer_Action](https://ro64status.riscos.online/Module_Filer_Action-01-b26d3fa52c3f9364.png)



### Completeness

| Commands | Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |



## Discovered features


* Has application environment
* Has file access
* Has services
* Has services fast
* Is c
* Sets variables
* Uses console input
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Filer_Action` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_Memory` |
| :white_check_mark:      | :black_square_button:       | `Service_Reset` |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `UpCall_NewApplication` |


### Modules


* `MessageTrans`
* `SharedCLibrary`
* `Territory`
* `Wimp`


