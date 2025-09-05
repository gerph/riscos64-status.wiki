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
| :white_check_mark:      | :black_square_button:       | Breakpoints |
| :white_check_mark:      | :white_check_mark:       | ARM32 default in ARM32 host, AArch64 default in AArch64 host |
| :white_check_mark:      | :white_check_mark:       | Provides comments on immediate constants |
| :black_square_button:      | :black_square_button:       | Uses MessageTrans |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*BreakClr` |
| :white_check_mark:      | :black_square_button:       | `*BreakList` |
| :white_check_mark:      | :black_square_button:       | `*BreakSet` |
| :white_check_mark:      | :black_square_button:       | `*Continue` |
| :white_check_mark:      | :black_square_button:       | `*Debug` |
| :white_check_mark:      | :white_check_mark:       | `*InitStore` |
| :white_check_mark:      | :white_check_mark:       | `*Memory` |
| :white_check_mark:      | :white_check_mark:       | `*MemoryA` |
| :white_check_mark:      | :white_check_mark:       | `*MemoryI` |
| :white_check_mark:      | :white_check_mark:       | `*DumpI` |
| :white_check_mark:      | :white_check_mark:       | `*ShowRegs` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Debugger_Disassemble` (&40380) |
| :white_check_mark:      | :white_check_mark:       | `Debugger_DisassembleThumb` (&40381) |
| :black_square_button:      | :black_square_button:       | `Debugger_Flags` (&40382) |
| :black_square_button:      | :black_square_button:       | `Debugger_CPU` (&40383) |
| :black_square_button:      | :black_square_button:       | `Debugger_DisassemblePlus` (&40384) |
| :white_check_mark:      | :white_check_mark:       | `Debugger_DisassembleArch` (&40385) |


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


