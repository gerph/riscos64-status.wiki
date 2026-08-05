# Module: SharedCLibrary

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SharedCLibrary | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

SCL is the Shared C Library module and its associated run-time. It provides a shared implementation of the Norcroft C library for applications/modules, manages its run-time/module initialisation, and carries ResourceFS messages for C-library diagnostics.



## Relationships

![Diagram from Module_SharedCLibrary](https://ro64status.riscos.online/Module_SharedCLibrary-01-4e313258888f52c5.png)

![Diagram from Module_SharedCLibrary](https://ro64status.riscos.online/Module_SharedCLibrary-02-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has dynamic code
* Has file access
* Has swis
* Sets variables
* Uses console input
* Uses console output
* Uses messagetrans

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
| :black_square_button:      | :black_square_button:       | `SharedCLibrary_LibInitAPCS_A` (&80680) |
| :black_square_button:      | :black_square_button:       | `SharedCLibrary_LibInitAPCS_R` (&80681) |
| :black_square_button:      | :black_square_button:       | `SharedCLibrary_LibInitModule` (&80682) |
| :black_square_button:      | :black_square_button:       | `SharedCLibrary_LibInitAPCS_32` (&80683) |
| :black_square_button:      | :black_square_button:       | `SharedCLibrary_LibInitModuleAPCS_32` (&80684) |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_Sleep` |


### Modules


* `ARM`
* `DDEUtils`
* `FPEmulator`
* `MessageTrans`
* `Wimp`


