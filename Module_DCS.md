# Module: DCS

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DCS | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_DCS](https://ro64status.riscos.online/Module_DCS-01-ea0affea80362408.png)



### Completeness

| Functionality | SWIs | Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

DCS (Device Control/Configuration-style dialogue) is a Toolbox object class with its own quit-class handling, used for standard dialogue interaction rather than an independent desktop subsystem.



## Relationships

![Diagram from Module_DCS](https://ro64status.riscos.online/Module_DCS-02-38d1e4aae6947bb9.png)

![Diagram from Module_DCS](https://ro64status.riscos.online/Module_DCS-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Resourcefs files |
| :white_check_mark:      | :black_square_button:       | Toolbox object |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `DCS_ClassSWI` (&82A80) |
| :white_check_mark:      | :black_square_button:       | `DCS_PostFilter` (&82A81) |
| :white_check_mark:      | :black_square_button:       | `DCS_PreFilter` (&82A82) |
| :white_check_mark:      | :black_square_button:       | `DCS_3` (&82A83) |
| :white_check_mark:      | :black_square_button:       | `DCS_4` (&82A84) |
| :white_check_mark:      | :black_square_button:       | `DCS_5` (&82A85) |
| :white_check_mark:      | :black_square_button:       | `DCS_6` (&82A86) |
| :white_check_mark:      | :black_square_button:       | `DCS_7` (&82A87) |
| :white_check_mark:      | :black_square_button:       | `DCS_8` (&82A88) |
| :white_check_mark:      | :black_square_button:       | `DCS_9` (&82A89) |
| :white_check_mark:      | :black_square_button:       | `DCS_10` (&82A8A) |
| :white_check_mark:      | :black_square_button:       | `DCS_11` (&82A8B) |
| :white_check_mark:      | :black_square_button:       | `DCS_12` (&82A8C) |
| :white_check_mark:      | :black_square_button:       | `DCS_13` (&82A8D) |
| :white_check_mark:      | :black_square_button:       | `DCS_14` (&82A8E) |
| :white_check_mark:      | :black_square_button:       | `DCS_15` (&82A8F) |
| :white_check_mark:      | :black_square_button:       | `DCS_QuitClassSWI` (&82A90) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxTaskBorn` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxTaskDied` |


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
* `ResourceFS`
* `SharedCLibrary`
* `Toolbox`
* `Wimp`
* `Window`


