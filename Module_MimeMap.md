# Module: MimeMap

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| MimeMap | ROM modules | Built | Built | Gerph |  | 32-bit built, 64-bit built, tests disabled in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_MimeMap](https://ro64status.riscos.online/Module_MimeMap-01-b9336e64451bf101.png)



### Completeness

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|  96.15% | 100.00% | 100.00% | 100.00% |  97.22% |


## Summary

* C Module Header for MimeMap module



## Relationships

![Diagram from Module_MimeMap](https://ro64status.riscos.online/Module_MimeMap-02-a3558705c394ef88.png)

![Diagram from Module_MimeMap](https://ro64status.riscos.online/Module_MimeMap-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Sets variables
* Uses dynamic area
* Uses heap dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Creates code variable |
| :white_check_mark:      | :white_check_mark:       | Reads MimeMap file |
| :white_check_mark:      | :white_check_mark:       | Reloads MimeMap file automatically if changed |
| :white_check_mark:      | :white_check_mark:       | Resets `Inet$MimeMappings` to default if empty when `InetDBase` changes |
| :white_check_mark:      | :white_check_mark:       | Translates from DOS types |
| :white_check_mark:      | :white_check_mark:       | Translates from RISC OS types |
| :white_check_mark:      | :white_check_mark:       | Translates from media types |
| :white_check_mark:      | :white_check_mark:       | Translates from Mac types |
| :white_check_mark:      | :white_check_mark:       | Translates to DOS types |
| :white_check_mark:      | :white_check_mark:       | Translates to RISC OS types |
| :white_check_mark:      | :white_check_mark:       | Translates to media types |
| :white_check_mark:      | :white_check_mark:       | Translates to Mac types |
| :white_check_mark:      | :white_check_mark:       | Supports wildcards in MimeMap |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*MimeMap` |
| :white_check_mark:      | :white_check_mark:       | `*ReadMimeMap` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `MimeMap_Translate` (&50B00) |
| :white_check_mark:      | :white_check_mark:       | `MimeMap_Configure` (&50B01) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Service_InternetVars` |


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


