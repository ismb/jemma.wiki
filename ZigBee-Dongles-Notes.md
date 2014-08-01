# Available ZigBee dongles analysis

This table, initiated by [Fabio](https://github.com/Tinwor), collects notes about specific HW dongles to be considered for support in JEMMA.

| ZigBee Dongle        | Open Source           | Java API  | Average Price | Tested in Lab by JEMMA developers |Support Implemented in JEMMA| Is module
| -------------  |:------------:|    -----:|  -----:| -----:| -----:| -----:|
|FlexKey | No| Default dongle | ~80$ | ![Yes](https://github.com/Tinwor/JemmaToolchian/blob/master/Immagini/passed.ico)| ![Yes](https://github.com/Tinwor/JemmaToolchian/blob/master/Immagini/passed.ico) | No
| XBee series 1 802.15.4 (**)    | Only firmware| [implemented](https://code.google.com/p/xbee-api/) | ? | ![Yes](https://github.com/Tinwor/JemmaToolchian/blob/master/Immagini/passed.ico) | No|Yes
| XBee-Pro series 1 802.15.4  (**)    | Only firmware|   [implemented](https://code.google.com/p/xbee-api/) | ~40$ |![Yes](https://github.com/Tinwor/JemmaToolchian/blob/master/Immagini/passed.ico)  |No|Yes
|ZB series 2 (**)  | Only firmware      |    [implemented](https://code.google.com/p/xbee-api/) | ~40$|![Yes](https://github.com/Tinwor/JemmaToolchian/blob/master/Immagini/passed.ico) |No|Yes
|ZigBee Pro series 2 (**) | Only firmware | [implemented](https://code.google.com/p/xbee-api/)| ~42$|![Yes](https://github.com/Tinwor/JemmaToolchian/blob/master/Immagini/passed.ico) |No|Yes
|EZ430-RF2480|No|[Implemented](http://zb4osgi.aaloa.org/redmine/)|~120$(kit bundle)|No|No|No
|CC2531 USB|No|[Implemented](http://zb4osgi.aaloa.org/redmine/)| ~50$|No|No|no|  
|Z-101 ZigBee USB Dongle(*)||| |No |No |No |
|ANY2400 DONGLE(*)||||No |No |No |
|~~EMB-Z2531PA-USB~~|No|Not implemented| ? |No |No |No 

Follow [this](https://code.google.com/p/xbee-api/wiki/XBeeConfiguration) guide to configurate properly XBee modules.

Using [ZB4O](http://zb4osgi.aaloa.org/redmine/)  should be available also these devices:
 - Any device compliant with the CC2480 [Interface Specification](http://www.ti.com/lit/er/swra175a/swra175a.pdf)
 - Any device compliant with the CC2530 [Interface Specification](http://www.ti.com/product/cc2520)





*Waiting more information from the producer   
**For running these dongles with Jemma it's necessary have a 32bit Java distribution