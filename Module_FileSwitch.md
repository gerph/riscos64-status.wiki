# Module: FileSwitch

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FileSwitch | ROM modules | Stub | Stub | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FileSwitch](https://ro64status.riscos.online/Module_FileSwitch-01-d5df3228d9329a5c.png)



### Completeness

| Functionality | Commands | Services | Vectors | Uses Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|   1.19% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.80% |


## Summary

FileSwitch is the generic pathname/file-handle layer of RISC OS. It implements the OS_Find, OS_File, OS_GBPB, OS_Args and OS_FSControl family, canonicalises paths, tracks open streams/current directories and dispatches operations to the active filing system (for example FileCore, NetFS or ResourceFS).


## Documentation

* URL: [PRM](http://www.riscos.com/support/developers/prm/fileswitch.html)
* URL: [PRM](http://www.riscos.com/support/developers/prm/fileswitchnew.html)


## Relationships

![Diagram from Module_FileSwitch](https://ro64status.riscos.online/Module_FileSwitch-02-b3b071dda66b1309.png)

![Diagram from Module_FileSwitch](https://ro64status.riscos.online/Module_FileSwitch-03-ba44670b423e3d18.png)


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
| :white_check_mark:      | :black_square_button:       | FS: Object information |
| :black_square_button:      | :black_square_button:       | FS: `*Info`/`*Ex`/`*LEx` dispatch |
| :black_square_button:      | :black_square_button:       | FS: `*FileInfo` dispatch |
| :white_check_mark:      | :black_square_button:       | FS: `*Cat`/`*LCat` dispatch |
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
| :black_square_button:      | :black_square_button:       | Public: Rename |
| :black_square_button:      | :black_square_button:       | Public: Rename across filesystems faulted |
| :black_square_button:      | :black_square_button:       | FS: Rename files |
| :black_square_button:      | :black_square_button:       | Public: Read/Set boot options |
| :black_square_button:      | :black_square_button:       | Public: Boot from filesystem |
| :black_square_button:      | :black_square_button:       | Public: Free space calls |
| :black_square_button:      | :black_square_button:       | FS: Free space calls |
| :black_square_button:      | :black_square_button:       | Public: Readonly filesystems |
| :black_square_button:      | :black_square_button:       | Public: Interactive filesystems |
| :arrow_forward:      | :arrow_forward:       | Public: Wipe files |
| :arrow_forward:      | :arrow_forward:       | Public: Count files |
| :arrow_forward:      | :arrow_forward:       | Public: Copy files |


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


