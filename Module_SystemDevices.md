# Module: SystemDevices

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SystemDevices | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SystemDevices](https://ro64status.riscos.online/Module_SystemDevices-01-b2a0decfaca54253.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/systemdevs.html)


## Relationships

![Diagram from Module_SystemDevices](https://ro64status.riscos.online/Module_SystemDevices-02-e21e05fc43a3ce03.png)

![Diagram from Module_SystemDevices](https://ro64status.riscos.online/Module_SystemDevices-03-ba44670b423e3d18.png)


## Discovered features


* Has file access
* Has nvram state
* Has services
* Has services fast
* Uses console input
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Filesystem |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |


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


