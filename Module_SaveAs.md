# Module: SaveAs

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SaveAs | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SaveAs](https://ro64status.riscos.online/Module_SaveAs-01-d33388bb13904937.png)



### Completeness

| Functionality | SWIs | Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

SaveAs is the Toolbox save/export dialogue object. It handles the standard RISC OS drag-to-save protocol and reports the application's save selection through Toolbox events.



## Relationships

![Diagram from Module_SaveAs](https://ro64status.riscos.online/Module_SaveAs-02-5d323dff97a049bc.png)

![Diagram from Module_SaveAs](https://ro64status.riscos.online/Module_SaveAs-03-ba44670b423e3d18.png)


## Discovered features


* Accesses task memory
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
| :white_check_mark:      | :black_square_button:       | `SaveAs_ClassSWI` (&82BC0) |
| :white_check_mark:      | :black_square_button:       | `SaveAs_PostFilter` (&82BC1) |
| :white_check_mark:      | :black_square_button:       | `SaveAs_PreFilter` (&82BC2) |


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


* `Hourglass`
* `MessageTrans`
* `ResourceFS`
* `SharedCLibrary`
* `Toolbox`
* `Wimp`
* `Window`


