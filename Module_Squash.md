# Module: Squash

## Development status

![Diagram from Module_Squash](https://ro64status.riscos.online/Module_Squash-01-86dd27b71a1f8da6.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/squash.html)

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


