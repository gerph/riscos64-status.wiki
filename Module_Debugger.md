# Module: Debugger

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Debugger | ROM modules | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-debugger-c) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Debugger](https://ro64status.riscos.online/Module_Debugger-01-c17a239bcf15fc13.png)



### Completeness

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|  19.64% |  77.27% |  50.00% |   0.00% |  36.96% |


## Summary

Debugger is the low-level RISC OS debugger/disassembler module, including ARM and Thumb disassembly support plus debugger workspace, floating-point and option handling.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/debugger.html)


## Relationships

![Diagram from Module_Debugger](https://ro64status.riscos.online/Module_Debugger-02-6cfb0d25e3d2a0ac.png)

![Diagram from Module_Debugger](https://ro64status.riscos.online/Module_Debugger-03-ba44670b423e3d18.png)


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
| :black_square_button:      | :black_square_button:       | Indicates target address contents for load instructions |
| :black_square_button:      | :black_square_button:       | Provides warnings in comments for bad usage of instructions |
| :black_square_button:      | :black_square_button:       | `*MemoryI`/`*DumpI` shows function names beside entry points |
| :black_square_button:      | :black_square_button:       | `*MemoryI`/`*DumpI` shows function names at branch points |
| :black_square_button:      | :black_square_button:       | Uses MessageTrans |
| :white_check_mark:      | :white_check_mark:       | DisassembleArch supports ARM |
| :white_check_mark:      | :white_check_mark:       | DisassembleArch supports Thumb |
| :white_check_mark:      | :white_check_mark:       | DisassembleArch supports AArch64 |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `FDwithR13` (use FD with R13, eg. STMDB R13 -> STMFD R13) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `APCS` (use APCS-R register set) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `LFMstack` (use stack notation with LFM & SFM where possible) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `LFS` (use LFS and SFS in preference to LFM & SFM) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `QuoteSWIs` (put quotes around SWI names) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseDCD` (use DCD instead of 'Undefined instruction') |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseVDU` (use VDU x instead of SWI OS_WriteI+x) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `ANDEQasDCD` (use DCD instead of 'ANDEQ' and similar) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseADRL` (use ADRL (ADRX) instead of ADR + ADD/SUB (+ ADD/SUB)) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseADRW` (use ADRW, LDRW, STRW for R12+/-m & [R12,#m]) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `LongMul` (append L to UMUL, SMUL, UMLA, SMLA) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseLDRL` (use LDRL instead of ADR/ADD/SUB + LDR) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseNOP` (use NOP for MOV R0,R0 and BRK for DCD &x6000010) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `OldPSR` (use old CPSR/SPSR names) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `Wide` (disassemble for wide display) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `HSLO` (use HS and LO instead of CS and CC) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `Shift` (append comments of the form x<<y) |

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


