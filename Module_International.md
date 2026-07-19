# Module: International

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| International | ROM modules | Functional | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-international/) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_International](https://ro64status.riscos.online/Module_International-01-0ea2ceb6e71869f5.png)



### Completeness

| Commands | Services | Uses Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/international.html)

## Discovered features


* Has nvram state
* Has services
* Has services fast
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Alphabet` |
| :black_square_button:      | :black_square_button:       | `*Alphabets` |
| :black_square_button:      | :black_square_button:       | `*Configure Country` |
| :black_square_button:      | :black_square_button:       | `*Countries` |
| :black_square_button:      | :black_square_button:       | `*Country` |
| :black_square_button:      | :black_square_button:       | `*Keyboard` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_International` |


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
| :black_square_button:      | :black_square_button:       | `Service_International` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


