The public _SRAMBytes_ variable is an unsigned 16-bit number that is filled at class instantiation and should not be changed outside of the class.

During class instantiation the actual size of the memory is determined by exploiting the memory wrap-around functionality when writing past the physical end of memory. The value set in _SRAMBytes_ is as follows for the specific models:

<table>
  <tr>
    <td>Memory Type</td>
    <td>Storage Bits</td>
    <td>SRAMBytes</td>
  </tr>
  <tr>
    <td>23x640</td>
    <td>64 kbit</td>
    <td>8192 Bytes</td>
  </tr>
  <tr>
    <td>23x256</td>
    <td>256 kbit</td>
    <td>32768 Bytes</td>
  </tr>
  <tr>
    <td>23x512<br>23LCV512</td>
    <td>512 kbit</td>
    <td>65536 Bytes</td>
  </tr>
  <tr>
    <td>23x1024<br>23LCV1024</td>
    <td>1024 kbit</td>
    <td>131072 Bytes</td>
  </tr>
</table>

***

###Example

    const uint8_t CS_PIN = 8;   // define the CS/SS Pin used for SPI and attached to the Microchip memory
    MicrochipSRAM sram(CS_PIN); // Instantiate the class
    uint16_t availableMemory = sram.SRAMBytes;
    Serial.print("Available memory is ");
    Serial.print(availableMemory/1024);
    Serial.println(" Kb.");
