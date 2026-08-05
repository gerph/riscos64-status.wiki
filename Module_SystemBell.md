# Module: SystemBell

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SystemBell | ROM modules | Functional | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SystemBell](https://ro64status.riscos.online/Module_SystemBell-01-70dbd2d8767fa942.png)



### Completeness

| Services | TOTAL |
| --- | --- |
| 100.00% | 100.00% |


## Summary

SystemBell provides the default system bell and allows an external bell provider to take over.



## Relationships

![Diagram from Module_SystemBell](https://ro64status.riscos.online/Module_SystemBell-02-f14cbbd0bef4f27b.png)

![Diagram from Module_SystemBell](https://ro64status.riscos.online/Module_SystemBell-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has sound output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Service_ExternalBell` |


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


* `Sound`


