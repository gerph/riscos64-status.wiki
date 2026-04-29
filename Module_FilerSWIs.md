# Module: FilerSWIs

## Development status

![Diagram from Module_FilerSWIs](https://ro64status.riscos.online/Module_FilerSWIs-01-4a063d7e4220b906.png)



### Completeness

| SWIs | Services | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/fileraction.html)

## Discovered features


* Has services
* Has services fast
* Has swis

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `FilerAction_SendSelectedDirectory` (&40F80) |
| :black_square_button:      | :black_square_button:       | `FilerAction_SendSelectedFile` (&40F81) |
| :black_square_button:      | :black_square_button:       | `FilerAction_SendStartOperation` (&40F82) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_WimpCloseDown` |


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
* `Wimp`


