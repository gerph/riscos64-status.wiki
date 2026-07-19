# Module: ARM

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ARM | ROM modules | Stub | Stub | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ARM](https://ro64status.riscos.online/Module_ARM-01-e87197977b172609.png)



### Completeness

| Functionality | Commands | TOTAL |
| --- | --- | --- |
|   0.00% |  50.00% |  25.00% |


## Discovered features


* Has nvram state
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Changing cache state |
| :black_square_button:      | :black_square_button:       | Configurable cache state |

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*Cache` (on and off) |
| :black_square_button:      | :black_square_button:       | `*Configure Cache` |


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


* `MessageTrans`


