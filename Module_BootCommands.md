# Module: BootCommands

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| BootCommands | ROM modules | - | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_BootCommands](https://ro64status.riscos.online/Module_BootCommands-01-90344d6af8bdc9ee.png)



### Completeness

| Functionality | Commands | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |


## Summary

Boot_Commands Module_MajorVersion_CMHG Module_MinorVersion_CMHG



## Relationships

_Relationship diagram not yet generated._


## Discovered features


* Has application environment
* Has argument parsing
* Has directory access
* Has file access
* Is c
* Sets variables
* Uses econet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Resourcefs files |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*AddApp` |
| :white_check_mark:      | :black_square_button:       | `*AppSize` |
| :white_check_mark:      | :black_square_button:       | `*Do` |
| :white_check_mark:      | :black_square_button:       | `*FreePool` |
| :white_check_mark:      | :black_square_button:       | `*IfThere` |
| :white_check_mark:      | :black_square_button:       | `*LoadCMOS` |
| :white_check_mark:      | :black_square_button:       | `*Repeat` |
| :white_check_mark:      | :black_square_button:       | `*SafeLogon` |
| :white_check_mark:      | :black_square_button:       | `*X` |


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


* `Econet`
* `MessageTrans`
* `NetFS`
* `ResourceFS`
* `SharedCLibrary`
* `Territory`
* `Wimp`


