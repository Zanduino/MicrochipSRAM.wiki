## get(address,data)
This _get_ function retrieves data from the _address_ specified into the variable _data_. The _data_ parameter may be any type of standard or user constructed variable, the size of the element is computed at runtime and the appropriate amount of data is read.  If the memory read goes past the end of physical memory it automatically overflows back to the beginning of memory.

###Example

    const uint8_t CS_PIN = 8;   // define the CS/SS Pin used for SPI and attached to the Microchip memory
    MicrochipSRAM sram(CS_PIN); // Instantiate the class
    char myText[32];            // Text string to read from memory
    sram.get(128,myText);       // Read 32 characters from memory address 128