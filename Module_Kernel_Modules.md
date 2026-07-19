# Module: Kernel (Modules)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Kernel:Modules | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Kernel_Modules](https://ro64status.riscos.online/Module_Kernel_Modules-01-cafca9ea48b85e20.png)



### Completeness

| Functionality | SWIs | Uses Services | TOTAL |
| --- | --- | --- | --- |
|   7.50% |   0.00% |   0.00% |   4.48% |


## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component will provide the handling of modules.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Module header parsing |
| :black_square_button:      | :black_square_button:       | Module architecture flag |
| :white_check_mark:      | :white_check_mark:       | Reject invalid header |
| :black_square_button:      | :black_square_button:       | Reject invalid architecture |
| :black_square_button:      | :black_square_button:       | Initialisation entry |
| :black_square_button:      | :black_square_button:       | Initialisation with hardware address |
| :black_square_button:      | :black_square_button:       | Start entry |
| :black_square_button:      | :black_square_button:       | Finalisation entry |
| :black_square_button:      | :black_square_button:       | Boot initialisation |
| :black_square_button:      | :black_square_button:       | Early init modules |
| :black_square_button:      | :black_square_button:       | Private word free on finalisation |
| :black_square_button:      | :black_square_button:       | Service entry |
| :black_square_button:      | :black_square_button:       | Service fast entry point |
| :black_square_button:      | :black_square_button:       | Service fast entry point (indexed) |
| :black_square_button:      | :black_square_button:       | Command table recognised (not parsed; see CLIV) |
| :black_square_button:      | :black_square_button:       | SWI entry/table (not called; see Kernel:SWIs) |
| :black_square_button:      | :black_square_button:       | Messages file recognised (not used; see CLIV) |
| :black_square_button:      | :black_square_button:       | Module postfix name |
| :black_square_button:      | :black_square_button:       | Multiple instantiation |
| :black_square_button:      | :black_square_button:       | Preferred instance |
| :black_square_button:      | :black_square_button:       | Private zero-init workspace in extension block |
| :black_square_button:      | :black_square_button:       | Module information |
| :black_square_button:      | :black_square_button:       | Module enumeration |
| :black_square_button:      | :black_square_button:       | Module load |
| :black_square_button:      | :black_square_button:       | Module load replaces existing module |
| :black_square_button:      | :black_square_button:       | Service_ModuleStatus initialised |
| :black_square_button:      | :black_square_button:       | Service_ModuleStatus finalised |
| :black_square_button:      | :black_square_button:       | Service_ModuleStatus preferred instance |
| :white_check_mark:      | :white_check_mark:       | Module allocations DA |
| :arrow_forward:      | :arrow_forward:       | Module area DA |
| :black_square_button:      | :black_square_button:       | Module allocation for module |
| :black_square_button:      | :black_square_button:       | Module allocation for module zeroinit |
| :black_square_button:      | :black_square_button:       | Podule chunk enumeration |
| :black_square_button:      | :black_square_button:       | ROM modules list |
| :black_square_button:      | :black_square_button:       | Initialisation of only latest ROM resident versions |
| :black_square_button:      | :black_square_button:       | Compressed modules |
| :arrow_forward:      | :arrow_forward:       | Heap: describe |
| :arrow_forward:      | :arrow_forward:       | Heap: claim |
| :arrow_forward:      | :arrow_forward:       | Heap: free |
| :arrow_forward:      | :arrow_forward:       | Heap: extend |


Note: There are many other features that should be handled.


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Module` (&1e) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 0  (Run) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 1  (Load) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 2  (Enter) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 3  (ReInit) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 4  (Delete) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 5  (RMADesc) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 6  (Claim) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 7  (Free) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 8  (Tidy) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 9  (Clear) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 10 (AddArea) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 11 (CopyArea) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 12 (GetNames) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 13 (ExtendBlock) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 14 (NewIncarnation) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 15 (RenameIncarnation) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 16 (MakePreferred) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 17 (AddPoduleModule) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 18 (LookupName) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 19 (EnumerateROM_Modules) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 20 (EnumerateROM_ModulesWithInfo) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 21 (ROMLoad) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 22 (GetNamesWithPrivateWord) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 23 (UnplugInsertModule) |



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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModuleStatus` |
| :black_square_button:      | :black_square_button:       | `Service_UKCompression` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


*None*


