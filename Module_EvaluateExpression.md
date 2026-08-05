# Module: EvaluateExpression

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| EvaluateExpression | ROM modules | Automated | Automated | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_EvaluateExpression](https://ro64status.riscos.online/Module_EvaluateExpression-01-7d6ee8791aa3d818.png)



### Completeness

| Functionality | Commands | SWIs | TOTAL |
| --- | --- | --- | --- |
| 100.00% | 100.00% | 100.00% | 100.00% |


## Summary

The EvaluateExpression module provides the interface for expression processing,
used by `OS_EvaluateExpression`.

The expectation is that there will be both command line versions of the
implementation that can be used for testing, and a module which
implements the equivalent of the `OS_EvaluateExpression` SWI calls.


## Relationships

![Diagram from Module_EvaluateExpression](https://ro64status.riscos.online/Module_EvaluateExpression-02-505c3239f53e39e7.png)

![Diagram from Module_EvaluateExpression](https://ro64status.riscos.online/Module_EvaluateExpression-03-ba44670b423e3d18.png)


## Discovered features


* Has kernel collusion
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Expands variables |
| :white_check_mark:      | :white_check_mark:       | Operates on strings |
| :white_check_mark:      | :white_check_mark:       | Operates on numbers |
| :white_check_mark:      | :white_check_mark:       | Returns strings |
| :white_check_mark:      | :white_check_mark:       | Returns numbers |
| :white_check_mark:      | :white_check_mark:       | Precedence honoured |
| :white_check_mark:      | :white_check_mark:       | `(` expressions |
| :white_check_mark:      | :white_check_mark:       | `(` mismatch reported |
| :white_check_mark:      | :white_check_mark:       | `*` multiply|
| :white_check_mark:      | :white_check_mark:       | `/` division |
| :white_check_mark:      | :white_check_mark:       | `MOD` modulo |
| :white_check_mark:      | :white_check_mark:       | `+` as unary operator |
| :white_check_mark:      | :white_check_mark:       | `-` as unary operator |
| :white_check_mark:      | :white_check_mark:       | `+` as binary operator |
| :white_check_mark:      | :white_check_mark:       | `-` as binary operator |
| :white_check_mark:      | :white_check_mark:       | `<=` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `>=` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `=` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `<>` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `<` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `>` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `<=` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `>=` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `=` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `<>` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `<` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `>` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `<<` shift |
| :white_check_mark:      | :white_check_mark:       | `>>>` shift |
| :white_check_mark:      | :white_check_mark:       | `>>` shift |
| :white_check_mark:      | :white_check_mark:       | `STR` conversion |
| :white_check_mark:      | :white_check_mark:       | `VAL` conversion |
| :white_check_mark:      | :white_check_mark:       | `RIGHT` substring |
| :white_check_mark:      | :white_check_mark:       | `INSTR` search |
| :white_check_mark:      | :white_check_mark:       | `LEFT` substring |
| :white_check_mark:      | :white_check_mark:       | `LEN` length |
| :white_check_mark:      | :white_check_mark:       | `AND` binary operator |
| :white_check_mark:      | :white_check_mark:       | `OR` binary operator |
| :white_check_mark:      | :white_check_mark:       | `EOR` binary operator |
| :white_check_mark:      | :white_check_mark:       | `NOT` unary operator |
| :white_check_mark:      | :white_check_mark:       | `LEAFNAME` file leafname |
| :white_check_mark:      | :white_check_mark:       | `DIRNAME` file dirname |
| :white_check_mark:      | :white_check_mark:       | `CANONICALISE` file canonical name|
| :white_check_mark:      | :white_check_mark:       | `TIMEFORMAT` format specifier |
| :white_check_mark:      | :white_check_mark:       | `SET` variable state |
| :white_check_mark:      | :white_check_mark:       | `MODULEVERSION` module version |



### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*Eval` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `OS_EvaluateExpression` |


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
* `Territory`


