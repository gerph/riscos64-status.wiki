# Module: Podule

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Podule | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Podule](https://ro64status.riscos.online/Module_Podule-01-b998ab86a62425f9.png)



### Completeness

| Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

Podule is the expansion-card manager. It enumerates podule ROMs, validates ROM data, exposes podule information/control to software and provides the commands and support needed by expansion-card drivers.



## Relationships

![Diagram from Module_Podule](https://ro64status.riscos.online/Module_Podule-02-cc90478ec81b6aa3.png)

![Diagram from Module_Podule](https://ro64status.riscos.online/Module_Podule-03-ba44670b423e3d18.png)


## Discovered features


* Has dynamic code
* Has file access
* Has services
* Has services fast
* Has swis
* Is hardware specific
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
| :black_square_button:      | :black_square_button:       | `*PoduleLoad` |
| :black_square_button:      | :black_square_button:       | `*PoduleSave` |
| :black_square_button:      | :black_square_button:       | `*Podules` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Podule_ReadID` (&40280) |
| :black_square_button:      | :black_square_button:       | `Podule_ReadHeader` (&40281) |
| :black_square_button:      | :black_square_button:       | `Podule_EnumerateChunks` (&40282) |
| :black_square_button:      | :black_square_button:       | `Podule_ReadChunk` (&40283) |
| :black_square_button:      | :black_square_button:       | `Podule_ReadBytes` (&40284) |
| :black_square_button:      | :black_square_button:       | `Podule_WriteBytes` (&40285) |
| :black_square_button:      | :black_square_button:       | `Podule_CallLoader` (&40286) |
| :black_square_button:      | :black_square_button:       | `Podule_RawRead` (&40287) |
| :black_square_button:      | :black_square_button:       | `Podule_RawWrite` (&40288) |
| :black_square_button:      | :black_square_button:       | `Podule_HardwareAddress` (&40289) |
| :black_square_button:      | :black_square_button:       | `Podule_EnumerateChunksWithInfo` (&4028A) |
| :black_square_button:      | :black_square_button:       | `Podule_HardwareAddresses` (&4028B) |
| :black_square_button:      | :black_square_button:       | `Podule_ReturnNumber` (&4028C) |
| :black_square_button:      | :black_square_button:       | `Podule_ReadInfo` (&4028D) |
| :black_square_button:      | :black_square_button:       | `Podule_SetSpeed` (&4028E) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_PreReset` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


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
* `Podule`


