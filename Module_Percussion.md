# Module: Percussion

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Percussion | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Percussion](https://ro64status.riscos.online/Module_Percussion-01-d2019771b7394dbe.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Summary

Percussion is a SoundChannels voice-generator module, supplying percussion synthesis routines that SoundChannels can install and invoke for attached channels. It tracks SoundChannels coming and going, and refreshes localised voice names when ResourceFS starts.



## Relationships

![Diagram from Module_Percussion](https://ro64status.riscos.online/Module_Percussion-02-6495bc5644286a03.png)

![Diagram from Module_Percussion](https://ro64status.riscos.online/Module_Percussion-03-ba44670b423e3d18.png)


## Discovered features


* Has dynamic code
* Has services
* Has services fast
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Sound voice |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarted` |
| :black_square_button:      | :black_square_button:       | `Service_Sound` |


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
* `Sound`


