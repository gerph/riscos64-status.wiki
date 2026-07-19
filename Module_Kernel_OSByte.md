# Module: Kernel (OS_Byte)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Kernel:OSByte | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Kernel_OSByte](https://ro64status.riscos.online/Module_Kernel_OSByte-01-a9f25a636bda67a2.png)



### Completeness

| Functionality | SWIs | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component provides `OS_Byte` implementation. The
`OS_Byte` system doesn't need to be complete; very limited functionality
is needed for many parts of the system to function.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/osbyte.html)

Index: [PRM](http://www.riscos.com/support/developers/prm_index/osbytes.html#51005)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Calls vector for `OS_Byte` |
| :black_square_button:      | :black_square_button:       | R/W calls return the next OS_Byte entry by default |
| :black_square_button:      | :black_square_button:       | `OS_Byte 0`   (ReadMOSVersion) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 1`   (ReadUserFlag) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 3`   (SelectOutputStreams) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 4`   (WriteCursorKeyStatus) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 5`   (SetPrinterType) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 6`   (SetPrinterIgnore) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 7`   (WriteSerialRxRate) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 8`   (WriteSerialTxRate) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 9`   (WriteFirstFlashDuration) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 10`  (WriteSecondFlashDuration) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 11`  (WriteKeyAutoRepeatDelay) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 12`  (WriteKeyAutoRepeatRate) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 13`  (DisableEvent) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 14`  (EnableEvent) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 15`  (FlushAllBuffers) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 18`  (ResetFunctionKeys) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 19`  (WaitForVSync) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 20`  (ResetCharacterDefinitions) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 21`  (FlushBuffer) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 25`  (ResetCharacterDefinitionGroups) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 70`  (ChangeCountry) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 71`  (ChangeKeyboardAlphabet) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 106` (SelectPointerShape) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 112` (SelectScreenRender) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 113` (SelectScreenDisplay) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 117` (ReadVDUStatus) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 118` (UpdateKeyboardLEDs) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 121` (KeyboardScan) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 122` (KeyboardScanLimited) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 124` (ClearEscape) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 125` (SetEscape) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 126` (AcknowledgeEscape) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 127` (CheckEOF) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 128` (ReadFreeOrUsedBuffer) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 129` (ReadKeyboard) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 134` (ReadTextInputCursor) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 135` (ReadTextInputCharacter) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 138` (InsertIntoBuffer) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 139` (SetFSOptions) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 144` (SetVerticalShiftAndInterlace) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 145` (RemoveFromBuffer) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 152` (ExamineBuffer) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 153` (InsertIntoInputBuffer) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 160` (ReadVduVariable) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 161` (ReadNVRAM) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 162` (WriteNVRAM) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 163` (ReadWriteGraphicsInformation) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 165` (ReadTextOutputCursor) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 182` (RWPrinterNoIgnore) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 194` (ReadSecondFlashDuration) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 195` (ReadFirstFlashDuration) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 196` (RWKeyAutoRepeatDelay) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 197` (RWKeyAutoRepeatRate) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 198` (RWExecFileHandle) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 199` (RWSpoolFileHandle) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 200` (RWBreakEscapeEffect) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 201` (RWKeyboardDisable) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 202` (RWKeyboardStatus) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 210` (RWSoundSuppression) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 211` (RWBellChannel) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 212` (RWBellVolume) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 213` (RWBellFrequency) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 214` (RWBellDuration) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 217` (RWPagedModeLineCount) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 218` (RWBytesInVduQueue) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 219` (RWTabKeyCode) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 220` (RWEscapeCharacter) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 221` (RWInputBufferInterpretationC0) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 222` (RWInputBufferInterpretationD0) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 223` (RWInputBufferInterpretationE0) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 224` (RWInputBufferInterpretationF0) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 225` (RWInputBufferInterpretation80) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 226` (RWInputBufferInterpretation90) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 227` (RWInputBufferInterpretationA0) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 228` (RWInputBufferInterpretationB0) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 229` (RWEscapeStatus) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 236` (RWCharacterDestinationStatus) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 237` (RWCursorKeyStatus) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 240` (RWCountry) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 245` (RWPrinterType) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 246` (RWPrinterIgnore) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 250` (ReadScreenBankRender) |
| :black_square_button:      | :black_square_button:       | `OS_Byte 251` (ReadScreenBankDisplay) |

The list here should not be assumed to be a requirement for the `OS_Byte` calls to be implemented, but an indication of where they were implemented previously.


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Byte` (&6) |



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


