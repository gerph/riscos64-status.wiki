# Module: ResourceFS

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/resourcefs.html)

## Discovered features


* Has services
* Has services fast
* Has swis
* Sets variables
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Filesystem |
| :white_check_mark:      | :black_square_button:       | Can list files |
| :white_check_mark:      | :black_square_button:       | Can export files |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*ResourceFS` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ResourceFS_RegisterFiles` (&41B40) |
| :white_check_mark:      | :black_square_button:       | `ResourceFS_DeregisterFiles` (&41B41) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |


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
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSDying` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarted` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |


### Vectors


*None*


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_ModifyingFile` |


### Modules


* `MessageTrans`
* `Territory`


