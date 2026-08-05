# Module: FontMenu

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FontMenu | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FontMenu](https://ro64status.riscos.online/Module_FontMenu-01-e972f8a01d8c08e8.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

FontMenu is a Toolbox menu object that presents fonts and rebuilds when the Font Manager reports a font-set change.



## Relationships

![Diagram from Module_FontMenu](https://ro64status.riscos.online/Module_FontMenu-02-3d59e01272ae3766.png)

![Diagram from Module_FontMenu](https://ro64status.riscos.online/Module_FontMenu-03-ba44670b423e3d18.png)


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
| :white_check_mark:      | :black_square_button:       | `FontMenu_ClassSWI` (&82A40) |
| :white_check_mark:      | :black_square_button:       | `FontMenu_PostFilter` (&82A41) |
| :white_check_mark:      | :black_square_button:       | `FontMenu_PreFilter` (&82A42) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxSubMenu` |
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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxSubMenu` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `Font`
* `Menu`
* `MessageTrans`
* `ResourceFS`
* `SharedCLibrary`
* `Toolbox`
* `Wimp`


