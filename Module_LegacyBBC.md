# Module: LegacyBBC


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| LegacyBBC | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_LegacyBBC](https://ro64status.riscos.online/Module_LegacyBBC-01-5c5de3bdde570345.png)



### Completeness

| Functionality | Services | Vectors | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Relationships

![Diagram from Module_LegacyBBC](https://ro64status.riscos.online/Module_LegacyBBC-02-4048c8ef717a851f.png)

![Diagram from Module_LegacyBBC](https://ro64status.riscos.online/Module_LegacyBBC-03-ba44670b423e3d18.png)


## Discovered features


* Has file access
* Has kernel collusion
* Has serial access
* Has services
* Has services fast
* Has sound output
* Uses console input
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Cli extension |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_UKCommand` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ByteV` |
| :black_square_button:      | :black_square_button:       | `WordV` |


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


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `CNPV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `Sound`


