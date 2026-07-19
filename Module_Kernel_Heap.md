# Module: Kernel (Modules)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Kernel:Heap | ROM modules | Internals | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Kernel_Heap](https://ro64status.riscos.online/Module_Kernel_Heap-01-1aade73199969afc.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|  21.88% |  50.00% |  25.00% |


## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component will provide the handling of the `OS_Heap`
calls.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `OS_Heap` 0 (Init) |
| :white_check_mark:      | :black_square_button:       | `OS_Heap` 1 (Desc) |
| :white_check_mark:      | :black_square_button:       | `OS_Heap` 2 (Get) |
| :white_check_mark:      | :black_square_button:       | `OS_Heap` 3 (Free) |
| :white_check_mark:      | :black_square_button:       | `OS_Heap` 4 (ExtendBlock) |
| :white_check_mark:      | :black_square_button:       | `OS_Heap` 5 (ExtendHeap) |
| :white_check_mark:      | :black_square_button:       | `OS_Heap` 6 (ReadBlockSize) |
| :black_square_button:      | :black_square_button:       | Free link is relative to the free block |
| :black_square_button:      | :black_square_button:       | Blocks are cleared on free |
| :black_square_button:      | :black_square_button:       | Blocks are cleared on allocate |
| :black_square_button:      | :black_square_button:       | Extend actually extends (not allocate, copy and free) |
| :black_square_button:      | :black_square_button:       | Heap can be validated |
| :black_square_button:      | :black_square_button:       | Corrupt header is detected |
| :black_square_button:      | :black_square_button:       | Inconsistency when allocating is detected |
| :black_square_button:      | :black_square_button:       | Corrupt free is detected |
| :black_square_button:      | :black_square_button:       | Invalid free is detected |


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `OS_Heap` (&1e) |
| :white_check_mark:      | :black_square_button:       | `Heap_Heap` (testing interface) |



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


*None*


