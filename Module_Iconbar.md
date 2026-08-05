# Module: Iconbar

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Iconbar | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Iconbar](https://ro64status.riscos.online/Module_Iconbar-01-94f9834725a1bf53.png)



### Completeness

| Functionality | SWIs | Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

Iconbar is the Toolbox object class for an application's Wimp icon-bar icon and its menu/event interaction.



## Relationships

![Diagram from Module_Iconbar](https://ro64status.riscos.online/Module_Iconbar-02-455338e916a0dd8c.png)

![Diagram from Module_Iconbar](https://ro64status.riscos.online/Module_Iconbar-03-ba44670b423e3d18.png)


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
| :white_check_mark:      | :black_square_button:       | `Iconbar_ClassSWI` (&82900) |
| :white_check_mark:      | :black_square_button:       | `Iconbar_PostFilter` (&82901) |
| :white_check_mark:      | :black_square_button:       | `Iconbar_PreFilter` (&82902) |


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


