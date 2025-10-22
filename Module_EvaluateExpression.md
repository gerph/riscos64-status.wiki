# Module: EvaluateExpression

## Summary

The EvaluateExpression module provides the interface for expression processing,
used by `OS_EvaluateExpression`.

## Discovered features


* Has kernel collusion
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Expands variables |
| :black_square_button:      | :black_square_button:       | Operates on strings |
| :black_square_button:      | :black_square_button:       | Operates on numbers |
| :black_square_button:      | :black_square_button:       | Precedence honoured |
| :black_square_button:      | :black_square_button:       | `(` expressions |
| :black_square_button:      | :black_square_button:       | `(` mismatch reported |
| :black_square_button:      | :black_square_button:       | `*` multiply|
| :black_square_button:      | :black_square_button:       | `/` division |
| :black_square_button:      | :black_square_button:       | `MOD` modulo |
| :black_square_button:      | :black_square_button:       | `+` as unary operator |
| :black_square_button:      | :black_square_button:       | `-` as unary operator |
| :black_square_button:      | :black_square_button:       | `+` as binary operator |
| :black_square_button:      | :black_square_button:       | `-` as binary operator |
| :black_square_button:      | :black_square_button:       | `<=` comparison |
| :black_square_button:      | :black_square_button:       | `>=` comparison |
| :black_square_button:      | :black_square_button:       | `=` comparison |
| :black_square_button:      | :black_square_button:       | `<>` comparison |
| :black_square_button:      | :black_square_button:       | `<` comparison |
| :black_square_button:      | :black_square_button:       | `>` comparison |
| :black_square_button:      | :black_square_button:       | `<<` shift |
| :black_square_button:      | :black_square_button:       | `>>>` shift |
| :black_square_button:      | :black_square_button:       | `>>` shift |
| :black_square_button:      | :black_square_button:       | `STR` conversion |
| :black_square_button:      | :black_square_button:       | `VAL` conversion |
| :black_square_button:      | :black_square_button:       | `RIGHT` substring |
| :black_square_button:      | :black_square_button:       | `INSTR` search |
| :black_square_button:      | :black_square_button:       | `LEFT` substring |
| :black_square_button:      | :black_square_button:       | `LEN` length |
| :black_square_button:      | :black_square_button:       | `AND` binary operator |
| :black_square_button:      | :black_square_button:       | `OR` binary operator |
| :black_square_button:      | :black_square_button:       | `EOR` binary operator |
| :black_square_button:      | :black_square_button:       | `NOT` binary operator |
| :black_square_button:      | :black_square_button:       | `LEAFNAME` file leafname |
| :black_square_button:      | :black_square_button:       | `DIRNAME` file dirname |
| :black_square_button:      | :black_square_button:       | `CANONICALISE` file canonical name|
| :black_square_button:      | :black_square_button:       | `TIMEFORMAT` format specifier |
| :black_square_button:      | :black_square_button:       | `SET` variable state |
| :black_square_button:      | :black_square_button:       | `MODULEVERSION` module version |



### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Eval` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_EvaluateExpression` |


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


