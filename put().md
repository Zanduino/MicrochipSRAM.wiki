## put ( address, data )

The _put_ function writes the data in variable _data_ starting at _address_. The _data_ parameter may be any type of standard or user constructed variable, the size of the element is computed at runtime and the appropriate amount of data is written.  If the memory written goes past the end of physical memory it automatically overflows back to the beginning of memory.

***

### Example

    const uint8_t CS_PIN = 8;        // define the CS/SS Pin used for SPI
    MicrochipSRAM sram(CS_PIN);      // Instantiate the class
    char myText[12] = "Hello World"; // Text string to write to memory
    sram.put(123,myText);            // Write characters to memory
    sram.get(123,myText);            // Read from memory
    Serial.print("Data is \"");      // Display results
    Serial.print(myText);
    Serial.println("\"");