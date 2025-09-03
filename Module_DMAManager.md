# Module: DMAManager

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


