# Module: FPEmulator

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FPEmulator | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

FPEmulator is the floating-point accelerator/emulator support module. It handles unsupported floating-point instructions and supplies the legacy floating-point environment on hardware without an appropriate coprocessor.



## Relationships

![Diagram from Module_FPEmulator](https://ro64status.riscos.online/Module_FPEmulator-01-02ab493a52811a56.png)

![Diagram from Module_FPEmulator](https://ro64status.riscos.online/Module_FPEmulator-02-ba44670b423e3d18.png)


## Discovered features


* Has swis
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
| :black_square_button:      | :black_square_button:       | `FPEmulator_Version` (&40480) |
| :black_square_button:      | :black_square_button:       | `FPEmulator_DeactivateContext` (&40481) |
| :black_square_button:      | :black_square_button:       | `FPEmulator_ActivateContext` (&40482) |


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


