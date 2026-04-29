# Module: ScrSaver

## Development status

![Diagram from Module_ScrSaver](https://ro64status.riscos.online/Module_ScrSaver-01-db54e9d3ba5fbdbb.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |



## Discovered features


* Has services
* Has services fast
* Is c
* Sets variables

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Default desktop application |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ScreenBlanking` |
| :white_check_mark:      | :black_square_button:       | `Service_ScreenRestored` |
| :white_check_mark:      | :black_square_button:       | `Service_ShutDownComplete` |
| :white_check_mark:      | :black_square_button:       | `Service_StartWimp` |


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


* `MessageTrans`
* `PDriver`
* `ScreenBlanker`
* `SharedCLibrary`
* `TaskManager`
* `Wimp`


