# Module: BASICTrans

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| BASICTrans | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

BASICTrans is BASIC's token/message translation service: it maps BASIC keywords/tokens and reports translated messages for tools that need to read or present BASIC source.



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/basic.html)


## Relationships

![Diagram from Module_BASICTrans](https://ro64status.riscos.online/Module_BASICTrans-01-b2c2345103ae3f82.png)

![Diagram from Module_BASICTrans](https://ro64status.riscos.online/Module_BASICTrans-02-ba44670b423e3d18.png)


## Discovered features


* Has swis
* Uses console output
* Uses messagetrans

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
| :black_square_button:      | :black_square_button:       | `BASICTrans_HELP` (&42C80) |
| :black_square_button:      | :black_square_button:       | `BASICTrans_Error` (&42C81) |
| :black_square_button:      | :black_square_button:       | `BASICTrans_Message` (&42C82) |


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


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


