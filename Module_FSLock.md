# Module: FSLock

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FSLock | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FSLock](https://ro64status.riscos.online/Module_FSLock-01-d807f049ea53cb1e.png)



### Completeness

| Commands | SWIs | Vectors | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

FSLock provides a lock/status control service for filing systems, including a deferred callback used to discover hard-drive names. It is a policy/control adjunct, not a filesystem implementation.



## Relationships

![Diagram from Module_FSLock](https://ro64status.riscos.online/Module_FSLock-02-41cd2907e9c9ec13.png)

![Diagram from Module_FSLock](https://ro64status.riscos.online/Module_FSLock-03-ba44670b423e3d18.png)


## Discovered features


* Has argument parsing
* Has nvram state
* Has swis
* Uses console input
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
| :black_square_button:      | :black_square_button:       | `*FSLock_ChangePassword` |
| :black_square_button:      | :black_square_button:       | `*FSLock_Lock` |
| :black_square_button:      | :black_square_button:       | `*FSLock_Status` |
| :black_square_button:      | :black_square_button:       | `*FSLock_Unlock` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `FSLock_Version` (&44780) |


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ByteV` |
| :black_square_button:      | :black_square_button:       | `FSCV` |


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


* `FSLock`
* `MessageTrans`


