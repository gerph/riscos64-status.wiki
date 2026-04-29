# Module: RamFS

## Development status

![Diagram from Module_RamFS](https://ro64status.riscos.online/Module_RamFS-01-91c5d9341a5fd347.png)



### Completeness

| Functionality | Commands | SWIs | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/ramfs.html)

## Discovered features


* Has disc access
* Has nvram state
* Has swis
* Uses dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Filecore filesystem |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Ram` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `RamFS_DiscOp` (&40780) |
| :black_square_button:      | :black_square_button:       | `RamFS_NOP` (&40781) |
| :black_square_button:      | :black_square_button:       | `RamFS_Drives` (&40782) |
| :black_square_button:      | :black_square_button:       | `RamFS_FreeSpace` (&40783) |
| :black_square_button:      | :black_square_button:       | `RamFS_DescribeDisc` (&40785) |
| :black_square_button:      | :black_square_button:       | `RamFS_DiscOp64` (&40786) |
| :black_square_button:      | :black_square_button:       | `RamFS_MiscOp` (&4078C) |
| :black_square_button:      | :black_square_button:       | `RamFS_SectorDiscOp` (&4078D) |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DiscDismounted` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `FileCore`
* `MessageTrans`


