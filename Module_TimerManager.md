# Module: TimerManager

## Development status

![Diagram from Module_TimerManager](https://ro64status.riscos.online/Module_TimerManager-01-e5785bbecabc4cb8.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|   0.00% | 100.00% |  71.43% |



## Discovered features


* Has swis
* Uses dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Hardware driver |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| [x]      | :white_check_mark:       | `TimerManager_ReturnNumber` (&58B80) |
| [x]      | :white_check_mark:       | `TimerManager_Claim` (&58B81) |
| [x]      | :white_check_mark:       | `TimerManager_Release` (&58B82) |
| [x]      | :white_check_mark:       | `TimerManager_SetRate` (&58B83) |
| [x]      | :white_check_mark:       | `TimerManager_Convert` (&58B84) |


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


*None*


