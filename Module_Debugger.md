# Module: Debugger

## Discovered features


* Has application environment
* Has dynamic code
* Has services
* Has services fast
* Has swis
* Uses console input
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*BreakClr` |
| :black_square_button:      | :black_square_button:       | `*BreakList` |
| :black_square_button:      | :black_square_button:       | `*BreakSet` |
| :black_square_button:      | :black_square_button:       | `*Continue` |
| :black_square_button:      | :black_square_button:       | `*Debug` |
| :black_square_button:      | :black_square_button:       | `*InitStore` |
| :black_square_button:      | :black_square_button:       | `*Memory` |
| :black_square_button:      | :black_square_button:       | `*MemoryA` |
| :black_square_button:      | :black_square_button:       | `*MemoryI` |
| :black_square_button:      | :black_square_button:       | `*ShowRegs` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Debugger_Disassemble` (&40380) |
| :black_square_button:      | :black_square_button:       | `Debugger_DisassembleThumb` (&40381) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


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


* `Debugger`
* `MessageTrans`


