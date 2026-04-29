# Module: ShellCLI

## Development status

![Diagram from Module_ShellCLI](https://ro64status.riscos.online/Module_ShellCLI-01-28424b71e47eaf0e.png)



### Completeness

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/shellcli.html)

## Discovered features


* Has application environment
* Has services
* Has services fast
* Has swis
* Is desktop application
* Uses console input
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Notice on how to return to desktop |
| :black_square_button:      | :black_square_button:       | Command line prompt shown with `CLI$Prompt` |
| :black_square_button:      | :black_square_button:       | Errors are reported |
| :black_square_button:      | :black_square_button:       | Exits are trapped |
| :black_square_button:      | :black_square_button:       | Errors are trapped |
| :black_square_button:      | :black_square_button:       | Aborts are trapped |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*ShellCLI` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Shell_Create` (&805C0) |
| :black_square_button:      | :black_square_button:       | `Shell_Destroy` (&805C1) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Memory` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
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
* `Shell`
* `Wimp`


