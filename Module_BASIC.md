# Module: BASIC

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| BASIC | ROM modules | Stub |  | Steve Revill |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_BASIC](https://ro64status.riscos.online/Module_BASIC-01-f7ea780595dcdf44.png)



### Completeness

| Functionality | Commands | Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

BASIC is the RISC OS BBC BASIC interpreter module, responsible for executing BASIC programs and providing the BASIC command/runtime environment.



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/basic.html)


## Relationships

![Diagram from Module_BASIC](https://ro64status.riscos.online/Module_BASIC-02-610d4fd9f84f132e.png)

![Diagram from Module_BASIC](https://ro64status.riscos.online/Module_BASIC-03-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has dynamic code
* Has file access
* Has pointer control
* Has services
* Has services fast
* Has sound output
* Uses console input
* Uses console output
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Loading tokenised BASIC files |
| :black_square_button:      | :black_square_button:       | Loading textual BASIC files |
| :black_square_button:      | :black_square_button:       | Saving tokenised BASIC files |
| :black_square_button:      | :black_square_button:       | Saving textual BASIC files |
| :black_square_button:      | :black_square_button:       | Psuedo-variable `END` (as variable) |
| :black_square_button:      | :black_square_button:       | Psuedo-variable `HIMEM` |
| :black_square_button:      | :black_square_button:       | Psuedo-variable `LOMEM` |
| :black_square_button:      | :black_square_button:       | Psuedo-variable `PAGE` |
| :black_square_button:      | :black_square_button:       | Psuedo-variable `PTR#` (as function)|
| :black_square_button:      | :black_square_button:       | Psuedo-variable `EXT#` (as function) |
| :black_square_button:      | :black_square_button:       | Psuedo-variable `EOF#` (as function) |
| :black_square_button:      | :black_square_button:       | Pseudo-variable `TIME` |
| :black_square_button:      | :black_square_button:       | Pseudo-variable `TIME$` |
| :black_square_button:      | :black_square_button:       | Pseudo-variable `TOP` |
| :black_square_button:      | :black_square_button:       | Built-in function: `ABS` |
| :black_square_button:      | :black_square_button:       | Built-in function: `ADVAL` |
| :black_square_button:      | :black_square_button:       | Built-in function: `ACS` |
| :black_square_button:      | :black_square_button:       | Built-in function: `ASC` |
| :black_square_button:      | :black_square_button:       | Built-in function: `ASN` |
| :black_square_button:      | :black_square_button:       | Built-in function: `ATN` |
| :black_square_button:      | :black_square_button:       | Built-in function: `BEAT` |
| :black_square_button:      | :black_square_button:       | Built-in function: `BEATS` (as function) |
| :black_square_button:      | :black_square_button:       | Built-in function: `BGET#` |
| :black_square_button:      | :black_square_button:       | Built-in function: `CHR$` |
| :black_square_button:      | :black_square_button:       | Built-in function: `DIM` array (as function) |
| :black_square_button:      | :black_square_button:       | Built-in function: `COS` |
| :black_square_button:      | :black_square_button:       | Built-in function: `DEG` |
| :black_square_button:      | :black_square_button:       | Built-in function: `EXP` |
| :black_square_button:      | :black_square_button:       | Built-in function: `EVAL` |
| :black_square_button:      | :black_square_button:       | Built-in function: `GET` |
| :black_square_button:      | :black_square_button:       | Built-in function: `GET$` |
| :black_square_button:      | :black_square_button:       | Built-in function: `INT` |
| :black_square_button:      | :black_square_button:       | Built-in function: `LEN` |
| :black_square_button:      | :black_square_button:       | Built-in function: `LN` |
| :black_square_button:      | :black_square_button:       | Built-in function: `LOG` |
| :black_square_button:      | :black_square_button:       | Built-in function: `RAD` |
| :black_square_button:      | :black_square_button:       | Built-in function: `RND` |
| :black_square_button:      | :black_square_button:       | Built-in function: `SGN` |
| :black_square_button:      | :black_square_button:       | Built-in function: `SQR` |
| :black_square_button:      | :black_square_button:       | Built-in function: `SIN` |
| :black_square_button:      | :black_square_button:       | Built-in function: `TAN` |
| :black_square_button:      | :black_square_button:       | Built-in function: `VAL` |
| :black_square_button:      | :black_square_button:       | Built-in function: `LEFT$` |
| :black_square_button:      | :black_square_button:       | Built-in function: `OPENIN` |
| :black_square_button:      | :black_square_button:       | Built-in function: `OPENOUT` |
| :black_square_button:      | :black_square_button:       | Built-in function: `OPENUP` |
| :black_square_button:      | :black_square_button:       | Built-in function: `RIGHT$` |
| :black_square_button:      | :black_square_button:       | Built-in function: `STRING$` |
| :black_square_button:      | :black_square_button:       | Built-in function: `INKEY` |
| :black_square_button:      | :black_square_button:       | Built-in function: `INKEY$` |
| :black_square_button:      | :black_square_button:       | Built-in function: `INSTR` |
| :black_square_button:      | :black_square_button:       | Built-in function: `MID$` |
| :black_square_button:      | :black_square_button:       | Built-in function: `MODE` (as function) |
| :black_square_button:      | :black_square_button:       | Built-in function: `POINT` (as function) |
| :black_square_button:      | :black_square_button:       | Built-in function: `POS` |
| :black_square_button:      | :black_square_button:       | Built-in function: `QUIT` (as function) |
| :black_square_button:      | :black_square_button:       | Built-in function: `REPORT` |
| :black_square_button:      | :black_square_button:       | Built-in function: `REPORT$` |
| :black_square_button:      | :black_square_button:       | Built-in function: `STR$` |
| :black_square_button:      | :black_square_button:       | Built-in function: `SUM` |
| :black_square_button:      | :black_square_button:       | Built-in function: `SUMLEN` |
| :black_square_button:      | :black_square_button:       | Built-in function: `TEMPO` |
| :black_square_button:      | :black_square_button:       | Built-in function: `TINT` (as function) |
| :black_square_button:      | :black_square_button:       | Built-in function: `USR` |
| :black_square_button:      | :black_square_button:       | Built-in function: `VDU` (as function) |
| :black_square_button:      | :black_square_button:       | Built-in function: `VPOS` |
| :black_square_button:      | :black_square_button:       | Built-in function: `WIDTH` |
| :black_square_button:      | :black_square_button:       | Built-in function: `ERL` |
| :black_square_button:      | :black_square_button:       | Built-in function: `ERR` |
| :black_square_button:      | :black_square_button:       | Built-in function: `COUNT` |
| :black_square_button:      | :black_square_button:       | Constant: `FALSE` |
| :black_square_button:      | :black_square_button:       | Constant: `TRUE` |
| :black_square_button:      | :black_square_button:       | Constant: `PI` |
| :black_square_button:      | :black_square_button:       | Expression parsing |
| :black_square_button:      | :black_square_button:       | Expression: `FN` |
| :black_square_button:      | :black_square_button:       | Expression: `AND` |
| :black_square_button:      | :black_square_button:       | Expression: `MOD` |
| :black_square_button:      | :black_square_button:       | Expression: `EOR` |
| :black_square_button:      | :black_square_button:       | Expression: `OR` |
| :black_square_button:      | :black_square_button:       | Expression: `NOT` |
| :black_square_button:      | :black_square_button:       | Expression: `DIV` |
| :black_square_button:      | :black_square_button:       | Expression: `+` (operator) |
| :black_square_button:      | :black_square_button:       | Expression: `-` (operator) |
| :black_square_button:      | :black_square_button:       | Expression: `+` (unary) |
| :black_square_button:      | :black_square_button:       | Expression: `-` (unary) |
| :black_square_button:      | :black_square_button:       | Expression: `*` |
| :black_square_button:      | :black_square_button:       | Expression: `/` |
| :black_square_button:      | :black_square_button:       | Expression: `?` (byte memory read) |
| :black_square_button:      | :black_square_button:       | Expression: `!` (word memory read) |
| :black_square_button:      | :black_square_button:       | Expression: `\|` (BASIC float memory read) |
| :black_square_button:      | :black_square_button:       | Expression: `$` (string memory read) |
| :black_square_button:      | :black_square_button:       | Expression: Literal string |
| :black_square_button:      | :black_square_button:       | Expression: Literal integer |
| :black_square_button:      | :black_square_button:       | Expression: Literal float |
| :black_square_button:      | :black_square_button:       | Assignment: unqualified |
| :black_square_button:      | :black_square_button:       | Assignment: `LET` |
| :black_square_button:      | :black_square_button:       | Assignment: array assignment |
| :black_square_button:      | :black_square_button:       | Assignment: `EXT#` |
| :black_square_button:      | :black_square_button:       | Assignment: `HIMEM` |
| :black_square_button:      | :black_square_button:       | Assignment: `LOMEM` |
| :black_square_button:      | :black_square_button:       | Assignment: `PTR#` |
| :black_square_button:      | :black_square_button:       | Assignment: `TIME$` |
| :black_square_button:      | :black_square_button:       | Assignment: `?` (byte memory write) |
| :black_square_button:      | :black_square_button:       | Assignment: `!` (word memory write) |
| :black_square_button:      | :black_square_button:       | Assignment: `\|` (BASIC float memory write) |
| :black_square_button:      | :black_square_button:       | Assignment: `$` (string memory write) |
| :black_square_button:      | :black_square_button:       | Graphics: `BY` |
| :black_square_button:      | :black_square_button:       | Graphics: `CIRCLE` |
| :black_square_button:      | :black_square_button:       | Graphics: `CIRCLE FILL` |
| :black_square_button:      | :black_square_button:       | Graphics: `CLG` |
| :black_square_button:      | :black_square_button:       | Graphics: `DRAW` |
| :black_square_button:      | :black_square_button:       | Graphics: `ELLIPSE` |
| :black_square_button:      | :black_square_button:       | Graphics: `ELLIPSE FILL` |
| :black_square_button:      | :black_square_button:       | Graphics: `GCOL` |
| :black_square_button:      | :black_square_button:       | Graphics: `LINE` |
| :black_square_button:      | :black_square_button:       | Graphics: `MODE` (as statement) |
| :black_square_button:      | :black_square_button:       | Graphics: `MOVE` |
| :black_square_button:      | :black_square_button:       | Graphics: `ORIGIN` |
| :black_square_button:      | :black_square_button:       | Graphics: `PLOT` |
| :black_square_button:      | :black_square_button:       | Graphics: `POINT` |
| :black_square_button:      | :black_square_button:       | Graphics: `WAIT` |
| :black_square_button:      | :black_square_button:       | Graphics: `RECTANGLE` |
| :black_square_button:      | :black_square_button:       | Graphics: `TINT` (as statement) |
| :black_square_button:      | :black_square_button:       | Audio: `BEATS` (as statement) |
| :black_square_button:      | :black_square_button:       | Audio: `ENVELOPE` |
| :black_square_button:      | :black_square_button:       | Audio: `SOUND` |
| :black_square_button:      | :black_square_button:       | Audio: `STEREO` |
| :black_square_button:      | :black_square_button:       | Audio: `TEMPO` (as statement)|
| :black_square_button:      | :black_square_button:       | Audio: `VOICE` |
| :black_square_button:      | :black_square_button:       | Audio: `VOICES` |
| :black_square_button:      | :black_square_button:       | Control flow: `CALL` |
| :black_square_button:      | :black_square_button:       | Control flow: `CASE`...`OF` |
| :black_square_button:      | :black_square_button:       | Control flow: `ELSE` (multi-line) |
| :black_square_button:      | :black_square_button:       | Control flow: `ENDCASE` |
| :black_square_button:      | :black_square_button:       | Control flow: `ENDIF` |
| :black_square_button:      | :black_square_button:       | Control flow: `ENDPROC` |
| :black_square_button:      | :black_square_button:       | Control flow: `ENDWHILE` |
| :black_square_button:      | :black_square_button:       | Control flow: `GOSUB` |
| :black_square_button:      | :black_square_button:       | Control flow: `GOTO` |
| :black_square_button:      | :black_square_button:       | Control flow: `IF` (single line) |
| :black_square_button:      | :black_square_button:       | Control flow: `IF` (multi-line) |
| :black_square_button:      | :black_square_button:       | Control flow: `FN` return (`=`) |
| :black_square_button:      | :black_square_button:       | Control flow: `OTHERWISE` |
| :black_square_button:      | :black_square_button:       | Control flow: `FOR` |
| :black_square_button:      | :black_square_button:       | Control flow: `NEXT` |
| :black_square_button:      | :black_square_button:       | Control flow: `PROC` |
| :black_square_button:      | :black_square_button:       | Control flow: `ON`...`GOSUB` |
| :black_square_button:      | :black_square_button:       | Control flow: `ON`...`GOTO` |
| :black_square_button:      | :black_square_button:       | Control flow: `ON`...`PROC` |
| :black_square_button:      | :black_square_button:       | Control flow: `QUIT` |
| :black_square_button:      | :black_square_button:       | Control flow: `END` (as statement) |
| :black_square_button:      | :black_square_button:       | Control flow: `REPEAT` |
| :black_square_button:      | :black_square_button:       | Control flow: `RETURN` |
| :black_square_button:      | :black_square_button:       | Control flow: `OSCLI` |
| :black_square_button:      | :black_square_button:       | Control flow: `*command` |
| :black_square_button:      | :black_square_button:       | Control flow: `SYS` |
| :black_square_button:      | :black_square_button:       | Control flow: `UNTIL` |
| :black_square_button:      | :black_square_button:       | Control flow: `WHEN` |
| :black_square_button:      | :black_square_button:       | Control flow: `WHILE` |
| :black_square_button:      | :black_square_button:       | Control flow: `THEN` |
| :black_square_button:      | :black_square_button:       | Control flow: `STOP` |
| :black_square_button:      | :black_square_button:       | Text: `CLS` |
| :black_square_button:      | :black_square_button:       | Text: `COLOUR` |
| :black_square_button:      | :black_square_button:       | I/O: `CLOSE#` |
| :black_square_button:      | :black_square_button:       | I/O: `INPUT` |
| :black_square_button:      | :black_square_button:       | I/O: `INPUT LINE` |
| :black_square_button:      | :black_square_button:       | I/O: `INPUT#` |
| :black_square_button:      | :black_square_button:       | I/O: `LINE INPUT` |
| :black_square_button:      | :black_square_button:       | I/O: `BPUT#` |
| :black_square_button:      | :black_square_button:       | I/O: `PRINT` |
| :black_square_button:      | :black_square_button:       | I/O: `PRINT#` |
| :black_square_button:      | :black_square_button:       | I/O: `ON` (as statement) |
| :black_square_button:      | :black_square_button:       | I/O: `OFF` |
| :black_square_button:      | :black_square_button:       | I/O: `TRACE` |
| :black_square_button:      | :black_square_button:       | I/O: `VDU` (as statement) |
| :black_square_button:      | :black_square_button:       | I/O: `GET$#` |
| :black_square_button:      | :black_square_button:       | I/O: `PRINT SPC` |
| :black_square_button:      | :black_square_button:       | I/O: `PRINT TAB` |
| :black_square_button:      | :black_square_button:       | Keyword: `CLEAR` |
| :black_square_button:      | :black_square_button:       | Keyword: `DATA` |
| :black_square_button:      | :black_square_button:       | Keyword: `DEF` |
| :black_square_button:      | :black_square_button:       | Keyword: `DIM` array |
| :black_square_button:      | :black_square_button:       | Keyword: `DIM` memory reservation|
| :black_square_button:      | :black_square_button:       | Keyword: `DIM LOCAL` array |
| :black_square_button:      | :black_square_button:       | Keyword: `LIBRARY` |
| :black_square_button:      | :black_square_button:       | Keyword: `OVERLAY` |
| :black_square_button:      | :black_square_button:       | Keyword: `LOCAL` |
| :black_square_button:      | :black_square_button:       | Keyword: `REM` |
| :black_square_button:      | :black_square_button:       | Keyword: `INSTALL` |
| :black_square_button:      | :black_square_button:       | Keyword: `LEFT$(` (as statement) |
| :black_square_button:      | :black_square_button:       | Keyword: `MID$(` (as statement) |
| :black_square_button:      | :black_square_button:       | Keyword: `RIGHT$(` (as statement) |
| :black_square_button:      | :black_square_button:       | Keyword: `SWAP` |
| :black_square_button:      | :black_square_button:       | Keyword: `MOUSE TO` |
| :black_square_button:      | :black_square_button:       | Keyword: `MOUSE` |
| :black_square_button:      | :black_square_button:       | Data: `RESTORE` |
| :black_square_button:      | :black_square_button:       | Data: `LOCAL DATA` |
| :black_square_button:      | :black_square_button:       | Data: `READ` |
| :black_square_button:      | :black_square_button:       | Error handling: `ERROR` |
| :black_square_button:      | :black_square_button:       | Error handling: `ERROR EXT` |
| :black_square_button:      | :black_square_button:       | Error handling: `ON ERROR` |
| :black_square_button:      | :black_square_button:       | Error handling: `LOCAL ERROR` |
| :black_square_button:      | :black_square_button:       | Error handling: `RESTORE ERROR` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `APPEND` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `AUTO` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `CHAIN` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `CRUNCH` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `DELETE` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `EDIT` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `EDITO` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `HELP` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `LIST` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `LIST` (with match)|
| :black_square_button:      | :black_square_button:       | Immediate commands: `LISTO` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `LOAD` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `LVAR` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `NEW` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `RENUMBER` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `SAVE` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `TEXTLOAD` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `TEXTSAVE` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `TWIN` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `RUN` |
| :black_square_button:      | :black_square_button:       | Immediate commands: `OLD` |
| :black_square_button:      | :black_square_button:       | Number formats with `@%` (`G` general format) |
| :black_square_button:      | :black_square_button:       | Number formats with `@%` (`E` exponent format) |
| :black_square_button:      | :black_square_button:       | Number formats with `@%` (`F` fixed format) |
| :black_square_button:      | :black_square_button:       | Number formats with `@%` (numeric form) |
| :black_square_button:      | :black_square_button:       | Number formats with `@%` (string form) |
| :black_square_button:      | :black_square_button:       | Command line entry with `-quit` |
| :black_square_button:      | :black_square_button:       | Command line entry with `-load` |
| :black_square_button:      | :black_square_button:       | Command line entry with `-chain` |
| :black_square_button:      | :black_square_button:       | Command line entry will implicitly `TEXTLOAD` files |
| :black_square_button:      | :black_square_button:       | ARM assembler |
| :black_square_button:      | :black_square_button:       | AArch64 assembler |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*BASIC` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Memory` |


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


* `BASICTrans`
* `ColourTrans`
* `Sound`
* `Wimp`


