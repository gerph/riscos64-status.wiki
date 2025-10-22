# Module: UtilityModule

## Summary

The UtilityModule only provides a single function - that of the 'supervisor'
environment, triggered on entry of the module.

## Discovered features


* Has application environment
* Has services
* Has services fast
* Uses console input
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Command line prompt shown with `CLI$Prompt` |
| :black_square_button:      | :black_square_button:       | Errors are reported |
| :black_square_button:      | :black_square_button:       | Exits are trapped |
| :black_square_button:      | :black_square_button:       | Errors are trapped |
| :black_square_button:      | :black_square_button:       | Aborts are trapped |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*GOS` |


### SWIs


*None*

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Memory` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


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

