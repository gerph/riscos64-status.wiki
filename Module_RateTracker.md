# Module: RateTracker

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| RateTracker | System modules | - | Built | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

RateTracker is a policy module for SharedSound: once per second it enumerates active SharedSound handlers and sets the global sound-system rate to the highest requested rate, avoiding needless upsampling and protecting the best active source's quality.



## Relationships

![Diagram from Module_RateTracker](https://ro64status.riscos.online/Module_RateTracker-01-49b4fc8744ebded7.png)

![Diagram from Module_RateTracker](https://ro64status.riscos.online/Module_RateTracker-02-ba44670b423e3d18.png)


## Discovered features


* Has background processing
* Has services
* Has services fast
* Is c

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Sound driver |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*RateTrackerState` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_Sound` |
| :white_check_mark:      | :black_square_button:       | `Service_SoundControl` |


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
* `SharedSound`
* `Sound`


