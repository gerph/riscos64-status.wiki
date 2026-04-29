# Module: OSPointer

## Development status

![Diagram from Module_OSPointer](https://ro64status.riscos.online/Module_OSPointer-01-b1243bcaaa0aa187.png)



### Completeness

| Functionality | Services | Vectors | Events | Uses Vectors | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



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
| :black_square_button:      | :black_square_button:       | Buffers |
| :black_square_button:      | :black_square_button:       | Os swis |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_BufferStarting` |
| :black_square_button:      | :black_square_button:       | `Service_DisplayChanged` |
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ByteV` |
| :black_square_button:      | :black_square_button:       | `EventV` |
| :black_square_button:      | :black_square_button:       | `KEYV` |
| :black_square_button:      | :black_square_button:       | `MouseV` |
| :black_square_button:      | :black_square_button:       | `WordV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Expansion` |
| :black_square_button:      | :black_square_button:       | `Event_VSync` |


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `INSV` |
| :black_square_button:      | :black_square_button:       | `KEYV` |
| :black_square_button:      | :black_square_button:       | `PointerV` |
| :black_square_button:      | :black_square_button:       | `REMV` |
| :black_square_button:      | :black_square_button:       | `VideoV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Expansion` |
| :black_square_button:      | :black_square_button:       | `Event_Keyboard` |
| :black_square_button:      | :black_square_button:       | `Event_Mouse` |


### UpCalls


*None*


### Modules


* `Buffer`
* `MessageTrans`


