# Module: ReadLine

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ReadLine | ROM modules | Functional | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-readline) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ReadLine](https://ro64status.riscos.online/Module_ReadLine-01-cff0ed21aebc2822.png)



### Completeness

| Functionality | SWIs | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

ReadLine implements the interactive line editor used by command prompts and other OS text-input clients.



## Relationships

_Relationship diagram not yet generated._


## Discovered features

* Uses console input
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Console line input |
| :white_check_mark:      | :black_square_button:       | OS swis |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `OS_ReadLine` |
| :white_check_mark:      | :black_square_button:       | `OS_ReadLine32` |


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ReadLineV` |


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
| :white_check_mark:      | :black_square_button:       | `ReadLineV` |


### Events


*None*


### UpCalls


*None*


### Modules


*None*


