# Module: StringLib

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| StringLib | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_StringLib](https://ro64status.riscos.online/Module_StringLib-01-591179faa1733ba0.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Summary

StringLib is a SoundChannels voice-generator module providing string instrument synthesis routines. It re-registers its voices when SoundChannels returns and refreshes localised names after ResourceFS starts.



## Relationships

![Diagram from Module_StringLib](https://ro64status.riscos.online/Module_StringLib-02-048de14fffe8e47c.png)

![Diagram from Module_StringLib](https://ro64status.riscos.online/Module_StringLib-03-ba44670b423e3d18.png)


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


