# Module: WindowManager (Templates)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Wimp:Templates | ROM modules | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-templates) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_WindowManager_Templates](https://ro64status.riscos.online/Module_WindowManager_Templates-01-9b4481af5580efaa.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
| 100.00% | 100.00% | 100.00% |


## Summary

The WindowManager can load template files. The operations to open, close, load templates into window blocks and read details about them are not specific to the WindowManager itself. They can be implemented without any reference to the rest of the WindowManager.

This subcomponent implements that functionality independant of any other Wimp functions. This means that it can be provided well in advance of the rest of the system.

The expectation is that there will be both command line versions of the implementation that can be used for testing, and a fake module which implements the equivalent of the WindowManager SWI calls. This should mean that the subsequent integration to create the WindowManager itself just has to hook the defined SWIs into the existing module.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)


---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Open/Close template file |
| :white_check_mark:      | :white_check_mark:       | Handle wildcards for templates |
| :white_check_mark:      | :white_check_mark:       | Read template from template file |
| :white_check_mark:      | :white_check_mark:       | Size template from template file |
| :white_check_mark:      | :white_check_mark:       | Enumerate templates |
| :white_check_mark:      | :white_check_mark:       | Read non-template data from template file |
| :white_check_mark:      | :white_check_mark:       | Handle indirected text |
| :white_check_mark:      | :white_check_mark:       | Handle fonts |

### Commands

*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Implementation of `Wimp_OpenTemplate` interface in fake module |
| :white_check_mark:      | :white_check_mark:       | Implementation of `Wimp_CloseTemplate` interface in fake module |
| :white_check_mark:      | :white_check_mark:       | Implementation of `Wimp_LoadTemplate` interface in fake module |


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


*None*


