# Module: CFrontDemangler

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| CFrontDemangler | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

CFrontDemangler decodes legacy C++/CFront-mangled symbol names into human-readable forms, principally for diagnostic and debugger tooling.



## Relationships

![Diagram from Module_CFrontDemangler](https://ro64status.riscos.online/Module_CFrontDemangler-01-6343641a824cb4cd.png)

![Diagram from Module_CFrontDemangler](https://ro64status.riscos.online/Module_CFrontDemangler-02-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Is c

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*CFrontDemangle` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_APCSBacktrace` |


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


