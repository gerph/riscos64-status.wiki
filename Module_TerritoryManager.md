# Module: TerritoryManager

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
    title TerritoryManager development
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
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section Phase #2
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y

    section Phase #4
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

```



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


