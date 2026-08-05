# Module: ShellCLI

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ShellCLI | ROM modules | Internals | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ShellCLI](https://ro64status.riscos.online/Module_ShellCLI-01-979792121c77ff7c.png)



### Completeness

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|   8.33% |  50.00% |  50.00% |   0.00% |  16.67% |


## Summary

ShellCLI supplies a command-line shell within the desktop environment, coordinating shell execution with Wimp task lifetime and memory availability.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/shellcli.html)


## Relationships

![Diagram from Module_ShellCLI](https://ro64status.riscos.online/Module_ShellCLI-02-95be7cd7ecc03cc8.png)

![Diagram from Module_ShellCLI](https://ro64status.riscos.online/Module_ShellCLI-03-ba44670b423e3d18.png)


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
| :white_check_mark:      | :black_square_button:       | Notice on how to return to desktop |
| :black_square_button:      | :black_square_button:       | Command line prompt shown with `CLI$Prompt` |
| :black_square_button:      | :black_square_button:       | Errors are reported |
| :black_square_button:      | :black_square_button:       | Exits are trapped |
| :black_square_button:      | :black_square_button:       | Errors are trapped |
| :black_square_button:      | :black_square_button:       | Aborts are trapped |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*ShellCLI` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Shell_Create` (&805C0) |
| :white_check_mark:      | :black_square_button:       | `Shell_Destroy` (&805C1) |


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


