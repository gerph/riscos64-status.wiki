# Module: FileSwitch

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
    title FileSwitch development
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

```



### Completeness

| Functionality | Commands | Services | Vectors | Uses Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

* URL: [PRM](http://www.riscos.com/support/developers/prm/fileswitch.html)
* URL: [PRM](http://www.riscos.com/support/developers/prm/fileswitchnew.html)

## Discovered features


* Has application environment
* Has directory access
* Has dynamic code
* Has file access
* Has nvram state
* Has services
* Has services fast
* Sets variables
* Uses console input
* Uses console output
* Uses dynamic area
* Uses heap dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Canonicalisation for `&`, `%`, `\` |
| :black_square_button:      | :black_square_button:       | Path variable expansion |
| :black_square_button:      | :black_square_button:       | Path variable expansion with `$` root |
| :black_square_button:      | :black_square_button:       | `File$Path` file access |
| :black_square_button:      | :black_square_button:       | Run calls for absolute |
| :black_square_button:      | :black_square_button:       | Run calls for absolute checks AIF header|
| :black_square_button:      | :black_square_button:       | Run calls for absolute: Compression services |
| :black_square_button:      | :black_square_button:       | Run calls for utility |
| :black_square_button:      | :black_square_button:       | Run calls for untyped |
| :black_square_button:      | :black_square_button:       | Run calls for typed files |
| :black_square_button:      | :black_square_button:       | Service announcements |
| :black_square_button:      | :black_square_button:       | FS registration |
| :black_square_button:      | :black_square_button:       | FS deregistration |
| :black_square_button:      | :black_square_button:       | Public: Directory enumeration |
| :black_square_button:      | :black_square_button:       | Public: Directory enumeration with wildcards |
| :black_square_button:      | :black_square_button:       | FS: Directory enumeration |
| :black_square_button:      | :black_square_button:       | Public: Object information |
| :black_square_button:      | :black_square_button:       | Public: `*Info` date format from `Sys$DateFormat` |
| :black_square_button:      | :black_square_button:       | Public: `*Cat` field width variable |
| :black_square_button:      | :black_square_button:       | FS: Object information |
| :black_square_button:      | :black_square_button:       | FS: `*Info`/`*Ex`/`*LEx` dispatch |
| :black_square_button:      | :black_square_button:       | FS: `*FileInfo` dispatch |
| :black_square_button:      | :black_square_button:       | FS: `*Cat`/`*LCat` dispatch |
| :black_square_button:      | :black_square_button:       | FS: `*Cat`/`*LCat` dispatch |
| :black_square_button:      | :black_square_button:       | Public: Open/close streams |
| :black_square_button:      | :black_square_button:       | Public: Open directories |
| :black_square_button:      | :black_square_button:       | Public: Open faulted for already open for write |
| :black_square_button:      | :black_square_button:       | Public: Read byte/bytes |
| :black_square_button:      | :black_square_button:       | Public: Write byte/bytes |
| :black_square_button:      | :black_square_button:       | Public: Read/Set pointer |
| :black_square_button:      | :black_square_button:       | Public: Read/Set extent |
| :black_square_button:      | :black_square_button:       | Public: EOF check |
| :black_square_button:      | :black_square_button:       | Public: SCB returned |
| :black_square_button:      | :black_square_button:       | Public: Honour access on open files |
| :black_square_button:      | :black_square_button:       | Public: Flush data |
| :black_square_button:      | :black_square_button:       | Public: Upcalls on stream operations |
| :black_square_button:      | :black_square_button:       | Public: Stream handle enumeration |
| :black_square_button:      | :black_square_button:       | FS: Open/close streams |
| :black_square_button:      | :black_square_button:       | FS: Read bytes buffered |
| :black_square_button:      | :black_square_button:       | FS: Write bytes buffered |
| :black_square_button:      | :black_square_button:       | FS: Read byte unbuffered |
| :black_square_button:      | :black_square_button:       | FS: Write byte unbuffered |
| :black_square_button:      | :black_square_button:       | FS: Read bytes unbuffered |
| :black_square_button:      | :black_square_button:       | FS: Write bytes unbuffered |
| :black_square_button:      | :black_square_button:       | FS: Read/Set pointer buffered |
| :black_square_button:      | :black_square_button:       | FS: Read/Set pointer unbuffered |
| :black_square_button:      | :black_square_button:       | FS: Read/Set extent buffered |
| :black_square_button:      | :black_square_button:       | FS: Read/Set extent unbuffered |
| :black_square_button:      | :black_square_button:       | FS: Flush data |
| :black_square_button:      | :black_square_button:       | Public: Apply access attributes to file operations |
| :black_square_button:      | :black_square_button:       | FS: Set file load/exec/attributes |
| :black_square_button:      | :black_square_button:       | Public: Create file |
| :black_square_button:      | :black_square_button:       | Public: Create directory |
| :black_square_button:      | :black_square_button:       | Public: Delete file |
| :black_square_button:      | :black_square_button:       | Public: Delete file faulted for open files|
| :black_square_button:      | :black_square_button:       | FS: Create file |
| :black_square_button:      | :black_square_button:       | FS: Create directory |
| :black_square_button:      | :black_square_button:       | FS: Delete file |
| :black_square_button:      | :black_square_button:       | FS: Upcalls on file operations |
| :black_square_button:      | :black_square_button:       | Public: Load file to memory |
| :black_square_button:      | :black_square_button:       | FS: Load file to memory |
| :black_square_button:      | :black_square_button:       | FS: Load file to memory via open/read/close |
| :black_square_button:      | :black_square_button:       | Public: Load file to memory synchronisation flag |
| :black_square_button:      | :black_square_button:       | Public: Load file to memory for generic code |
| :black_square_button:      | :black_square_button:       | Public: Load file with LoadType |
| :black_square_button:      | :black_square_button:       | Public: Load file with LoadType |
| :black_square_button:      | :black_square_button:       | Public: Save file from memory |
| :black_square_button:      | :black_square_button:       | Public: Save file from memory with filetype |
| :black_square_button:      | :black_square_button:       | FS: Save file from memory |
| :black_square_button:      | :black_square_button:       | FS: Save file from memory via open/write/close |
| :black_square_button:      | :black_square_button:       | Public: Change CSD/Lib/URD |
| :black_square_button:      | :black_square_button:       | Public: Change CSD/Lib/URD sets variables |
| :black_square_button:      | :black_square_button:       | Public: System variables updated on context changes |
| :black_square_button:      | :black_square_button:       | Public: Rename across filesystems faulted |
| :black_square_button:      | :black_square_button:       | FS: Rename files |
| :black_square_button:      | :black_square_button:       | Public: Read/Set boot options |
| :black_square_button:      | :black_square_button:       | Public: Boot from filesystem |
| :black_square_button:      | :black_square_button:       | Public: Free space calls |
| :black_square_button:      | :black_square_button:       | FS: Free space calls |
| :black_square_button:      | :black_square_button:       | Public: Readonly filesystems |
| :black_square_button:      | :black_square_button:       | Public: Interactive filesystems |
| :black_square_button:      | :black_square_button:       | Public: Null length filenames |

... and all the image FS extensions

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Back` |
| :black_square_button:      | :black_square_button:       | `*CDir` |
| :black_square_button:      | :black_square_button:       | `*Cat` |
| :black_square_button:      | :black_square_button:       | `*Configure FileSystem` |
| :black_square_button:      | :black_square_button:       | `*Configure Truncate` |
| :black_square_button:      | :black_square_button:       | `*Copy` |
| :black_square_button:      | :black_square_button:       | `*Count` |
| :black_square_button:      | :black_square_button:       | `*Dir` |
| :black_square_button:      | :black_square_button:       | `*EnumDir` |
| :black_square_button:      | :black_square_button:       | `*Ex` |
| :black_square_button:      | :black_square_button:       | `*FileInfo` |
| :black_square_button:      | :black_square_button:       | `*Info` |
| :black_square_button:      | :black_square_button:       | `*LCat` |
| :black_square_button:      | :black_square_button:       | `*LEx` |
| :black_square_button:      | :black_square_button:       | `*Lib` |
| :black_square_button:      | :black_square_button:       | `*NoDir` |
| :black_square_button:      | :black_square_button:       | `*NoLib` |
| :black_square_button:      | :black_square_button:       | `*NoURD` |
| :black_square_button:      | :black_square_button:       | `*Rename` |
| :black_square_button:      | :black_square_button:       | `*Run` |
| :black_square_button:      | :black_square_button:       | `*SetType` |
| :black_square_button:      | :black_square_button:       | `*Shut` |
| :black_square_button:      | :black_square_button:       | `*ShutDown` |
| :black_square_button:      | :black_square_button:       | `*Stamp` |
| :black_square_button:      | :black_square_button:       | `*URD` |
| :black_square_button:      | :black_square_button:       | `*Up` |
| :black_square_button:      | :black_square_button:       | `*Wipe` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_CloseFile` |
| :black_square_button:      | :black_square_button:       | `Service_DiscDismounted` |
| :black_square_button:      | :black_square_button:       | `Service_Memory` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartUpFS` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `UpCallV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_CloseFile` |
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
| :black_square_button:      | :black_square_button:       | `Service_LookupFileType` |
| :black_square_button:      | :black_square_button:       | `Service_NewApplication` |


### Vectors


*None*


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_ModifyingFile` |
| :black_square_button:      | :black_square_button:       | `UpCall_NewApplication` |


### Modules


* `MessageTrans`
* `Territory`
* `Wimp`


