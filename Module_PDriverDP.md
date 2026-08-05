# Module: PDriverDP


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| PDriverDP | ROM modules | Prototype |  | Piers Wombwell |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_PDriverDP](https://ro64status.riscos.online/Module_PDriverDP-01-8f13a7bac4fd1e1e.png)



### Completeness

| Functionality | Services | Vectors | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Relationships

![Diagram from Module_PDriverDP](https://ro64status.riscos.online/Module_PDriverDP-02-9c9b7e75573e584d.png)

![Diagram from Module_PDriverDP](https://ro64status.riscos.online/Module_PDriverDP-03-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has services
* Has services fast
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Graphics extension |
| :black_square_button:      | :black_square_button:       | Printer driver |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_PDriverGetMessages` |
| :black_square_button:      | :black_square_button:       | `Service_PDriverStarting` |
| :black_square_button:      | :black_square_button:       | `Service_WimpReportError` |

Service_PDumperStarting

### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `WrchV` |
| :black_square_button:      | :black_square_button:       | `ByteV` |
| :black_square_button:      | :black_square_button:       | `SpriteV` |
| :black_square_button:      | :black_square_button:       | `DrawV` |
| :black_square_button:      | :black_square_button:       | `ColourV` |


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
| :black_square_button:      | :black_square_button:       | `Service_PDumperStarting` |
| :black_square_button:      | :black_square_button:       | `Service_PDumperDying` |
| :black_square_button:      | :black_square_button:       | `Service_Print` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `PaletteV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `Draw`
* `Font`
* `JPEG`
* `MessageTrans`
* `PDriver`
* `PDumper`
* `Wimp`


