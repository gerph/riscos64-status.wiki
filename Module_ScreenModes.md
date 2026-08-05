# Module: ScreenModes

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ScreenModes | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ScreenModes](https://ro64status.riscos.online/Module_ScreenModes-01-542cd08fa6d582a9.png)



### Completeness

| Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

ScreenModes supplies the screen-mode catalogue/query interface and participates in mode enumeration/extension. It issues Service_ModeFileChanged when the configured mode definitions change.



## Relationships

![Diagram from Module_ScreenModes](https://ro64status.riscos.online/Module_ScreenModes-02-cb72e97ecbb5ca37.png)

![Diagram from Module_ScreenModes](https://ro64status.riscos.online/Module_ScreenModes-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Is hardware specific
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
| :white_check_mark:      | :black_square_button:       | `*LoadModeFile` |
| :white_check_mark:      | :black_square_button:       | `*VIDCBandwidthLimit` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ScreenModes_ReadInfo` (&487C0) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DisplayChanged` |
| :white_check_mark:      | :black_square_button:       | `Service_EnumerateScreenModes` |
| :white_check_mark:      | :black_square_button:       | `Service_ModeExtension` |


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
| :white_check_mark:      | :black_square_button:       | `?` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`


