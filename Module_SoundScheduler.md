# Module: SoundScheduler

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SoundScheduler | ROM modules | Internals | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SoundScheduler](https://ro64status.riscos.online/Module_SoundScheduler-01-016605ffb342c747.png)



### Completeness

| Commands | SWIs | Services | Uses Services | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

SoundScheduler is the Level 2 timed event queue and dispatcher for the legacy sound system. SoundDMA invokes its installed dispatch entry once per sound buffer. Its SWIs initialise, schedule, remove and query time-wheel events; queued work can be a Sound_ControlPacked request, an arbitrary routine, or an SWI. It also generates the RISC OS Event_Sound Level 2 tempo event when the beat counter wraps.



## Relationships

![Diagram from Module_SoundScheduler](https://ro64status.riscos.online/Module_SoundScheduler-02-e02f761aa5e04e6d.png)

![Diagram from Module_SoundScheduler](https://ro64status.riscos.online/Module_SoundScheduler-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has sound output
* Has swis
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*QSound` |
| :white_check_mark:      | :black_square_button:       | `*Tempo` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Sound_QInit` (&401C0) |
| :white_check_mark:      | :black_square_button:       | `Sound_QSchedule` (&401C1) |
| :white_check_mark:      | :black_square_button:       | `Sound_QRemove` (&401C2) |
| :white_check_mark:      | :black_square_button:       | `Sound_QFree` (&401C3) |
| :white_check_mark:      | :black_square_button:       | `Sound_QSDispatch` (&401C4) |
| :white_check_mark:      | :black_square_button:       | `Sound_QTempo` (&401C5) |
| :white_check_mark:      | :black_square_button:       | `Sound_QBeat` (&401C6) |
| :white_check_mark:      | :black_square_button:       | `Sound_QInterface` (&401C7) |
| :white_check_mark:      | :black_square_button:       | `Sound_QSchedule32` (&401C8) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_Reset` |
| :white_check_mark:      | :black_square_button:       | `Service_Sound` |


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
| :white_check_mark:      | :black_square_button:       | `Service_Sound` |


### Vectors


*None*


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Event_Sound` |


### UpCalls


*None*


### Modules


* `MessageTrans`
* `Sound`


