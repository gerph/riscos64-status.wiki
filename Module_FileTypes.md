# Module: FileTypes

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FileTypes | ROM modules | Complete | Complete | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FileTypes](https://ro64status.riscos.online/Module_FileTypes-01-2c86fddfe42d6102.png)



### Completeness

| Functionality | TOTAL |
| --- | --- |
| 100.00% | 100.00% |


## Summary

FileTypes provides the system filetype database/resources used by filing systems and desktop applications to map numeric RISC OS filetypes to names, MIME-like metadata and display associations. It has no SWI API: its contribution is module/resource/service data.



## Relationships

_Relationship diagram not yet generated._


## Discovered features


* Sets variables

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Configures variables from file |
| :white_check_mark:      | :white_check_mark:       | Sets `File$Type_` types for `T` registrations |
| :white_check_mark:      | :white_check_mark:       | Sets `Alias$@RunType_` types for `R` registrations |
| :white_check_mark:      | :white_check_mark:       | Sets `Alias$@LoadType_` types for `L` registrations |
| :white_check_mark:      | :white_check_mark:       | Sets `Alias$@PrintType_` types for `P` registrations |

### Commands


*None*


### SWIs


*None*


### Services


*None*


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


*None*


