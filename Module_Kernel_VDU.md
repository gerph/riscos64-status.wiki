# Module: Kernel (VDU)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Kernel:VDU | ROM modules | Stub | Stub | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Kernel_VDU](https://ro64status.riscos.online/Module_Kernel_VDU-01-c102a9014c764631.png)



### Completeness

| Functionality | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component provides the handling for the VDU character
handling. This is a huge area, and there will be many things that will not
be able to be implemented easily. However, basic functionality is all that
will be required for most simple programs to run.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/softvecs.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | VDU characters in VDU 4 call text render |
| :black_square_button:      | :black_square_button:       | VDU characters in VDU 5 call graphics render |
| :black_square_button:      | :black_square_button:       | Default character definitions are set on start |
| :black_square_button:      | :black_square_button:       | `VDU 0` (do nothing) |
| :black_square_button:      | :black_square_button:       | `VDU 1` (Printer write char) |
| :black_square_button:      | :black_square_button:       | `VDU 2` (Printer enable) |
| :black_square_button:      | :black_square_button:       | `VDU 3` (Printer disable) |
| :black_square_button:      | :black_square_button:       | `VDU 4` (Split cursors) |
| :black_square_button:      | :black_square_button:       | `VDU 5` (Join cursors) |
| :black_square_button:      | :black_square_button:       | `VDU 6` (Output enable) |
| :black_square_button:      | :black_square_button:       | `VDU 7` (System bell) |
| :black_square_button:      | :black_square_button:       | `VDU 8` (Write backspace) |
| :black_square_button:      | :black_square_button:       | `VDU 9` (Write horizontal tab) |
| :black_square_button:      | :black_square_button:       | `VDU 10` (Write line feed) |
| :black_square_button:      | :black_square_button:       | `VDU 11` (Write vertical tab) |
| :black_square_button:      | :black_square_button:       | `VDU 12` (Clear text) |
| :black_square_button:      | :black_square_button:       | `VDU 13` (Write carriage return) |
| :black_square_button:      | :black_square_button:       | `VDU 14` (Paged enable) |
| :black_square_button:      | :black_square_button:       | `VDU 15` (Paged disable) |
| :black_square_button:      | :black_square_button:       | `VDU 16` (Clear graphics) |
| :black_square_button:      | :black_square_button:       | `VDU 17` (Set text colour) |
| :black_square_button:      | :black_square_button:       | `VDU 18` (Set graphics colour) |
| :black_square_button:      | :black_square_button:       | `VDU 19` (External palette set) |
| :black_square_button:      | :black_square_button:       | `VDU 20` (Colours reset) |
| :black_square_button:      | :black_square_button:       | `VDU 21` (Output disable) |
| :black_square_button:      | :black_square_button:       | `VDU 22` (Set mode) |
| :black_square_button:      | :black_square_button:       | `VDU 23` (Define...) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 1`        (Cursor flash) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 2`        (ECF pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 3`        (ECF pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 4`        (ECF pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 5`        (ECF pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 6`        (Dot pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 7`        (Text scroll) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 8`        (Text clear) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 9`        (Flash duration) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 10`       (Flash duration) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 11`       (ECF default) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 12`       (ECF simple pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 13`       (ECF simple pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 14`       (ECF simple pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 15`       (ECF simple pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 16`       (Text movement) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 0`    (Set text tint) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 1`    (Set text tint) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 2`    (Set graphics tint) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 3`    (Set graphics tint) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 4`    (ECF interpretation) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 5`    (Text invert) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 6`    (ECF origin) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 7`    (Graphics charsize) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 0`    (Teletext transparency) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 1`    (Teletext updates) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 2`    (Teletext reveal) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 3`    (Teletext black enable) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 16`   (Teletext quality) |
| :black_square_button:      | :black_square_button:       | `VDU 24` (Set graphics window) |
| :black_square_button:      | :black_square_button:       | `VDU 25` (Plot) |
| :black_square_button:      | :black_square_button:       | `VDU 26` (Window reset) |
| :black_square_button:      | :black_square_button:       | `VDU 27` (No op) |
| :black_square_button:      | :black_square_button:       | `VDU 28` (Set text window) |
| :black_square_button:      | :black_square_button:       | `VDU 29` (Origin set) |
| :black_square_button:      | :black_square_button:       | `VDU 30` (Home) |
| :black_square_button:      | :black_square_button:       | `VDU 31` (Set text position) |
| :black_square_button:      | :black_square_button:       | `VDU 127` (Write delete) |
| :black_square_button:      | :black_square_button:       | Teletext operations go to teletext driver |
| :black_square_button:      | :black_square_button:       | Text windowing honoured |
| :black_square_button:      | :black_square_button:       | Character forwards/backwards movement honoured |
| :black_square_button:      | :black_square_button:       | Line forwards/backwards movement honoured |
| :black_square_button:      | :black_square_button:       | Paged line count handled |
| :black_square_button:      | :black_square_button:       | Always trims character to 8-bit |
| :black_square_button:      | :black_square_button:       | Always trims to 8-bit |
| :black_square_button:      | :black_square_button:       | Character destination: disabled |
| :black_square_button:      | :black_square_button:       | Character destination: VDUXV |
| :black_square_button:      | :black_square_button:       | Character destination: Force printer |
| :black_square_button:      | :black_square_button:       | Character destination: Serial |
| :black_square_button:      | :black_square_button:       | Character destination: No spool |
| :black_square_button:      | :black_square_button:       | Cursor flashing |

Note: There are a lot of operations missing here, not least of which:

* Colour selection in different modes.
* Colour selection for borders
* Graphics operations being passed to graphics system (OS_Plot)
* VDU parameters read by OS_ReadVduVariables
* Palettes
* Text state preservation
* Changing destination (*FX2 / 3?)


### Commands


*None*


### SWIs


*None*



### Services

*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `WrchV` |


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
| :black_square_button:      | :black_square_button:       | `VideoV` |


### Events


*None*


### UpCalls


*None*


### Modules


*None*


