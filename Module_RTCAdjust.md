# Module: RTCAdjust

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| RTCAdjust | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_RTCAdjust](https://ro64status.riscos.online/Module_RTCAdjust-01-8aa8bab4eb3c757d.png)



### Completeness

| Services | Vectors | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Summary

RTCAdjust is a small Real Time Clock adjustment module, providing the platform mechanism to correct/maintain the hardware clock's time relative to system time.



## Relationships

![Diagram from Module_RTCAdjust](https://ro64status.riscos.online/Module_RTCAdjust-02-e6bc2e1b0a4ebccf.png)

![Diagram from Module_RTCAdjust](https://ro64status.riscos.online/Module_RTCAdjust-03-ba44670b423e3d18.png)


## Discovered features


* Has background processing
* Has nvram state
* Has services
* Has services fast
* Is hardware specific
* Uses messagetrans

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
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `WordV` |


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


* `IIC`
* `MessageTrans`


