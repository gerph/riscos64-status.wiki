# Module: Obey

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Obey | ROM modules | Complete |  | Julie Stamp | [RISC OS Open](https://gitlab.riscosopen.org/jstamp/Obey/-/tree/CObey) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Obey](https://ro64status.riscos.online/Module_Obey-01-b570e659b1bb9cb4.png)



### Completeness

| Commands | Services | Vectors | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

Obey implements execution of RISC OS Obey command files, the command-script mechanism used during boot and application setup.



## Relationships

![Diagram from Module_Obey](https://ro64status.riscos.online/Module_Obey-02-1e5054fd9895caa3.png)

![Diagram from Module_Obey](https://ro64status.riscos.online/Module_Obey-03-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has dynamic code
* Has file access
* Has services
* Has services fast
* Sets variables
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Obey` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_NewApplication` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ErrorV` |
| :black_square_button:      | :black_square_button:       | `UpCallV` |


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


