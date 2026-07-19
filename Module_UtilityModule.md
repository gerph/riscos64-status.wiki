# Module: UtilityModule

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| UtilityModule | ROM modules | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-gos) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_UtilityModule](https://ro64status.riscos.online/Module_UtilityModule-01-e36fbc38297493e9.png)



### Completeness

| Functionality | Commands | Services | TOTAL |
| --- | --- | --- | --- |
|  83.33% | 100.00% |   0.00% |  66.67% |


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
| :white_check_mark:      | :white_check_mark:       | Command line prompt shown with `CLI$Prompt` |
| :black_square_button:      | :black_square_button:       | Starts when module is entered |
| :white_check_mark:      | :white_check_mark:       | Errors are reported |
| :white_check_mark:      | :white_check_mark:       | Exits are trapped |
| :white_check_mark:      | :white_check_mark:       | Errors are trapped |
| :white_check_mark:      | :white_check_mark:       | Aborts are trapped |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*GOS` |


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

