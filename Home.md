[Microchip](http://www.microchip.com/design-centers/memory/serial-sram-serial-nvsram/overview) offers a number of volatile and nonvolatile memory chips that use the SPI protocol. These chips have an unlimited number of write cycles, so the programmer doesn't have to worry about load leveling and writing only pages/blocks at a time to avoid memory degradation. The memory is also fast enough so that the normal SPI speeds are slow enough so that no delays need to be introduced.

This _Arduino_ library offers a number of methods that allow easy reading and writing to/from the memory as well as a method for detecting exactly which one of the supported memory chips is installed.

The following Microchip **SRAM** and **SNVRAM** chips can be accessed using this library:

<table>
  <tr>
    <td>Memory Type</td>
    <td>Storage Bits</td>
  </tr>
  <tr>
    <td>23x640</td>
    <td>64 kbit</td>
  </tr>
  <tr>
    <td>23x256</td>
    <td>256 kbit</td>
  </tr>
  <tr>
    <td>23x512<br>23LCV512</td>
    <td>512 kbit</td>
  </tr>
  <tr>
    <td>23x1024<br>23LCV1024</td>
    <td>1024 kbit</td>
  </tr>
</table>

![Zanshin Logo](https://www.sv-zanshin.com/images/gif/zanshincalligraphy.gif)