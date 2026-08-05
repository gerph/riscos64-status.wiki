# Module: SharedSound

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SharedSound | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SharedSound](https://ro64status.riscos.online/Module_SharedSound-01-8d0bc908b93c98d1.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

SharedSound is a higher-level multiplexing sound framework: clients install named sample-producing handlers, while SharedSound selects and drives them through either SoundDMA's 16-bit linear-handler interface or the legacy SoundChannels path. It tracks sound-system restarts, can resample handlers to the chosen hardware rate, and also registers as a SoundDriver recording driver.



## Relationships

![Diagram from Module_SharedSound](https://ro64status.riscos.online/Module_SharedSound-02-7b6d5e06d05511d3.png)

![Diagram from Module_SharedSound](https://ro64status.riscos.online/Module_SharedSound-03-ba44670b423e3d18.png)


## Discovered features


* Has background processing
* Has services
* Has services fast
* Has swis

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | License info |
| :black_square_button:      | :black_square_button:       | Sound driver |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `SharedSound_InstallHandler` (&4B440) |
| :black_square_button:      | :black_square_button:       | `SharedSound_RemoveHandler` (&4B441) |
| :black_square_button:      | :black_square_button:       | `SharedSound_HandlerInfo` (&4B442) |
| :black_square_button:      | :black_square_button:       | `SharedSound_HandlerVolume` (&4B443) |
| :black_square_button:      | :black_square_button:       | `SharedSound_HandlerSampleType` (&4B444) |
| :black_square_button:      | :black_square_button:       | `SharedSound_HandlerPause` (&4B445) |
| :black_square_button:      | :black_square_button:       | `SharedSound_SampleRate` (&4B446) |
| :black_square_button:      | :black_square_button:       | `SharedSound_InstallDriver` (&4B447) |
| :black_square_button:      | :black_square_button:       | `SharedSound_RemoveDriver` (&4B448) |
| :black_square_button:      | :black_square_button:       | `SharedSound_DriverInfo` (&4B449) |
| :black_square_button:      | :black_square_button:       | `SharedSound_DriverVolume` (&4B44A) |
| :black_square_button:      | :black_square_button:       | `SharedSound_DriverMixer` (&4B44B) |
| :black_square_button:      | :black_square_button:       | `SharedSound_CheckDriver` (&4B44C) |
| :black_square_button:      | :black_square_button:       | `SharedSound_ControlWord` (&4B44D) |
| :black_square_button:      | :black_square_button:       | `SharedSound_HandlerType` (&4B44E) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Sound` |
| :black_square_button:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Sound` |
| :black_square_button:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `Sound`


