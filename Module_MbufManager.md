# Module: MbufManager

## Development status

![Diagram from Module_MbufManager](https://ro64status.riscos.online/Module_MbufManager-01-a16b3cfab359de9d.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Discovered features


* Has argument parsing
* Has services
* Has services fast
* Has swis
* Uses dynamic area
* Uses heap dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Dci4 statistics |
| :black_square_button:      | :black_square_button:       | License info |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Mbuf_OpenSession` (&4A580) |
| :black_square_button:      | :black_square_button:       | `Mbuf_CloseSession` (&4A581) |
| :black_square_button:      | :black_square_button:       | `Mbuf_Memory` (&4A582) |
| :black_square_button:      | :black_square_button:       | `Mbuf_Statistic` (&4A583) |
| :black_square_button:      | :black_square_button:       | `Mbuf_Control` (&4A584) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_StatisticEnumerate` |
| :black_square_button:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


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
| :black_square_button:      | :black_square_button:       | `Service_MbufManagerStatus` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


*None*


