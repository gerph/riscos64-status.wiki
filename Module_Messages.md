# Module: Messages

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Messages | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Messages](https://ro64status.riscos.online/Module_Messages-01-ab61f3ec5137f240.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Summary

Messages is the UK/global message-resource provider. It registers its embedded message files in ResourceFS and restores them on ResourceFSStarting; MessageTrans then opens and translates these files for other components.



## Relationships

![Diagram from Module_Messages](https://ro64status.riscos.online/Module_Messages-02-45199bce27afaea1.png)

![Diagram from Module_Messages](https://ro64status.riscos.online/Module_Messages-03-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has services
* Has services fast
* Uses econet

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Printer driver |
| :black_square_button:      | :black_square_button:       | Resourcefs files |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarting` |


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


* `ARM`
* `Econet`
* `MessageTrans`
* `PDriver`
* `ResourceFS`
* `Wimp`


