# Module: RedrawManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| RedrawManager | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_RedrawManager](https://ro64status.riscos.online/Module_RedrawManager-01-d93d65444b67cc8e.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

RedrawManager is a redraw callback coordinator layered on the Wimp filter mechanism. Clients register callbacks with Redraw_AddCallBack/Redraw_RemoveCallBack; it hooks the dynamically allocated Wimp filter vector while present and announces its installation/removal through service calls.



## Relationships

![Diagram from Module_RedrawManager](https://ro64status.riscos.online/Module_RedrawManager-02-1d652d5f29db13d8.png)

![Diagram from Module_RedrawManager](https://ro64status.riscos.online/Module_RedrawManager-03-ba44670b423e3d18.png)


## Discovered features


* Has kernel collusion
* Has services
* Has services fast
* Has swis
* Is c
* Uses dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Desktop filter redraw |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*RedrawList` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Redraw_AddCallBack` (&82C80) |
| :white_check_mark:      | :black_square_button:       | `Redraw_RemoveCallBack` (&82C81) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_FilterManagerDying` |
| :white_check_mark:      | :black_square_button:       | `Service_FilterManagerInstalled` |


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
| :white_check_mark:      | :black_square_button:       | `Service_RedrawManagerDying` |
| :white_check_mark:      | :black_square_button:       | `Service_RedrawManagerInstalled` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `Filter`
* `MessageTrans`
* `SharedCLibrary`
* `Wimp`


