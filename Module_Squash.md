# Module: Squash

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Squash | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Squash](https://ro64status.riscos.online/Module_Squash-01-a4901c74741bd5fb.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Summary

Squash is a restartable, lossless streaming compression/decompression module. Its store-to-store SWI interface was designed so a caller can resume work when buffers are exhausted, rather than needing the full input/output in memory.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/squash.html)


## Relationships

![Diagram from Module_Squash](https://ro64status.riscos.online/Module_Squash-02-6dbacb3450f9afbe.png)

![Diagram from Module_Squash](https://ro64status.riscos.online/Module_Squash-03-ba44670b423e3d18.png)


## Discovered features


* Has swis
* Is hardware specific
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Can compress data with fully specified output buffer |
| :black_square_button:      | :black_square_button:       | Can compress data with small output buffer |
| :black_square_button:      | :black_square_button:       | Can compress data with incomplete input data |
| :black_square_button:      | :black_square_button:       | Can decompress data with fully specified output buffer |
| :black_square_button:      | :black_square_button:       | Can decompress data with small output buffer |
| :black_square_button:      | :black_square_button:       | Can decompress data with incomplete input data |
| :black_square_button:      | :black_square_button:       | Reports corrupt data |


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Squash_Compress` (&42700) |
| :black_square_button:      | :black_square_button:       | `Squash_Decompress` (&42701) |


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


* `MessageTrans`


