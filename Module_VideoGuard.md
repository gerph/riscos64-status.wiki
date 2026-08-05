# Module: VideoGuard


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| VideoGuard | ROM modules | Built | Built | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_VideoGuard](https://ro64status.riscos.online/Module_VideoGuard-01-7e2d97bdf25d4f8b.png)



### Completeness

| Functionality | Services | Vectors | TOTAL |
| --- | --- | --- | --- |
| 100.00% | 100.00% | 100.00% | 100.00% |


## Relationships

![Diagram from Module_VideoGuard](https://ro64status.riscos.online/Module_VideoGuard-02-7b90d6d2890db462.png)

![Diagram from Module_VideoGuard](https://ro64status.riscos.online/Module_VideoGuard-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Is c

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Detects configured display present on startup |
| :white_check_mark:      | :white_check_mark:       | Selects another display if configured display is not available |
| :white_check_mark:      | :white_check_mark:       | Input forces a display reselection if not present |

*None found*

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Service_DisplayChanged` |
| :white_check_mark:      | :white_check_mark:       | `Service_DisplayStatus` |
| :white_check_mark:      | :white_check_mark:       | `Service_ErrorStarting` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `ByteV` |
| :white_check_mark:      | :white_check_mark:       | `RdchV` |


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
* `Wimp`


