# Module: RTC


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| RTC | ROM modules | Functional | Internals | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_RTC](https://ro64status.riscos.online/Module_RTC-01-3f900cf734d61944.png)



### Completeness

| Functionality | Vectors | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |  94.44% |   0.00% |   0.00% |  60.71% |


## Relationships

_Relationship diagram not yet generated._


## Discovered features


*None*

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Os swis |

### Commands


*None*


### SWIs


*None*


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `WordV` |
| :white_check_mark:      | :white_check_mark:       | `WordV_ReadRTC_AsString`  (0) |
| :white_check_mark:      | :white_check_mark:       | `WordV_ReadRTC_AsBCD`     (1) |
| :white_check_mark:      | :white_check_mark:       | `WordV_ReadRTC_FromBCD`   (2) |
| :white_check_mark:      | :white_check_mark:       | `WordV_ReadRTC_AsQuin`    (3) |
| :white_check_mark:      | :white_check_mark:       | `WordV_WriteRTC_Quin`             (5) |
| :white_check_mark:      | :white_check_mark:       | `WordV_WriteRTC_TimeString`       (8) |
| :white_check_mark:      | :white_check_mark:       | `WordV_WriteRTC_DateString`       (15) |
| :white_check_mark:      | :white_check_mark:       | `WordV_WriteRTC_DateTimeString`   (24) |


### Events


*None*


### UpCalls


*None*



---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_RTCSynchronised` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `RTCV` |
| :black_square_button:      | :black_square_button:       | `RTCV WriteTime` |
| :black_square_button:      | :black_square_button:       | `RTCV ReadTime` |


### Events


*None*


### UpCalls


*None*


### Modules


* `Territory`


