# Module: FilterManager

## Development status

![Diagram from Module_FilterManager](https://ro64status.riscos.online/Module_FilterManager-01-c597ac5bcd86882d.png)



### Completeness

| Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/filterman.html)

## Discovered features


* Has services
* Has services fast
* Has swis
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Filters` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Filter_RegisterPreFilter` (&42640) |
| :black_square_button:      | :black_square_button:       | `Filter_RegisterPostFilter` (&42641) |
| :black_square_button:      | :black_square_button:       | `Filter_DeRegisterPreFilter` (&42642) |
| :black_square_button:      | :black_square_button:       | `Filter_DeRegisterPostFilter` (&42643) |
| :black_square_button:      | :black_square_button:       | `Filter_RegisterRectFilter` (&42644) |
| :black_square_button:      | :black_square_button:       | `Filter_DeRegisterRectFilter` (&42645) |
| :black_square_button:      | :black_square_button:       | `Filter_RegisterCopyFilter` (&42646) |
| :black_square_button:      | :black_square_button:       | `Filter_DeRegisterCopyFilter` (&42647) |
| :black_square_button:      | :black_square_button:       | `Filter_RegisterPostRectFilter` (&42648) |
| :black_square_button:      | :black_square_button:       | `Filter_DeRegisterPostRectFilter` (&42649) |
| :black_square_button:      | :black_square_button:       | `Filter_RegisterPostIconFilter` (&4264A) |
| :black_square_button:      | :black_square_button:       | `Filter_DeRegisterPostIconFilter` (&4264B) |
| :black_square_button:      | :black_square_button:       | `Filter_RegisterIconBorderFilter` (&4264C) |
| :black_square_button:      | :black_square_button:       | `Filter_DeRegisterIconBorderFilter` (&4264D) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_WimpRegisterFilters` |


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
| :black_square_button:      | :black_square_button:       | `Service_FilterManagerDying` |
| :black_square_button:      | :black_square_button:       | `Service_FilterManagerInstalled` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `TaskManager`
* `Wimp`


