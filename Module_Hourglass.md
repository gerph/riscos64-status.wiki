# Module: Hourglass

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/hourglass.html)

## Discovered features


* Has background processing
* Has pointer control
* Has services
* Has services fast
* Has swis

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*HOff` |
| :white_check_mark:      | :black_square_button:       | `*HOn` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Hourglass_On` (&406C0) |
| :white_check_mark:      | :black_square_button:       | `Hourglass_Off` (&406C1) |
| :white_check_mark:      | :black_square_button:       | `Hourglass_Smash` (&406C2) |
| :white_check_mark:      | :black_square_button:       | `Hourglass_Start` (&406C3) |
| :white_check_mark:      | :black_square_button:       | `Hourglass_Percentage` (&406C4) |
| :white_check_mark:      | :black_square_button:       | `Hourglass_LEDs` (&406C5) |
| :white_check_mark:      | :black_square_button:       | `Hourglass_Colours` (&406C6) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Error` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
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


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `Hourglass`
* `MessageTrans`


