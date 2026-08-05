# Module: RAMFSFiler

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| RAMFSFiler | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

RAMFSFiler is the desktop Filer companion for RAMFS. It supplies RAMFS volume icons, menu actions and Filer message handling; RAMFS owns the in-memory filesystem implementation.



## Relationships

![Diagram from Module_RAMFSFiler](https://ro64status.riscos.online/Module_RAMFSFiler-01-ef1dcd0476b6300c.png)

![Diagram from Module_RAMFSFiler](https://ro64status.riscos.online/Module_RAMFSFiler-02-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Is desktop application
* Sets variables
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Desktop filer icon |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Desktop_RAMFSFiler` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FilerDying` |
| :black_square_button:      | :black_square_button:       | `Service_MessageFileClosed` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartFiler` |
| :black_square_button:      | :black_square_button:       | `Service_StartedFiler` |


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
| :black_square_button:      | :black_square_button:       | `Service_StartUpFS` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `Wimp`


