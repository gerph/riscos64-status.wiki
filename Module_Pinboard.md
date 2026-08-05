# Module: Pinboard

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Pinboard | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Pinboard](https://ro64status.riscos.online/Module_Pinboard-01-db5f64e7d8ab6c4e.png)



### Completeness

| Functionality | Commands | Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

Pinboard is the desktop-background and pinned-object application. It starts after Wimp and Filer, owns the backdrop/desktop icons and responds to memory/resource changes so the persistent desktop presentation can be rebuilt.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/pinboard.html)


## Relationships

![Diagram from Module_Pinboard](https://ro64status.riscos.online/Module_Pinboard-02-2578d6169fd6d4c5.png)

![Diagram from Module_Pinboard](https://ro64status.riscos.online/Module_Pinboard-03-ba44670b423e3d18.png)


## Discovered features


* Has argument parsing
* Has file access
* Has nvram state
* Has services
* Has services fast
* Is desktop application
* Sets variables
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Default desktop application |
| :black_square_button:      | :black_square_button:       | Desktop filer icon |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*AddTinyDir` |
| :black_square_button:      | :black_square_button:       | `*BackDrop` |
| :black_square_button:      | :black_square_button:       | `*Desktop_Pinboard` |
| :black_square_button:      | :black_square_button:       | `*Pin` |
| :black_square_button:      | :black_square_button:       | `*Pinboard` |
| :black_square_button:      | :black_square_button:       | `*PinboardOptions` |
| :black_square_button:      | :black_square_button:       | `*RemoveTinyDir` |
| :black_square_button:      | :black_square_button:       | `*XPin` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Memory` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartFiler` |
| :black_square_button:      | :black_square_button:       | `Service_StartWimp` |
| :black_square_button:      | :black_square_button:       | `Service_StartedWimp` |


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


* `ColourTrans`
* `DragASprite`
* `FilerAction`
* `Font`
* `Hourglass`
* `ImageFileRender`
* `MessageTrans`
* `TaskManager`
* `Territory`
* `Wimp`


