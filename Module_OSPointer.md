# Module: OSPointer

## Development status

![Diagram from Module_OSPointer](https://ro64status.riscos.online/Module_OSPointer-01-7ca9acbcc1bb217a.png)



### Completeness

| Functionality | Services | Vectors | Events | Uses Vectors | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
| 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% |



## Discovered features


* Has kernel collusion
* Has nvram state
* Has services
* Has services fast

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Buffers |
| :white_check_mark:      | :white_check_mark:       | Os swis |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Service_BufferStarting` |
| :white_check_mark:      | :white_check_mark:       | `Service_DisplayChanged` |
| :white_check_mark:      | :white_check_mark:       | `Service_ModeChange` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `ByteV` |
| :white_check_mark:      | :white_check_mark:       | `EventV` |
| :white_check_mark:      | :white_check_mark:       | `KEYV` |
| :white_check_mark:      | :white_check_mark:       | `MouseV` |
| :white_check_mark:      | :white_check_mark:       | `WordV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Event_Expansion` |
| :white_check_mark:      | :white_check_mark:       | `Event_VSync` |


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `INSV` |
| :white_check_mark:      | :white_check_mark:       | `KEYV` |
| :white_check_mark:      | :white_check_mark:       | `PointerV` |
| :white_check_mark:      | :white_check_mark:       | `REMV` |
| :white_check_mark:      | :white_check_mark:       | `VideoV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Event_Expansion` |
| :white_check_mark:      | :white_check_mark:       | `Event_Keyboard` |
| :white_check_mark:      | :white_check_mark:       | `Event_Mouse` |


### UpCalls


*None*


### Modules


* `Buffer`
* `MessageTrans`


