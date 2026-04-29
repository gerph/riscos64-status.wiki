# Module: SerialMouse

## Development status

![Diagram from Module_SerialMouse](https://ro64status.riscos.online/Module_SerialMouse-01-5e90a5570443e19a.png)



### Completeness

| Services | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |



## Discovered features


* Has background processing
* Has file access
* Has serial access
* Has services
* Has services fast
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `PointerV` |
| :black_square_button:      | :black_square_button:       | `TickerV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `KEYV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


