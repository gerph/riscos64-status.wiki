# Module: FileCore

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FileCore | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FileCore](https://ro64status.riscos.online/Module_FileCore-01-544ac9bc2bb389b9.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

FileCore is RISC OS's core disc-format and block-filesystem engine. It manages FileCore-format maps, directories, allocation, mounting, formatting, sector I/O/cache and disc records while delegating actual media operations to ADFS/SCSIFS-compatible drivers.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/filecorenew.html)


## Relationships

![Diagram from Module_FileCore](https://ro64status.riscos.online/Module_FileCore-02-68ba6c92c8567117.png)

![Diagram from Module_FileCore](https://ro64status.riscos.online/Module_FileCore-03-ba44670b423e3d18.png)


## Discovered features


* Has background processing
* Has disc access
* Has nvram state
* Has services
* Has services fast
* Has swis
* Uses console input
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Disc layouts |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Backup` |
| :black_square_button:      | :black_square_button:       | `*Bye` |
| :black_square_button:      | :black_square_button:       | `*CheckMap` |
| :black_square_button:      | :black_square_button:       | `*Compact` |
| :black_square_button:      | :black_square_button:       | `*Defect` |
| :black_square_button:      | :black_square_button:       | `*Dismount` |
| :black_square_button:      | :black_square_button:       | `*Drive` |
| :black_square_button:      | :black_square_button:       | `*Free` |
| :black_square_button:      | :black_square_button:       | `*Map` |
| :black_square_button:      | :black_square_button:       | `*Mount` |
| :black_square_button:      | :black_square_button:       | `*NameDisc` |
| :black_square_button:      | :black_square_button:       | `*NameDisk` |
| :black_square_button:      | :black_square_button:       | `*Verify` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `FileCore_DiscOp` (&40540) |
| :black_square_button:      | :black_square_button:       | `FileCore_Create` (&40541) |
| :black_square_button:      | :black_square_button:       | `FileCore_Drives` (&40542) |
| :black_square_button:      | :black_square_button:       | `FileCore_FreeSpace` (&40543) |
| :black_square_button:      | :black_square_button:       | `FileCore_FloppyStructure` (&40544) |
| :black_square_button:      | :black_square_button:       | `FileCore_DescribeDisc` (&40545) |
| :black_square_button:      | :black_square_button:       | `FileCore_DiscardReadSectorsCache` (&40546) |
| :black_square_button:      | :black_square_button:       | `FileCore_DiscFormat` (&40547) |
| :black_square_button:      | :black_square_button:       | `FileCore_LayoutStructure` (&40548) |
| :black_square_button:      | :black_square_button:       | `FileCore_MiscOp` (&40549) |
| :black_square_button:      | :black_square_button:       | `FileCore_SectorOp` (&4054A) |
| :black_square_button:      | :black_square_button:       | `FileCore_FreeSpace64` (&4054B) |
| :black_square_button:      | :black_square_button:       | `FileCore_DiscOp64` (&4054C) |
| :black_square_button:      | :black_square_button:       | `FileCore_Features` (&4054D) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ClaimFIQ` |
| :black_square_button:      | :black_square_button:       | `Service_DisplayFormatHelp` |
| :black_square_button:      | :black_square_button:       | `Service_EnumerateFormats` |
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
| :black_square_button:      | :black_square_button:       | `Service_IdentifyDisc` |
| :black_square_button:      | :black_square_button:       | `Service_IdentifyFormat` |
| :black_square_button:      | :black_square_button:       | `Service_Memory` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `TickerV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `Service_ClaimFIQ` |
| :black_square_button:      | :black_square_button:       | `Service_ReleaseFIQ` |


### Vectors


*None*


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |


### Modules


* `FileCore`
* `FSLock`
* `MessageTrans`
* `Territory`
* `Wimp`


