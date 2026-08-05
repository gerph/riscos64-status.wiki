# Module: DragAnObject

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DragAnObject | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_DragAnObject](https://ro64status.riscos.online/Module_DragAnObject-01-f30f0a471af01e6b.png)



### Completeness

| SWIs | TOTAL |
| --- | --- |
|   0.00% |   0.00% |


## Summary

DragAnObj supplies standard desktop drag feedback for arbitrary objects, allowing a Wimp client to present and move a dragged object consistently.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/draganobject.html)


## Relationships

![Diagram from Module_DragAnObject](https://ro64status.riscos.online/Module_DragAnObject-02-e4bb7884436dba57.png)

![Diagram from Module_DragAnObject](https://ro64status.riscos.online/Module_DragAnObject-03-ba44670b423e3d18.png)


## Discovered features


* Has swis
* Uses graphics output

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
| :black_square_button:      | :black_square_button:       | `DragAnObject_Start` (&49C40) |
| :black_square_button:      | :black_square_button:       | `DragAnObject_Stop` (&49C41) |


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


* `DragASprite`


