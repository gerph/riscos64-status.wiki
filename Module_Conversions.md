# Module: Conversions

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Conversions | ROM modules | Complete | Complete | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Conversions](https://ro64status.riscos.online/Module_Conversions-01-8708f26b052900b1.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
| 100.00% | 100.00% | 100.00% |


## Summary

Conversions implements standard number/string and character conversion helpers used by core OS SWIs and commands, separated from the kernel for modular builds.



## Relationships

![Diagram from Module_Conversions](https://ro64status.riscos.online/Module_Conversions-02-3d4824017f63828f.png)

![Diagram from Module_Conversions](https://ro64status.riscos.online/Module_Conversions-03-ba44670b423e3d18.png)


## Discovered features


* Has kernel collusion

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Os swis |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertHex1` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertHex2` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertHex4` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertHex6` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertHex8` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertCardinal1` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertCardinal2` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertCardinal3` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertCardinal4` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertInteger1` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertInteger2` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertInteger3` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertInteger4` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertBinary1` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertBinary2` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertBinary3` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertBinary4` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertSpacedCardinal1` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertSpacedCardinal2` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertSpacedCardinal3` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertSpacedCardinal4` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertSpacedInteger1` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertSpacedInteger2` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertSpacedInteger3` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertSpacedInteger4` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertFixedNetStation` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertNetStation` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertFixedFileSize` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertFileSize` |
| :white_check_mark:      | :white_check_mark:       | `OS_BinaryToDecimal` |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadUnsigned` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertDateAndTime` |
| :white_check_mark:      | :white_check_mark:       | `OS_ConvertStandardDateAndTime` |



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
* `Territory`


