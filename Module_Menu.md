# Module: Menu

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Menu | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Menu](https://ro64status.riscos.online/Module_Menu-01-1de627af21dcfcf8.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

Menu is the Toolbox object class for hierarchical menus. It is a Toolbox/Window-filter participant and responds to Toolbox submenu service calls so object modules can contribute nested menus.



## Relationships

![Diagram from Module_Menu](https://ro64status.riscos.online/Module_Menu-02-d636aabc0e74601e.png)

![Diagram from Module_Menu](https://ro64status.riscos.online/Module_Menu-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses graphics output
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
| :white_check_mark:      | :black_square_button:       | `Menu_ClassSWI` (&828C0) |
| :white_check_mark:      | :black_square_button:       | `Menu_PostFilter` (&828C1) |
| :white_check_mark:      | :black_square_button:       | `Menu_PreFilter` (&828C2) |
| :white_check_mark:      | :black_square_button:       | `Menu_UpdateTree` (&828C3) |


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


* `MessageTrans`
* `ResourceFS`
* `SharedCLibrary`
* `Toolbox`
* `Wimp`


