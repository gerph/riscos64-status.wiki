# Module: FilerAct

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Filer_Action | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Filer_Action](https://ro64status.riscos.online/Module_Filer_Action-01-fbe91f6a0a27fa41.png)



### Completeness

| Commands | Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

FilerAction implements the asynchronous file-operation engine behind desktop filer actions: copying, moving, deleting and reporting progress/errors. It is deliberately separable from the directory-viewing Filer so other clients can request standard Filer operations without duplicating transfer UI and error handling.



## Relationships

![Diagram from Module_Filer_Action](https://ro64status.riscos.online/Module_Filer_Action-02-fb82702bd669b2ac.png)

![Diagram from Module_Filer_Action](https://ro64status.riscos.online/Module_Filer_Action-03-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has file access
* Has services
* Has services fast
* Is c
* Sets variables
* Uses console input
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Filer_Action` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_Memory` |
| :white_check_mark:      | :black_square_button:       | `Service_Reset` |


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
| :white_check_mark:      | :black_square_button:       | `UpCall_NewApplication` |


### Modules


* `MessageTrans`
* `SharedCLibrary`
* `Territory`
* `Wimp`


