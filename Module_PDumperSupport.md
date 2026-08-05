# Module: PDumperSupport


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| PDumperSupport | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_PDumperSupport](https://ro64status.riscos.online/Module_PDumperSupport-01-a6ec4f7cdc5cce8c.png)



### Completeness

| SWIs | Uses Services | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Relationships

![Diagram from Module_PDumperSupport](https://ro64status.riscos.online/Module_PDumperSupport-02-63e60a96492f38ef.png)

![Diagram from Module_PDumperSupport](https://ro64status.riscos.online/Module_PDumperSupport-03-ba44670b423e3d18.png)


## Discovered features


* Has file access
* Has services
* Has services fast
* Has swis
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `PDumper_Info` (&41B00) |
| :black_square_button:      | :black_square_button:       | `PDumper_Claim` (&41B01) |
| :black_square_button:      | :black_square_button:       | `PDumper_Free` (&41B02) |
| :black_square_button:      | :black_square_button:       | `PDumper_Find` (&41B03) |
| :black_square_button:      | :black_square_button:       | `PDumper_StartJob` (&41B04) |
| :black_square_button:      | :black_square_button:       | `PDumper_TidyJob` (&41B05) |
| :black_square_button:      | :black_square_button:       | `PDumper_SetColour` (&41B06) |
| :black_square_button:      | :black_square_button:       | `PDumper_PrepareStrip` (&41B07) |
| :black_square_button:      | :black_square_button:       | `PDumper_LookupError` (&41B08) |
| :black_square_button:      | :black_square_button:       | `PDumper_CopyFilename` (&41B09) |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_PDriverGetMessages` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `MessageTrans`
* `PDriver`
* `PDumper`


