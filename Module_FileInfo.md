# Module: FileInfo

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FileInfo | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FileInfo](https://ro64status.riscos.online/Module_FileInfo-01-371c5043e662a672.png)



### Completeness

| Functionality | SWIs | Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

FileInfo is a Toolbox object class for displaying/editing file information in standard UI. Like other Toolbox classes it has object/task/filter/create/show/hide lifecycle layers rather than owning the Wimp directly.



## Relationships

![Diagram from Module_FileInfo](https://ro64status.riscos.online/Module_FileInfo-02-61e493c6a80e86bd.png)

![Diagram from Module_FileInfo](https://ro64status.riscos.online/Module_FileInfo-03-ba44670b423e3d18.png)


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
| :white_check_mark:      | :black_square_button:       | `FileInfo_ClassSWI` (&82AC0) |
| :white_check_mark:      | :black_square_button:       | `FileInfo_PostFilter` (&82AC1) |
| :white_check_mark:      | :black_square_button:       | `FileInfo_PreFilter` (&82AC2) |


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
* `Territory`
* `Toolbox`
* `Wimp`
* `Window`


