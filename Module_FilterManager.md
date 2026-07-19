# Module: FilterManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FilterManager | ROM modules | Internals | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FilterManager](https://ro64status.riscos.online/Module_FilterManager-01-c43ffef02591406a.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% | 100.00% |   0.00% | 100.00% |  59.26% |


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
| :black_square_button:      | :black_square_button:       | Registers with the Wimp |
| :black_square_button:      | :black_square_button:       | Re-registers on WimpFilters service |
| :black_square_button:      | :black_square_button:       | Dispatches Pre-filters |
| :black_square_button:      | :black_square_button:       | Dispatches Post-filters |
| :black_square_button:      | :black_square_button:       | Dispatches Rect-filters |
| :black_square_button:      | :black_square_button:       | Dispatches Copy-filters |
| :black_square_button:      | :black_square_button:       | Dispatches PostRect-filters |
| :black_square_button:      | :black_square_button:       | Dispatches PostIcon-filters |
| :black_square_button:      | :black_square_button:       | Dispatches IconBorder-filters |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Filters` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Filter_RegisterPreFilter` (&42640) |
| :white_check_mark:      | :white_check_mark:       | `Filter_RegisterPostFilter` (&42641) |
| :white_check_mark:      | :white_check_mark:       | `Filter_DeRegisterPreFilter` (&42642) |
| :white_check_mark:      | :white_check_mark:       | `Filter_DeRegisterPostFilter` (&42643) |
| :white_check_mark:      | :white_check_mark:       | `Filter_RegisterRectFilter` (&42644) |
| :white_check_mark:      | :white_check_mark:       | `Filter_DeRegisterRectFilter` (&42645) |
| :white_check_mark:      | :white_check_mark:       | `Filter_RegisterCopyFilter` (&42646) |
| :white_check_mark:      | :white_check_mark:       | `Filter_DeRegisterCopyFilter` (&42647) |
| :white_check_mark:      | :white_check_mark:       | `Filter_RegisterPostRectFilter` (&42648) |
| :white_check_mark:      | :white_check_mark:       | `Filter_DeRegisterPostRectFilter` (&42649) |
| :white_check_mark:      | :white_check_mark:       | `Filter_RegisterPostIconFilter` (&4264A) |
| :white_check_mark:      | :white_check_mark:       | `Filter_DeRegisterPostIconFilter` (&4264B) |
| :white_check_mark:      | :white_check_mark:       | `Filter_RegisterIconBorderFilter` (&4264C) |
| :white_check_mark:      | :white_check_mark:       | `Filter_DeRegisterIconBorderFilter` (&4264D) |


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
| :white_check_mark:      | :white_check_mark:       | `Service_FilterManagerDying` |
| :white_check_mark:      | :white_check_mark:       | `Service_FilterManagerInstalled` |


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


