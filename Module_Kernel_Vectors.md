# Module: Kernel (Vectors)

## Development status

![Diagram from Module_Kernel_Vectors](https://ro64status.riscos.online/Module_Kernel_Vectors-01-bc66c5b4a070a26c.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |



## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component provides the registration of vector handlers
and their dispatch.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/softvecs.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Vectors can be appended to head of the list |
| :black_square_button:      | :black_square_button:       | Vectors can be removed from list (all of them) |
| :black_square_button:      | :black_square_button:       | Vectors can be appended to head of the list (removing dupes) |
| :black_square_button:      | :black_square_button:       | Vectors can called |
| :black_square_button:      | :black_square_button:       | Vectors can be claimed |
| :black_square_button:      | :black_square_button:       | Vectors can be post-trapped |
| :black_square_button:      | :black_square_button:       | Applications can be delinked |
| :black_square_button:      | :black_square_button:       | Applications can be relinked |
| :black_square_button:      | :black_square_button:       | Vector enumeration interface (should be added) |



### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Claim` (&1F) |
| :black_square_button:      | :black_square_button:       | `OS_Release` (&20) |
| :black_square_button:      | :black_square_button:       | `OS_CallAVector` (&34) |
| :black_square_button:      | :black_square_button:       | `OS_AddToVector` (&47) |
| :black_square_button:      | :black_square_button:       | `OS_DelinkApplication` (&4D) |
| :black_square_button:      | :black_square_button:       | `OS_RelinkApplication` (&4E) |



### Services

*None*


### Vectors


*None (we implement them!)*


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


