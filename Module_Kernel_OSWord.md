# Module: Kernel (OS_Word)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Kernel:OSWord | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Kernel_OSWord](https://ro64status.riscos.online/Module_Kernel_OSWord-01-750a271bddc9eeff.png)



### Completeness

| Functionality | SWIs | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component provides `OS_Word` implementation. The
`OS_Word` system doesn't need to be complete; very limited functionality
is needed for many parts of the system to function. Indeed, many parts should
really be moved out of `OS_Word`.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/osword.html)

Index: [PRM](http://www.riscos.com/support/developers/prm_index/oswords.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Calls vector for `OS_Word` |
| :black_square_button:      | :black_square_button:       | `OS_Word 0`   (ReadLine) |
| :black_square_button:      | :black_square_button:       | `OS_Word 1`   (ReadSystemClock) |
| :black_square_button:      | :black_square_button:       | `OS_Word 2`   (WriteSystemClock) |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 3`   (ReadIntervalTimer)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 4`   (WriteIntervalTimer)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 5`   (ReadIOProcessorMemory)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 6`   (WriteIOProcessorMemory)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 7`   (GenerateSound)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 8`   (DefineSoundEnvelope)~ |
| :black_square_button:      | :black_square_button:       | `OS_Word 9`   (ReadPixelColour) |
| :black_square_button:      | :black_square_button:       | `OS_Word 10`  (ReadCharacterDefinition) |
| :black_square_button:      | :black_square_button:       | `OS_Word 11`  (ReadPalette) |
| :black_square_button:      | :black_square_button:       | `OS_Word 12`  (WritePalette) |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 13`  (ReadGraphicsPositions)~ |
| :black_square_button:      | :black_square_button:       | `OS_Word 14`  (ReadRealTimeClock) |
| :black_square_button:      | :black_square_button:       | `OS_Word 15`  (WriteRealTimeClock) |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 16`  (Econet_Transmit)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 17`  (Econet_Receive)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 18`  (Econet_ReadArguments)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 19`  (Econet_ReadAndSetMisc)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 20`  (Econet_DoFSOp)~ |
| :black_square_button:      | :black_square_button:       | `OS_Word 21`  (DefinePointerAndMouse) |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 22`  (WriteScreenBaseAddress)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 40`  (Millepede_Graphics)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 64`  (AMS_Mouse1)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 65`  (AMS_Mouse2)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 66`  (DFS_SRAMTransfer)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 67`  (DFS_SRAMLoadOrSave)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 68`  (AMX_MouseSupport)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 69`  (Aries_RAMMoveOrSwap)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 70`  (BBCSoft)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 71`  (Howsoft)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 95`  (BBCSoft_Monitor)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 96`  (VFS_ReadSequenceNumber)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 97`  (VFS_UnAllocated)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 98`  (VFS_DoCommand)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 99`  (VFS_ReadLastErrorInfo)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 100` (VFS_ReadCurrentFCode)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 112` (ADFS_ReadSequenceNumber)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 113` (ADFS_ReadFreeSpace)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 114` (ADFS_DoCommand)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 115` (ADFS_ReadLastErrorInfo)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 122` (TeleText)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 123` (Modem)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 125` (DFS_ReadSequenceNumber)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 126` (DFS_ReadDiscSize)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 127` (DFS_DoCommand)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 128` (IEEE_DoCommand)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 130` (CambridgeRing_Parameters)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 131` (CambridgeRing_Transmit)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 132` (CambridgeRing_Poll)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 144` (TransportService)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 160` (IsolatedWordREcogniser)~ |

The list here should not be assumed to be a requirement for the `OS_Word` calls to be implemented, but an indication of where they were implemented previously.
Those marked with a strikeout are not expected to be required.


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Word` (&7) |



### Services

*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `WordV` |


### Events

*None*


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ByteV` |


### Events


*None*


### UpCalls


*None*


### Modules


*None*


