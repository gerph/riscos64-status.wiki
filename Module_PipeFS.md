# Module: PipeFS

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| PipeFS | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_PipeFS](https://ro64status.riscos.online/Module_PipeFS-01-0f005fe50d68b998.png)



### Completeness

| Functionality | Commands | Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

PipeFS is an in-memory pipe filing system used to expose producer/consumer streams through normal RISC OS file handles. It deliberately has no private SWI chunk; its public interface is the FileSwitch filing-system protocol.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/pipefs.html)


## Relationships

![Diagram from Module_PipeFS](https://ro64status.riscos.online/Module_PipeFS-02-fa3040caab36e7c2.png)

![Diagram from Module_PipeFS](https://ro64status.riscos.online/Module_PipeFS-03-ba44670b423e3d18.png)


## Discovered features


* Has background processing
* Has file access
* Has services
* Has services fast
* Uses console output
* Uses dynamic area
* Uses heap dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Filesystem |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*PipeCopy` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_ModifyingFile` |
| :black_square_button:      | :black_square_button:       | `UpCall_Sleep` |
| :black_square_button:      | :black_square_button:       | `UpCall_SleepNoMore` |


### Modules


* `MessageTrans`


