# Module: MakePSFont

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| MakePSFont | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_MakePSFont](https://ro64status.riscos.online/Module_MakePSFont-01-36f98404b8963880.png)



### Completeness

| SWIs | TOTAL |
| --- | --- |
|  50.00% |  50.00% |


## Summary

library-initialisation-code: _makepsf_initialisemodule


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/makepsfont.html)


## Relationships

![Diagram from Module_MakePSFont](https://ro64status.riscos.online/Module_MakePSFont-02-008174336aa345d7.png)

![Diagram from Module_MakePSFont](https://ro64status.riscos.online/Module_MakePSFont-03-ba44670b423e3d18.png)


## Discovered features


* Has swis
* Is c
* Uses graphics output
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
| :white_check_mark:      | :black_square_button:       | `MakePSFont_MakeFont` (&43440) |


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


* `Font`
* `MessageTrans`
* `PDriver`
* `SharedCLibrary`


