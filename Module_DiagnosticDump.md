# Module: DiagnosticDump

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DiagnosticDump | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

DiagnosticDump records C-program abnormal-exit/backtrace diagnostics. It captures register/stack/memory details, writes dump records, and by default opens a Filer window for the result; configurable options control enablement, detail and automatic viewing.



## Relationships

![Diagram from Module_DiagnosticDump](https://ro64status.riscos.online/Module_DiagnosticDump-01-59fdc4b6dc9fd95b.png)

![Diagram from Module_DiagnosticDump](https://ro64status.riscos.online/Module_DiagnosticDump-02-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has services
* Has services fast
* Has swis
* Is c
* Is hardware specific
* Uses dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*DiagnosticDump` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `DiagnosticDump_Write` (&58B00) |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_APCSBacktrace` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`
* `TaskManager`
* `Wimp`


