# Module: PDriverPS

## Development status

![Diagram from Module_PDriverPS](https://ro64status.riscos.online/Module_PDriverPS-01-31ff7bafbe84ac88.png)



### Completeness

| Functionality | Services | Vectors | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Discovered features


* Has application environment
* Has file access
* Has services
* Has services fast
* Sets variables
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Graphics extension |
| :black_square_button:      | :black_square_button:       | Printer driver |

### Commands


*None*


### SWIs


*None*


### Services

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_PDriverGetMessages` |
| :black_square_button:      | :black_square_button:       | `Service_PDriverStarting` |
| :black_square_button:      | :black_square_button:       | `Service_WimpReportError` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `WrchV` |
| :black_square_button:      | :black_square_button:       | `ByteV` |
| :black_square_button:      | :black_square_button:       | `SpriteV` |
| :black_square_button:      | :black_square_button:       | `DrawV` |
| :black_square_button:      | :black_square_button:       | `ColourV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_PDriverGetMessages` |
| :black_square_button:      | :black_square_button:       | `Service_Print` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `PaletteV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `Draw`
* `Font`
* `JPEG`
* `MakePSFont`
* `MessageTrans`
* `PDriver`
* `Wimp`
