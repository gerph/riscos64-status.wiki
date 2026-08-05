# Module: ADFS

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ADFS | ROM modules | Functional |  | macpato82 | [GitHub](https://github.com/macpato82/ADFS) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

ADFS is the Acorn Disc Filing System hardware/filesystem driver. It exposes FileCore-compatible low-level disc operations for floppy and IDE/ATA hard drives, mediates controller-specific operations (including podule IDE), and is the principal physical-disc backend used by FileCore.



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/adfsnew.html)


## Relationships

![Diagram from Module_ADFS](https://ro64status.riscos.online/Module_ADFS-01-914c94e178b1128f.png)

![Diagram from Module_ADFS](https://ro64status.riscos.online/Module_ADFS-02-ba44670b423e3d18.png)


## Discovered features


* Has argument parsing
* Has background processing
* Has disc access
* Has dynamic code
* Has nvram state
* Has services
* Has services fast
* Has swis
* Is hardware specific
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Filecore filesystem |
| :black_square_button:      | :black_square_button:       | Hardware driver |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*ADFS` |
| :black_square_button:      | :black_square_button:       | `*Configure ADFSDirCache` |
| :black_square_button:      | :black_square_button:       | `*Configure ADFSbuffers` |
| :black_square_button:      | :black_square_button:       | `*Configure Drive` |
| :black_square_button:      | :black_square_button:       | `*Configure Floppies` |
| :black_square_button:      | :black_square_button:       | `*Configure IDEDiscs` |
| :black_square_button:      | :black_square_button:       | `*Configure Step` |
| :black_square_button:      | :black_square_button:       | `*Format` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ADFS_DiscOp` (&40240) |
| :black_square_button:      | :black_square_button:       | `ADFS_HDC` (&40241) |
| :black_square_button:      | :black_square_button:       | `ADFS_Drives` (&40242) |
| :black_square_button:      | :black_square_button:       | `ADFS_FreeSpace` (&40243) |
| :black_square_button:      | :black_square_button:       | `ADFS_Retries` (&40244) |
| :black_square_button:      | :black_square_button:       | `ADFS_DescribeDisc` (&40245) |
| :black_square_button:      | :black_square_button:       | `ADFS_VetFormat` (&40246) |
| :black_square_button:      | :black_square_button:       | `ADFS_FlpProcessDCB` (&40247) |
| :black_square_button:      | :black_square_button:       | `ADFS_ControllerType` (&40248) |
| :black_square_button:      | :black_square_button:       | `ADFS_PowerControl` (&40249) |
| :black_square_button:      | :black_square_button:       | `ADFS_SetIDEController` (&4024A) |
| :black_square_button:      | :black_square_button:       | `ADFS_IDEUserOp` (&4024B) |
| :black_square_button:      | :black_square_button:       | `ADFS_MiscOp` (&4024C) |
| :black_square_button:      | :black_square_button:       | `ADFS_SectorDiscOp` (&4024D) |
| :black_square_button:      | :black_square_button:       | `ADFS_14` (&4024E) |
| :black_square_button:      | :black_square_button:       | `ADFS_15` (&4024F) |
| :black_square_button:      | :black_square_button:       | `ADFS_ECCSAndRetries` (&40250) |
| :black_square_button:      | :black_square_button:       | `ADFS_LockIDE` (&40251) |
| :black_square_button:      | :black_square_button:       | `ADFS_FreeSpace64` (&40252) |
| :black_square_button:      | :black_square_button:       | `ADFS_19` (&40253) |
| :black_square_button:      | :black_square_button:       | `ADFS_DiscOp64` (&40254) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ADFSPoduleIDEDying` |
| :black_square_button:      | :black_square_button:       | `Service_Portable` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `IrqV` |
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
| :black_square_button:      | :black_square_button:       | `Service_ADFSPoduleIDE` |
| :black_square_button:      | :black_square_button:       | `Service_ClaimFIQ` |
| :black_square_button:      | :black_square_button:       | `Service_DisplayFormatHelp` |
| :black_square_button:      | :black_square_button:       | `Service_IdentifyFormat` |
| :black_square_button:      | :black_square_button:       | `Service_ReleaseFIQ` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ADFS`
* `FileCore`
* `MessageTrans`
* `Portable`


