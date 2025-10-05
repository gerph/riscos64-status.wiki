# Module: SystemVars

## Overview

SystemVars handles the environment variables registration and reading.
In RISC OS Select it also handled:

* `OS_GSTrans`, `OS_GSRead`, `OS_GSInit`
* Setting of the default variables.

These functions should be split into a separate component.

## Discovered features


* Has dynamic code
* Has kernel collusion
* Sets variables
* Uses dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | String variables |
| :white_check_mark:      | :black_square_button:       | Number variables |
| :white_check_mark:      | :black_square_button:       | Evaulated variables |
| :white_check_mark:      | :black_square_button:       | Macro variables |
| :white_check_mark:      | :black_square_button:       | Creating variables |
| :white_check_mark:      | :black_square_button:       | Reading variables |
| :white_check_mark:      | :black_square_button:       | Updating variables |
| :white_check_mark:      | :black_square_button:       | Deleting variables |
| :black_square_button:      | :black_square_button:       | Code variables |
| :black_square_button:      | :black_square_button:       | Code variables with workspace (introduced in Select) |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_GSInit` (not sure this should be here) |
| :black_square_button:      | :black_square_button:       | `OS_GSRead` (not sure this should be here) |
| :black_square_button:      | :black_square_button:       | `OS_GSTrans` (not sure this should be here) |
| :black_square_button:      | :black_square_button:       | `OS_ReadVarVal` |
| :black_square_button:      | :black_square_button:       | `OS_SetVarVal` |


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


* `MessageTrans`


