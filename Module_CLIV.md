# Module: CLIV

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| CLIV | ROM modules | Internals | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-cliv) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_CLIV](https://ro64status.riscos.online/Module_CLIV-01-051734775396f85d.png)



### Completeness

| Functionality | Services | Vectors | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  25.00% |   0.00% |   0.00% |   0.00% |  21.43% |


## Summary

The command line interpreter provides an interface for the execution of commands
from modules, filesystems and aliases.



## Relationships

![Diagram from Module_CLIV](https://ro64status.riscos.online/Module_CLIV-02-96a3fa602370898c.png)

![Diagram from Module_CLIV](https://ro64status.riscos.online/Module_CLIV-03-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has kernel collusion
* Has services
* Has services fast
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Cli processor |
| :white_check_mark:      | :black_square_button:       | Terminators for strings are 0, 10, 13 |
| :white_check_mark:      | :black_square_button:       | Leading space and `*` characters skipped |
| :white_check_mark:      | :black_square_button:       | Leading `|` or terminating character makes the command return without error |
| :white_check_mark:      | :black_square_button:       | Command length must not exceed limit. |
| :black_square_button:      | :black_square_button:       | Parse any redirection in the CLI in the form `{` ` ` redirection ` ` filename `}` (for `>`, `<` and `>>`) |
| :black_square_button:      | :black_square_button:       | Redirection may be repeated within the `{}` string. |
| :white_check_mark:      | :black_square_button:       | Filesystem name prefixes of -<fs>- or <fs>: change the temporary filesystem |
| :black_square_button:      | :black_square_button:       | Module name prefix of `<module>:` directs to just that module. |
| :white_check_mark:      | :black_square_button:       | Module name prefix of `Module#<module>:` case insensitive. |
| :black_square_button:      | :black_square_button:       | Modules selected by prefix are made preferred. |
| :black_square_button:      | :black_square_button:       | Leading `/` causes a file to be run. |
| :white_check_mark:      | :black_square_button:       | Leading `%` skips alias checks. |
| :white_check_mark:      | :black_square_button:       | `.` is looked up in aliases first, but if fails, becomes an explicit `FSControl_CAT` |
| :white_check_mark:      | :black_square_button:       | Command is checked against `Alias$<command>` with `.` terminator treated as a wildcard. |
| :white_check_mark:      | :black_square_button:       | Aliases have `OS_SubstituteArgs` to replace `%` sequences. |
| :black_square_button:      | :black_square_button:       | Look at the module table for all commands (non-FS commands) |
| :black_square_button:      | :black_square_button:       | Look at the module table for the FS commands of the current FS |
| :black_square_button:      | :black_square_button:       | Look at the module table for the FS commands of the secondary FS |
| :white_check_mark:      | :black_square_button:       | Issue `Service_UKCommand` |
| :black_square_button:      | :black_square_button:       | `FSControl_RUN` to execute an actual command |
| :black_square_button:      | :black_square_button:       | Report error for unknown command |
| :black_square_button:      | :black_square_button:       | Handle module init/final to cache/uncache commands |
| :black_square_button:      | :black_square_button:       | Handle preferred instance to change cache of commands |


### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModuleStatus` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `CliV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_SyntaxError` |
| :black_square_button:      | :black_square_button:       | `Service_UKCommand` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


