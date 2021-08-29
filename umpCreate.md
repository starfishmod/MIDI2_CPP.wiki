# UMP Message Create
## MIDI 1.0 Channel Voice Messages

### uint32_t mt2Create_noteOn(uint8_t group, uint8_t channel, uint8_t noteNumber, uint16_t velocity);
### uint32_t mt2Create_noteOff(uint8_t group, uint8_t channel, uint8_t noteNumber, uint16_t velocity);
### uint32_t mt2Create_polyPressure(uint8_t group, uint8_t channel, uint8_t noteNumber, uint32_t pressure);
### uint32_t mt2Create_CC(uint8_t group, uint8_t channel, uint8_t index, uint32_t value);
### uint32_t mt2Create_programChange(uint8_t group, uint8_t channel, uint8_t program);
### uint32_t mt2Create_channelPressure(uint8_t group, uint8_t channel, uint32_t pressure);
### uint32_t mt2Create_pitchBend(uint8_t group, uint8_t channel, uint32_t value);



## MIDI 2.0 Channel voice messages
### UMP64 mt4Create_noteOn(uint8_t group, uint8_t channel, uint8_t noteNumber, uint16_t velocity, 
    uint8_t attributeType, uint16_t attributeData);

### UMP64 mt4Create_noteOff(uint8_t group, uint8_t channel, uint8_t noteNumber, uint16_t velocity,
    uint8_t attributeType, uint16_t attributeData);

### UMP64 mt4Create_polyPressure(uint8_t group, uint8_t channel, uint8_t noteNumber, uint32_t pressure);

### UMP64 mt4Create_pitchBend(uint8_t group, uint8_t channel, uint32_t pitch);

### UMP64 mt4Create_cc(uint8_t group, uint8_t channel, uint8_t index, uint32_t value);

### UMP64 mt4Create_rpn(uint8_t group, uint8_t channel,uint8_t bank,  uint8_t index, uint32_t value);

### UMP64 mt4Create_channelPressure(uint8_t group, uint8_t channel,uint32_t pressure);

### UMP64 mt4Create_programChange(uint8_t group, uint8_t channel, uint8_t program, bool bankValid,
    uint8_t bank, uint8_t index);