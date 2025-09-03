# Module: RTC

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


