# Module: ScrSaver

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ScrSaver | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ScrSaver](https://ro64status.riscos.online/Module_ScrSaver-01-c27c50d39ccb51f8.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |


## Summary

ScrSaver is the screen-blanker manager. It responds to blanking/restoration and desktop start/shutdown lifecycle services, allowing screen-saver modules/settings to be coordinated with actual screen state.



## Relationships

![Diagram from Module_ScrSaver](https://ro64status.riscos.online/Module_ScrSaver-02-f8a2adec27e10ca2.png)

![Diagram from Module_ScrSaver](https://ro64status.riscos.online/Module_ScrSaver-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Is c
* Sets variables

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Default desktop application |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ScreenBlanking` |
| :white_check_mark:      | :black_square_button:       | `Service_ScreenRestored` |
| :white_check_mark:      | :black_square_button:       | `Service_ShutDownComplete` |
| :white_check_mark:      | :black_square_button:       | `Service_StartWimp` |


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
* `PDriver`
* `ScreenBlanker`
* `SharedCLibrary`
* `TaskManager`
* `Wimp`


