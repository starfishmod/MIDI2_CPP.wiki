# midi2Processor
Processing of MIDI 1.0 and 2.0 Channel voice messages use the same processing function.
### midi2Processor(uint8_t groupStart, uint8_t totalGroups, uint8_t numPERequests) - When M2_ENABLE_PROFILE is defined
Initialize the with the Group number to start with and the amount of UMP groups to work with. numPERequests represents the amount simultaneous PE streams that can be handled

## public variables
### uint32_t groupBlockMUID = 0; 
### uint8_t devId[3];
### uint8_t famId[2];
### uint8_t modelId[2];
### uint8_t ver[4]; 
### uint16_t sysExMax = 512;

## Common Methods
### void processUMP(uint32_t UMP)
Process incoming UMP messages broken up into 32bit words

## Common Handlers
### inline void setNoteOff(void (\*fptr)(uint8_t group, uint8_t channel, uint8_t noteNumber, uint16_t velocity, uint8_t attributeType, uint16_t attributeData))
Set the callable funtion when a Note Off is processed by processUMP

### inline void setMidiNoteOn(void (\*fptr)(uint8_t group, uint8_t channel, uint8_t noteNumber, uint16_t velocity, uint8_t attributeType, uint16_t attributeData))
### inline void setControlChange(void (\*fptr)(uint8_t group, uint8_t channel, uint8_t index, uint32_t value))
### inline void setRPN(void (\*fptr)(uint8_t group, uint8_t channel,uint8_t bank,  uint8_t index, uint32_t value))
### inline void setPolyPressure(void (\*fptr)(uint8_t group, uint8_t channel, uint8_t noteNumber, uint32_t pressure))
### inline void setChannelPressure(void (\*fptr)(uint8_t group, uint8_t channel, uint32_t pressure))
### inline void setPitchBend(void (\*fptr)(uint8_t group, uint8_t channel, uint32_t value))
### inline void setProgramChange(void (\*fptr)(uint8_t group, uint8_t channel, uint8_t program, bool bankValid, uint8_t bank, uint8_t index))
### inline void setTimingCode(void (\*fptr)(uint8_t group,uint8_t timeCode)){
### inline void setSongSelect(void (\*fptr)(uint8_t group,uint8_t song))
### inline void setSongPositionPointer(void (*\fptr)(uint8_t group,uint16_t positio))
### inline void setTuneRequest(void (\*fptr)(uint8_t group))
### inline void setTimingClock(void (\*fptr)(uint8_t group))
### inline void setSeqStart(void (\*fptr)(uint8_t group))
### inline void setSeqCont(void (\*fptr)(uint8_t group))
### inline void setSeqStop(void (\*fptr)(uint8_t group))
### inline void setActiveSense(void (\*fptr)(uint8_t group))
### inline void setSystemReset(void (\*fptr)(uint8_t group))

## Common SysEx Handlers
### inline void setRawSysEx(void (\*fptr)(uint8_t group, uint8_t\* sysex ,uint16_t length, uint8_t state))
And SysEx generated from either MIDI-CI resposes or from direct Method calls are sent here
Message are often chunked. as such the ```state``` argument contains information if this is a whole SysEx message or partial.
Leading 0xF0 and 0xF7 are never sent.

 * **0** - Complete SysEx message
 * **1** - Start of a SysEx message
 * **2** - Continue a SysEx message
 * **3** - Last part of a SysEx message

### inline void setRecvDiscoveryRequest(void (\*fptr)(uint8_t group, uint32_t remoteMuid, uint8_t ciVer, uint8_t\* manuId, uint8_t\* famId, uint8_t\* modelId, uint8_t\* verId, uint8_t ciSupport, uint16_t maxSysex))
Process Incoming Discovery Request Device details or Reply to Discovery Device details. When the class recieves a Discovery Message it will automatically reply with a Reply to Discovery Message. This is sent to the function set by ```setRawSysEx```.

After triggering off a ```sendDiscoveryRequest``` replies will be sent here.

### inline void setRecvNAK(void (\*fptr)(uint8_t group, uint32_t remoteMuid))
### inline void setRecvInvalidateMUID(void (\*fptr)(uint8_t group, uint32_t remoteMuid, uint32_t terminateMuid))

## Common MIDI-CI SysEx Methods
### void sendDiscoveryRequest(uint8_t group, uint8_t ciVer)
### void sendNAK(uint8_t group, uint32_t remoteMuid, uint8_t ciVer)