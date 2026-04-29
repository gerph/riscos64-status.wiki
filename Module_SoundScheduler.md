# Module: SoundScheduler

## Development status

![Diagram from Module_SoundScheduler](https://ro64status.riscos.online/Module_SoundScheduler-01-b99e779d6b0e7758.png)



### Completeness

| Commands | SWIs | Services | Uses Services | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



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
| :black_square_button:      | :black_square_button:       | `*QSound` |
| :black_square_button:      | :black_square_button:       | `*Tempo` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Sound_QInit` (&401C0) |
| :black_square_button:      | :black_square_button:       | `Sound_QSchedule` (&401C1) |
| :black_square_button:      | :black_square_button:       | `Sound_QRemove` (&401C2) |
| :black_square_button:      | :black_square_button:       | `Sound_QFree` (&401C3) |
| :black_square_button:      | :black_square_button:       | `Sound_QSDispatch` (&401C4) |
| :black_square_button:      | :black_square_button:       | `Sound_QTempo` (&401C5) |
| :black_square_button:      | :black_square_button:       | `Sound_QBeat` (&401C6) |
| :black_square_button:      | :black_square_button:       | `Sound_QInterface` (&401C7) |
| :black_square_button:      | :black_square_button:       | `Sound_QSchedule32` (&401C8) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Sound` |


### Vectors


*None*


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Sound` |


### UpCalls


*None*


### Modules


* `MessageTrans`
* `Sound`


