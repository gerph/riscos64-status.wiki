# Module: DDEUtils

## Development status

![Diagram from Module_DDEUtils](https://ro64status.riscos.online/Module_DDEUtils-01-8c5dabacfda2811d.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Discovered features


* Has services
* Has services fast
* Has swis
* Sets variables

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Code variables |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Prefix` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `DDEUtils_Prefix` (&42580) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_SetCLSize` (&42581) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_SetCL` (&42582) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_GetCLSize` (&42583) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_GetCl` (&42584) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_ThrowbackRegister` (&42585) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_ThrowbackUnRegister` (&42586) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_ThrowbackStart` (&42587) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_ThrowbackSend` (&42588) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_ThrowbackEnd` (&42589) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_ReadPrefix` (&4258A) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_WimpCloseDown` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `FSCV` |
| :black_square_button:      | :black_square_button:       | `FileV` |
| :black_square_button:      | :black_square_button:       | `FindV` |
| :black_square_button:      | :black_square_button:       | `GBPBV` |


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


* `DDEUtils`
* `MessageTrans`
* `Wimp`


