# Module: PrinterBuffer

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| PrinterBuffer | ROM modules | Functional | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_PrinterBuffer](https://ro64status.riscos.online/Module_PrinterBuffer-01-2b56a7433b85cedc.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |


## Summary

PrinterBuffer is the OS printer output buffer and driver bridge. It is started/reinitialised when the Kernel buffer system starts.



## Relationships

![Diagram from Module_PrinterBuffer](https://ro64status.riscos.online/Module_PrinterBuffer-02-7bc435f07fb8fcba.png)

![Diagram from Module_PrinterBuffer](https://ro64status.riscos.online/Module_PrinterBuffer-03-ba44670b423e3d18.png)


## Discovered features


* Has nvram state
* Has services
* Has services fast

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Buffer for PrinterDriver |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_BufferStarting` |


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


* `Buffer`


