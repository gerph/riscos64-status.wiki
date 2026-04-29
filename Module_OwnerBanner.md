# Module: OwnerBanner

## Development status

![Diagram from Module_OwnerBanner](https://ro64status.riscos.online/Module_OwnerBanner-01-0a25f61d12e95f38.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |



## Discovered features


* Has services
* Has services fast
* Uses console output
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | System banner text on startup |
| :white_check_mark:      | :white_check_mark:       | System banner user name/address text on startup |
| :black_square_button:      | :black_square_button:       | System banner graphics on startup |
| :black_square_button:      | :black_square_button:       | System banner graphics on start desktop |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DesktopWelcome` |
| :white_check_mark:      | :white_check_mark:       | `Service_OSInitBanner` |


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


* `ColourTrans`
* `Wimp`


