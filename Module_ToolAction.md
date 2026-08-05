# Module: ToolAction

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ToolAction | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ToolAction](https://ro64status.riscos.online/Module_ToolAction-01-88dfe6b84a0983bf.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |


## Summary

ToolAction Module_MajorVersion_CMHG Module_MinorVersion_CMHG



## Relationships

![Diagram from Module_ToolAction](https://ro64status.riscos.online/Module_ToolAction-02-2b8c86b34dce00d6.png)

![Diagram from Module_ToolAction](https://ro64status.riscos.online/Module_ToolAction-03-ba44670b423e3d18.png)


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
| :white_check_mark:      | :black_square_button:       | Window gadget |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ModeChange` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |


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


