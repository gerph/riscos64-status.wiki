# Module: NetPrint

## Development status

![Diagram from Module_NetPrint](https://ro64status.riscos.online/Module_NetPrint-01-dfe9ddb07ded0439.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/netprint.html)

## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has swis
* Uses console output
* Uses econet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Econet service |
| :black_square_button:      | :black_square_button:       | Filesystem |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Configure PS` |
| :black_square_button:      | :black_square_button:       | `*ListPS` |
| :black_square_button:      | :black_square_button:       | `*PS` |
| :black_square_button:      | :black_square_button:       | `*SetPS` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `NetPrint_ReadPSNumber` (&40200) |
| :black_square_button:      | :black_square_button:       | `NetPrint_SetPSNumber` (&40201) |
| :black_square_button:      | :black_square_button:       | `NetPrint_ReadPSName` (&40202) |
| :black_square_button:      | :black_square_button:       | `NetPrint_SetPSName` (&40203) |
| :black_square_button:      | :black_square_button:       | `NetPrint_ReadPSTimeouts` (&40204) |
| :black_square_button:      | :black_square_button:       | `NetPrint_SetPSTimeouts` (&40205) |
| :black_square_button:      | :black_square_button:       | `NetPrint_BindPSName` (&40206) |
| :black_square_button:      | :black_square_button:       | `NetPrint_ListServers` (&40207) |
| :black_square_button:      | :black_square_button:       | `NetPrint_ConvertStatusToString` (&40208) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
| :black_square_button:      | :black_square_button:       | `Service_ReAllocatePorts` |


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
| :black_square_button:      | :black_square_button:       | `Service_NetPrintCheckD1` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EconetV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `Econet`
* `Hourglass`
* `MessageTrans`
* `NetPrint`
* `Territory`


