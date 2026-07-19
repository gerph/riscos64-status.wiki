# Module: TerritoryManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| TerritoryManager | ROM modules | Functional | Functional | macpato82 | [GitHub](https://github.com/macpato82/TerritoryManager/) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_TerritoryManager](https://ro64status.riscos.online/Module_TerritoryManager-01-3df244be9843b0e2.png)



### Completeness

| Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/territory.html)

## Discovered features


* Has directory access
* Has nvram state
* Has services
* Has services fast
* Has swis
* Sets variables
* Uses console output
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Configure DST` |
| :black_square_button:      | :black_square_button:       | `*Configure NODST` |
| :black_square_button:      | :black_square_button:       | `*Configure Territory` |
| :black_square_button:      | :black_square_button:       | `*Configure TimeZone` |
| :black_square_button:      | :black_square_button:       | `*Territories` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Territory_Number` (&43040) |
| :black_square_button:      | :black_square_button:       | `Territory_Register` (&43041) |
| :black_square_button:      | :black_square_button:       | `Territory_Deregister` (&43042) |
| :black_square_button:      | :black_square_button:       | `Territory_NumberToName` (&43043) |
| :black_square_button:      | :black_square_button:       | `Territory_Exists` (&43044) |
| :black_square_button:      | :black_square_button:       | `Territory_AlphabetNumberToName` (&43045) |
| :black_square_button:      | :black_square_button:       | `Territory_SelectAlphabet` (&43046) |
| :black_square_button:      | :black_square_button:       | `Territory_SetTime` (&43047) |
| :black_square_button:      | :black_square_button:       | `Territory_ReadCurrentTimeZone` (&43048) |
| :black_square_button:      | :black_square_button:       | `Territory_ConvertTimeToUTCOrdinals` (&43049) |
| :black_square_button:      | :black_square_button:       | `Territory_ReadTimeZones` (&4304A) |
| :black_square_button:      | :black_square_button:       | `Territory_ConvertDateAndTime` (&4304B) |
| :black_square_button:      | :black_square_button:       | `Territory_ConvertStandardDateAndTime` (&4304C) |
| :black_square_button:      | :black_square_button:       | `Territory_ConvertStandardDate` (&4304D) |
| :black_square_button:      | :black_square_button:       | `Territory_ConvertStandardTime` (&4304E) |
| :black_square_button:      | :black_square_button:       | `Territory_ConvertTimeToOrdinals` (&4304F) |
| :black_square_button:      | :black_square_button:       | `Territory_ConvertTimeStringToOrdinals` (&43050) |
| :black_square_button:      | :black_square_button:       | `Territory_ConvertOrdinalsToTime` (&43051) |
| :black_square_button:      | :black_square_button:       | `Territory_Alphabet` (&43052) |
| :black_square_button:      | :black_square_button:       | `Territory_AlphabetIdentifier` (&43053) |
| :black_square_button:      | :black_square_button:       | `Territory_SelectKeyboardHandler` (&43054) |
| :black_square_button:      | :black_square_button:       | `Territory_WriteDirection` (&43055) |
| :black_square_button:      | :black_square_button:       | `Territory_CharacterPropertyTable` (&43056) |
| :black_square_button:      | :black_square_button:       | `Territory_LowerCaseTable` (&43057) |
| :black_square_button:      | :black_square_button:       | `Territory_UpperCaseTable` (&43058) |
| :black_square_button:      | :black_square_button:       | `Territory_ControlTable` (&43059) |
| :black_square_button:      | :black_square_button:       | `Territory_PlainTable` (&4305A) |
| :black_square_button:      | :black_square_button:       | `Territory_ValueTable` (&4305B) |
| :black_square_button:      | :black_square_button:       | `Territory_RepresentationTable` (&4305C) |
| :black_square_button:      | :black_square_button:       | `Territory_Collate` (&4305D) |
| :black_square_button:      | :black_square_button:       | `Territory_ReadSymbols` (&4305E) |
| :black_square_button:      | :black_square_button:       | `Territory_ReadCalendarInformation` (&4305F) |
| :black_square_button:      | :black_square_button:       | `Territory_NameToNumber` (&43060) |
| :black_square_button:      | :black_square_button:       | `Territory_TransformString` (&43061) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved1` (&43062) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved2` (&43063) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved3` (&43064) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved4` (&43065) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved5` (&43066) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved6` (&43067) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved7` (&43068) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved8` (&43069) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved9` (&4306A) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved10` (&4306B) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved11` (&4306C) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved12` (&4306D) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved13` (&4306E) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved14` (&4306F) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved15` (&43070) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved16` (&43071) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved17` (&43072) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved18` (&43073) |
| :black_square_button:      | :black_square_button:       | `Territory_Reserved19` (&43074) |
| :black_square_button:      | :black_square_button:       | `Territory_ConvertTextToString` (&43075) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_PostInit` |
| :black_square_button:      | :black_square_button:       | `Service_UKConfig` |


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
| :black_square_button:      | :black_square_button:       | `Service_International` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryManagerLoaded` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ADFS`
* `ColourTrans`
* `MessageTrans`
* `Squash`
* `Territory`
* `Wimp`


