# Module: DMAManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DMAManager | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_DMAManager](https://ro64status.riscos.online/Module_DMAManager-01-cd5798d2e537ada1.png)



### Completeness

| Functionality | SWIs | Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

DMAManager arbitrates IOMD DMA channels for podules, floppy, parallel, sound and network transfers. Clients register logical channels and queue/suspend/terminate transfers; it claims device interrupt vectors and pauses unsafe memory transfers across the PagesUnsafe/PagesSafe protocol.



## Relationships

![Diagram from Module_DMAManager](https://ro64status.riscos.online/Module_DMAManager-02-8c7e3f86cfbb6b03.png)

![Diagram from Module_DMAManager](https://ro64status.riscos.online/Module_DMAManager-03-ba44670b423e3d18.png)


## Discovered features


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
| :black_square_button:      | :black_square_button:       | Hardware driver |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `DMA_RegisterChannel` (&46140) |
| :black_square_button:      | :black_square_button:       | `DMA_DeregisterChannel` (&46141) |
| :black_square_button:      | :black_square_button:       | `DMA_QueueTransfer` (&46142) |
| :black_square_button:      | :black_square_button:       | `DMA_TerminateTransfer` (&46143) |
| :black_square_button:      | :black_square_button:       | `DMA_SuspendTransfer` (&46144) |
| :black_square_button:      | :black_square_button:       | `DMA_ResumeTransfer` (&46145) |
| :black_square_button:      | :black_square_button:       | `DMA_ExamineTransfer` (&46146) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_PagesSafe` |
| :black_square_button:      | :black_square_button:       | `Service_PagesUnsafe` |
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


