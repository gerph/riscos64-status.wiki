# Module: UK

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| UK | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_UK](https://ro64status.riscos.online/Module_UK-01-0a7352797c1ec979.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Summary

UK is the concrete United Kingdom territory plug-in: it supplies UK date/time/calendar, collation/transform and symbol tables, installs UK$Path and opens UK message resources when the Territory Manager is available.



## Relationships

![Diagram from Module_UK](https://ro64status.riscos.online/Module_UK-02-b873193846015a12.png)

![Diagram from Module_UK](https://ro64status.riscos.online/Module_UK-03-ba44670b423e3d18.png)


## Discovered features


* Has nvram state
* Has services
* Has services fast
* Sets variables
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Territory |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_TerritoryManagerLoaded` |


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
* `Territory`


