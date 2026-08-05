# Module: ModuleCommands

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ModuleCommands | ROM modules | Functional | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ModuleCommands](https://ro64status.riscos.online/Module_ModuleCommands-01-7a973e4059b93073.png)



### Completeness

| Commands | TOTAL |
| --- | --- |
|  84.62% |  84.62% |


## Summary

ModuleCommands implements command-line operations on the module chain (listing, loading, killing and inspecting modules), using the Kernel's OS_Module interface.



## Relationships

![Diagram from Module_ModuleCommands](https://ro64status.riscos.online/Module_ModuleCommands-02-94084ec18d5dc8df.png)

![Diagram from Module_ModuleCommands](https://ro64status.riscos.online/Module_ModuleCommands-03-ba44670b423e3d18.png)


## Discovered features


* Has kernel collusion
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*Modules` |
| :black_square_button:      | :black_square_button:       | `*Help Modules` |
| :white_check_mark:      | :white_check_mark:       | `*RMClear` |
| :white_check_mark:      | :white_check_mark:       | `*RMEnsure` |
| :black_square_button:      | :black_square_button:       | `*RMFaster` |
| :white_check_mark:      | :white_check_mark:       | `*RMInsert` |
| :white_check_mark:      | :white_check_mark:       | `*RMKill` |
| :white_check_mark:      | :white_check_mark:       | `*RMLoad` |
| :white_check_mark:      | :white_check_mark:       | `*RMReInit` |
| :white_check_mark:      | :white_check_mark:       | `*RMRun` |
| :white_check_mark:      | :white_check_mark:       | `*RMTidy` |
| :white_check_mark:      | :white_check_mark:       | `*ROMModules` |
| :white_check_mark:      | :white_check_mark:       | `*Unplug` |


### SWIs


*None*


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


