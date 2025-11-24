# Module: BASIC

## Development status

```mermaid
---
    # Frontmatter config, YAML comments
    displayMode: compact
    config:
        theme: forest
        themeCSS: |
            #automated { fill: #903498; }
            #automated_started { fill: #903498; opacity: 72%; }
            #automated_expected { fill: #903498; opacity: 72%; }
            #automated_none { fill: #903498; opacity: 33%; }
            #automated_expected-text { fill: none; }
            #built { fill: #90BC1A; }
            #built_started { fill: #90BC1A; opacity: 72%; }
            #built_expected { fill: #90BC1A; opacity: 72%; }
            #built_none { fill: #90BC1A; opacity: 33%; }
            #built_expected-text { fill: none; }
            #complete { fill: #21B534; }
            #complete_started { fill: #21B534; opacity: 72%; }
            #complete_expected { fill: #21B534; opacity: 72%; }
            #complete_none { fill: #21B534; opacity: 33%; }
            #complete_expected-text { fill: none; }
            #functional { fill: #0095AC; }
            #functional_started { fill: #0095AC; opacity: 72%; }
            #functional_expected { fill: #0095AC; opacity: 72%; }
            #functional_none { fill: #0095AC; opacity: 33%; }
            #functional_expected-text { fill: none; }
            #internals { fill: #1F64AD; }
            #internals_started { fill: #1F64AD; opacity: 72%; }
            #internals_expected { fill: #1F64AD; opacity: 72%; }
            #internals_none { fill: #1F64AD; opacity: 33%; }
            #internals_expected-text { fill: none; }
            #investigate { fill: #E03524; }
            #investigate_started { fill: #E03524; opacity: 72%; }
            #investigate_expected { fill: #E03524; opacity: 72%; }
            #investigate_none { fill: #E03524; opacity: 33%; }
            #investigate_expected-text { fill: none; }
            #prototype { fill: #FFC200; }
            #prototype_started { fill: #FFC200; opacity: 72%; }
            #prototype_expected { fill: #FFC200; opacity: 72%; }
            #prototype_none { fill: #FFC200; opacity: 33%; }
            #prototype_expected-text { fill: none; }
            #stub { fill: #F07C12; }
            #stub_started { fill: #F07C12; opacity: 72%; }
            #stub_expected { fill: #F07C12; opacity: 72%; }
            #stub_none { fill: #F07C12; opacity: 33%; }
            #stub_expected-text { fill: none; }
            #tested { fill: #4040A0; }
            #tested_started { fill: #4040A0; opacity: 72%; }
            #tested_expected { fill: #4040A0; opacity: 72%; }
            #tested_none { fill: #4040A0; opacity: 33%; }
            #tested_expected-text { fill: none; }

            .grid text { text-anchor: start !important;}
            g text.sectionTitle:first-child { font-style: italic; }
            #heading { rx: 0px; stroke: #487e3a; stroke-width: 1px; }

            .section0 { fill: #ffffff }
        gantt:
            useWidth: 800
            rightPadding: 0
            leftPadding: 150
            topAxis: true  #false
            numberSectionStyles: 2
---
gantt
    title BASIC development
    dateFormat YYYY
    axisFormat  
    tickInterval 12month

    section Phase / Status
    Investigate         : investigate,      1901, 1y
    Stub                : stub,             1902, 1y
    Prototype           : prototype,        1903, 1y
    Built               : built,            1904, 1y
    Internals           : internals,        1905, 1y
    Functional          : functional,       1906, 1y
    Complete            : complete,         1907, 1y
    Tested              : tested,           1908, 1y
    Automated           : automated,        1909, 1y


    section Current status

    section Phase #2
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Commands | Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |




## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/basic.html)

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


