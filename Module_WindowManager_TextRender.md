# Module: WindowManager (Text rendering)

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Text rendering |
| :black_square_button:      | :black_square_button:       | Text sizing |
| :black_square_button:      | :black_square_button:       | Text colouring |
| :black_square_button:      | :black_square_button:       | Wimp$Font* honoured |
| :black_square_button:      | :black_square_button:       | System font rendering |
| :black_square_button:      | :black_square_button:       | Default font from NVRAM |
| :black_square_button:      | :black_square_button:       | Symbol substitution |

### Commands

*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_TextColour` (&400F0) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetFontColours` (&400F3) |
| :black_square_button:      | :black_square_button:       | `Wimp_TextOp` (&400F9) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 8` (&400F2) |


### Services


*None*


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
* `Font`
