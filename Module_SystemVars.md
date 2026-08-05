# Module: SystemVars

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SystemVars | ROM modules | Automated | Automated | Gerph | [GitHub](https://github.com/gerph/riscos-systemvars) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SystemVars](https://ro64status.riscos.online/Module_SystemVars-01-69e8de5fa7e713b7.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
| 100.00% |  40.00% |  80.00% |


## Summary

SystemVars handles the environment variables registration and reading.
In RISC OS Select it also handled:

* `OS_GSTrans`, `OS_GSRead`, `OS_GSInit`
* Setting of the default variables.

These functions might be split into a separate component.


## Relationships

_Relationship diagram not yet generated._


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
| :white_check_mark:      | :white_check_mark:       | String variables |
| :white_check_mark:      | :white_check_mark:       | Number variables |
| :white_check_mark:      | :white_check_mark:       | Evaluated variables |
| :white_check_mark:      | :white_check_mark:       | Macro variables |
| :white_check_mark:      | :white_check_mark:       | Creating variables |
| :white_check_mark:      | :white_check_mark:       | Reading variables |
| :white_check_mark:      | :white_check_mark:       | Updating variables |
| :white_check_mark:      | :white_check_mark:       | Deleting variables |
| :white_check_mark:      | :white_check_mark:       | Code variables |
| :white_check_mark:      | :white_check_mark:       | Code variables with workspace (introduced in Select) |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_GSInit` (not sure this should be here) |
| :black_square_button:      | :black_square_button:       | `OS_GSRead` (not sure this should be here) |
| :black_square_button:      | :black_square_button:       | `OS_GSTrans` (not sure this should be here) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadVarVal` |
| :white_check_mark:      | :white_check_mark:       | `OS_SetVarVal` |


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


