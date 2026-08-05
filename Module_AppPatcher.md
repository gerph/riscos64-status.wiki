# Module: AppPatcher


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| AppPatcher | ROM modules |  |  |  |  | not built in repo, not tested in repo |
| AppPatcher | Boot utilities | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_AppPatcher](https://ro64status.riscos.online/Module_AppPatcher-01-535a087bb4f27705.png)



### Completeness

| Functionality | Commands | Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Relationships

![Diagram from Module_AppPatcher](https://ro64status.riscos.online/Module_AppPatcher-02-75acb89e06c5f20e.png)

![Diagram from Module_AppPatcher](https://ro64status.riscos.online/Module_AppPatcher-03-ba44670b423e3d18.png)


## Discovered features


* Has dynamic code
* Has services
* Has services fast
* Is c
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Executable handling |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*PatchStats` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ModulePreInit` |
| :white_check_mark:      | :black_square_button:       | `Service_UKCompression` |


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
* `SharedCLibrary`
* `TaskWindow`
* `Wimp`


