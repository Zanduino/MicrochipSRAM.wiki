[Microchip](http://www.microchip.com/design-centers/memory/serial-sram-serial-nvsram/overview) offers a number of volatile and nonvolatile memory chips that use the SPI protocol. These chips have an unlimited number of write cycles, so the programmer doesn't have to worry about load leveling and writing only pages/blocks at a time to avoid memory degradation. The memory is also fast enough so that the normal SPI speeds are slow enough so that no delays need to be introduced.

This _Arduino_ library offers a number of methods that allow easy reading and writing to/from the memory as well as a method for detecting exactly which one of the supported memory chips is installed.

The following Microchip **SRAM** and **SNVRAM** chips can be accessed using this library:

* 23x640	(64kbit)
* 23x256	(256kbit)
* 23x512	(512kbit)
* 23x1024	(1024kbit)
* 23LCV512	(512kbit)
* 23LCV1024	(1024kbit)

![Zanshin Logo](https://www.sv-zanshin.com/images/gif/zanshincalligraphy.gif)