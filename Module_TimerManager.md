# Module: TimerManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| TimerManager | ROM modules | Prototype | Prototype | Gerph | [GitHub](https://github.com/gerph/riscos-timermanager) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_TimerManager](https://ro64status.riscos.online/Module_TimerManager-01-1623ac3613bd894a.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|   0.00% | 100.00% |  83.33% |


## Discovered features


* Has swis
* Uses dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Hardware driver |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `TimerManager_ReturnNumber` (&58B80) |
| :white_check_mark:      | :white_check_mark:       | `TimerManager_Claim` (&58B81) |
| :white_check_mark:      | :white_check_mark:       | `TimerManager_Release` (&58B82) |
| :white_check_mark:      | :white_check_mark:       | `TimerManager_SetRate` (&58B83) |
| :white_check_mark:      | :white_check_mark:       | `TimerManager_Convert` (&58B84) |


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


