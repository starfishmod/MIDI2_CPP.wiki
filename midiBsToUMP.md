# midiBsToUMP
Class used for translating between a raw MIDI 1.0 Byte stream and UMP

## Common methods
### void midi1BytestreamParse(uint8_t midi1Byte)
Process incoming MIDI 1.0 Byte stream

### bool availableUMP()
Check if there are available UMP packets after processing the Byte Stream

### uint32_t readUMP()
Return a 32Bit word for a UMP Packet. A Bystream conversion may create several UMP packets.