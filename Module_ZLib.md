# Module: ZLib

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ZLib | ROM modules | - | Built | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ZLib](https://ro64status.riscos.online/Module_ZLib-01-1154b78124713518.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

ZLib is the shared RISC OS wrapper for the zlib lossless in-memory compression library. It offers a simple Squash-compatible SWI interface as well as a direct zlib replacement interface, so clients need not link their own copy.



## Relationships

![Diagram from Module_ZLib](https://ro64status.riscos.online/Module_ZLib-02-4bb7d735bbe4a160.png)

![Diagram from Module_ZLib](https://ro64status.riscos.online/Module_ZLib-03-ba44670b423e3d18.png)


## Discovered features


* Has file access
* Has services
* Has services fast
* Has swis
* Is c
* Uses dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | License info |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ZLib_Compress` (&53AC0) |
| :white_check_mark:      | :black_square_button:       | `ZLib_Decompress` (&53AC1) |
| :white_check_mark:      | :black_square_button:       | `ZLib_CRC32` (&53AC2) |
| :white_check_mark:      | :black_square_button:       | `ZLib_Adler32` (&53AC3) |
| :white_check_mark:      | :black_square_button:       | `ZLib_Version` (&53AC4) |
| :white_check_mark:      | :black_square_button:       | `ZLib_ZCompress` (&53AC5) |
| :white_check_mark:      | :black_square_button:       | `ZLib_ZCompress2` (&53AC6) |
| :white_check_mark:      | :black_square_button:       | `ZLib_ZUncompress` (&53AC7) |
| :white_check_mark:      | :black_square_button:       | `ZLib_DeflateInit` (&53AC8) |
| :white_check_mark:      | :black_square_button:       | `ZLib_InflateInit` (&53AC9) |
| :white_check_mark:      | :black_square_button:       | `ZLib_DeflateInit2` (&53ACA) |
| :white_check_mark:      | :black_square_button:       | `ZLib_InflateInit2` (&53ACB) |
| :white_check_mark:      | :black_square_button:       | `ZLib_Deflate` (&53ACC) |
| :white_check_mark:      | :black_square_button:       | `ZLib_DeflateEnd` (&53ACD) |
| :white_check_mark:      | :black_square_button:       | `ZLib_Inflate` (&53ACE) |
| :white_check_mark:      | :black_square_button:       | `ZLib_InflateEnd` (&53ACF) |
| :white_check_mark:      | :black_square_button:       | `ZLib_DeflateSetDictionary` (&53AD0) |
| :white_check_mark:      | :black_square_button:       | `ZLib_DeflateCopy` (&53AD1) |
| :white_check_mark:      | :black_square_button:       | `ZLib_DeflateReset` (&53AD2) |
| :white_check_mark:      | :black_square_button:       | `ZLib_DeflateParams` (&53AD3) |
| :white_check_mark:      | :black_square_button:       | `ZLib_InflateSetDictionary` (&53AD4) |
| :white_check_mark:      | :black_square_button:       | `ZLib_InflateSync` (&53AD5) |
| :white_check_mark:      | :black_square_button:       | `ZLib_InflateReset` (&53AD6) |
| :white_check_mark:      | :black_square_button:       | `ZLib_GZOpen` (&53AD7) |
| :white_check_mark:      | :black_square_button:       | `ZLib_GZRead` (&53AD8) |
| :white_check_mark:      | :black_square_button:       | `ZLib_GZWrite` (&53AD9) |
| :white_check_mark:      | :black_square_button:       | `ZLib_GZFlush` (&53ADA) |
| :white_check_mark:      | :black_square_button:       | `ZLib_GZClose` (&53ADB) |
| :white_check_mark:      | :black_square_button:       | `ZLib_GZError` (&53ADC) |
| :white_check_mark:      | :black_square_button:       | `ZLib_GZSeek` (&53ADD) |
| :white_check_mark:      | :black_square_button:       | `ZLib_GZTell` (&53ADE) |
| :white_check_mark:      | :black_square_button:       | `ZLib_GZEOF` (&53ADF) |
| :white_check_mark:      | :black_square_button:       | `ZLib_TaskAssociate` (&53AE0) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |
| :white_check_mark:      | :black_square_button:       | `Service_WimpCloseDown` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`


