# Module: WindowManager (Text rendering)

## Summary

The text rendering within the WindowManager is a big part of how icons
are drawn, and affects the operations that can be used on the rest of the
system. Text rendering can be initially implemented in the form of the
`Wimp_TextOp` operations, and then expanded to be used by other parts of
the system.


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
| :black_square_button:      | :black_square_button:       | Truncate with ellipsis |
| :black_square_button:      | :black_square_button:       | Read split point |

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
