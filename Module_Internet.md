# Module: Internet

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
    title Internet development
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

    section Phase #4
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Commands | SWIs | Services | Vectors | Uses Services | Uses Events | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/internet.html)

## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses econet
* Uses logging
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
| :white_check_mark:      | :black_square_button:       | `*InetGateway` |
| :white_check_mark:      | :black_square_button:       | `*InetInfo` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Socket_Creat` (&41200) |
| :white_check_mark:      | :black_square_button:       | `Socket_Bind` (&41201) |
| :white_check_mark:      | :black_square_button:       | `Socket_Listen` (&41202) |
| :white_check_mark:      | :black_square_button:       | `Socket_Accept` (&41203) |
| :white_check_mark:      | :black_square_button:       | `Socket_Connect` (&41204) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recv` (&41205) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recvfrom` (&41206) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recvmsg` (&41207) |
| :white_check_mark:      | :black_square_button:       | `Socket_Send` (&41208) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sendto` (&41209) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sendmsg` (&4120A) |
| :white_check_mark:      | :black_square_button:       | `Socket_Shutdown` (&4120B) |
| :white_check_mark:      | :black_square_button:       | `Socket_Setsockopt` (&4120C) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getsockopt` (&4120D) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getpeername` (&4120E) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getsockname` (&4120F) |
| :white_check_mark:      | :black_square_button:       | `Socket_Close` (&41210) |
| :white_check_mark:      | :black_square_button:       | `Socket_Select` (&41211) |
| :white_check_mark:      | :black_square_button:       | `Socket_Ioctl` (&41212) |
| :white_check_mark:      | :black_square_button:       | `Socket_Read` (&41213) |
| :white_check_mark:      | :black_square_button:       | `Socket_Write` (&41214) |
| :white_check_mark:      | :black_square_button:       | `Socket_Stat` (&41215) |
| :white_check_mark:      | :black_square_button:       | `Socket_Readv` (&41216) |
| :white_check_mark:      | :black_square_button:       | `Socket_Writev` (&41217) |
| :white_check_mark:      | :black_square_button:       | `Socket_Gettsize` (&41218) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sendtosm` (&41219) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sysctl` (&4121A) |
| :white_check_mark:      | :black_square_button:       | `Socket_Accept_1` (&4121B) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recvfrom_1` (&4121C) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recvmsg_1` (&4121D) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sendmsg_1` (&4121E) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getpeername_1` (&4121F) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getsockname_1` (&41220) |
| :white_check_mark:      | :black_square_button:       | `Socket_InternalLookup` (&41221) |
| :white_check_mark:      | :black_square_button:       | `Socket_Version` (&41222) |
| :white_check_mark:      | :black_square_button:       | `Socket_Filter` (&41223) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIDriverStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_InetServices` |
| :white_check_mark:      | :black_square_button:       | `Service_MbufManagerStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_MessageFileClosed` |
| :white_check_mark:      | :black_square_button:       | `Service_PreReset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_EnumerateNetworkDrivers` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |


### Vectors


*None*


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |
| :white_check_mark:      | :black_square_button:       | `Event_Internet` |


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |


### Modules


* `Econet`
* `InetServices`
* `Mbuf`
* `MessageTrans`
* `Resolver`
* `SharedCLibrary`
* `SysLog`
* `TaskWindow`


