# Module: Kernel (MemManagement)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Kernel:MemManagement | ROM modules | Stub | Stub | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Kernel_MemManagement](https://ro64status.riscos.online/Module_Kernel_MemManagement-01-7d6488e63e568764.png)



### Completeness

| Functionality | TOTAL |
| --- | --- |
|   0.00% |   0.00% |


## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component will provide the basic implementation of
memory management allowing address space to be partitioned, and page tables
to be setup and updated.

Initially the implementation will just work as stub which will let us see
that the code is functioning properly. This will just be the address space
management and the handling of the page allocations.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Address space allocation |
| :black_square_button:      | :black_square_button:       | Address space release |
| :black_square_button:      | :black_square_button:       | Page assignment |
| :black_square_button:      | :black_square_button:       | Page release |
| :black_square_button:      | :black_square_button:       | Page change |


### Commands


*None*


### SWIs


*None*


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


