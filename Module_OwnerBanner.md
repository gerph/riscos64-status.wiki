# Module: OwnerBanner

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


