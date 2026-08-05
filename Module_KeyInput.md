# Module: KeyInput

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| KeyInput | ROM modules | - | Built | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_KeyInput](https://ro64status.riscos.online/Module_KeyInput-01-0f86c047247fc429.png)



### Completeness

| SWIs | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

KeyInput is a keyboard-input helper/driver module. Its SWIs test or scan one/multiple keys, and it intercepts KeyV (with old-vector chaining) to implement the input semantics.



## Relationships

_Relationship diagram not yet generated._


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


