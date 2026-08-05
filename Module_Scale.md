# Module: Scale

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Scale | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Scale](https://ro64status.riscos.online/Module_Scale-01-ac3fcba37e825438.png)



### Completeness

| Functionality | SWIs | Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

Scale is a Toolbox scale/zoom selection object class. It packages a standard scale dialogue and uses the normal Toolbox object, task and filter lifecycle.



## Relationships

![Diagram from Module_Scale](https://ro64status.riscos.online/Module_Scale-02-19a1e6487af25fbb.png)

![Diagram from Module_Scale](https://ro64status.riscos.online/Module_Scale-03-ba44670b423e3d18.png)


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
| :white_check_mark:      | :black_square_button:       | `Scale_ClassSWI` (&82C00) |
| :white_check_mark:      | :black_square_button:       | `Scale_PostFilter` (&82C01) |
| :white_check_mark:      | :black_square_button:       | `Scale_PreFilter` (&82C02) |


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
* `Toolbox`
* `Wimp`
* `Window`


