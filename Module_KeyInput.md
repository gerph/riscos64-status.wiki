# Module: KeyInput

## Development status

![Diagram from Module_KeyInput](https://ro64status.riscos.online/Module_KeyInput-01-39024a86fec86a9b.png)



### Completeness

| SWIs | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |



## Discovered features


* Has swis
* Is c

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `KeyInput_Check` (&58540) |
| :white_check_mark:      | :black_square_button:       | `KeyInput_CheckMultiple` (&58541) |
| :white_check_mark:      | :black_square_button:       | `KeyInput_Scan` (&58542) |
| :white_check_mark:      | :black_square_button:       | `KeyInput_ScanMultiple` (&58543) |


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `KEYV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`


