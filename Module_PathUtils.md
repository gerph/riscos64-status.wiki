# Module: PathUtils

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| PathUtils | ROM modules | - | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_PathUtils](https://ro64status.riscos.online/Module_PathUtils-01-45514eeb5e02675a.png)



### Completeness

| Commands | SWIs | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |


## Summary

PathUtils is a small path-manipulation utility module. It enumerates a search path, joins path components and removes a component without requiring each caller to reimplement RISC OS path syntax.



## Relationships

![Diagram from Module_PathUtils](https://ro64status.riscos.online/Module_PathUtils-02-7079274f859095fd.png)

![Diagram from Module_PathUtils](https://ro64status.riscos.online/Module_PathUtils-03-ba44670b423e3d18.png)


## Discovered features


* Has swis
* Is c
* Sets variables

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*AppPath` |
| :white_check_mark:      | :black_square_button:       | `*PrepPath` |
| :white_check_mark:      | :black_square_button:       | `*RemPath` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `PathUtils_EnumeratePath` (&53B80) |
| :white_check_mark:      | :black_square_button:       | `PathUtils_JoinPath` (&53B81) |
| :white_check_mark:      | :black_square_button:       | `PathUtils_RemovePath` (&53B82) |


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
* `SharedCLibrary`


