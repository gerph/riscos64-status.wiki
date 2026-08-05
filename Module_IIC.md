# Module: IIC

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| IIC | ROM modules | Stub | Stub | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_IIC](https://ro64status.riscos.online/Module_IIC-01-e610e778d9052009.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
| 100.00% | 100.00% | 100.00% |


## Summary

IIC is the low-level I²C bus controller module. Its Control SWI performs transfers to supported on-board peripherals including the RTC/CMOS and portable battery-management microcontrollers.



## Relationships

![Diagram from Module_IIC](https://ro64status.riscos.online/Module_IIC-02-c550a236004768ca.png)

![Diagram from Module_IIC](https://ro64status.riscos.online/Module_IIC-03-ba44670b423e3d18.png)


## Discovered features


* Has swis
* Is hardware specific
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Rejects invalid addresses |


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `IIC_Control` (&240) |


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


