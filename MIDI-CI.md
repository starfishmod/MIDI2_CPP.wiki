# MIDI-CI

[midi2Processor](midi2Processor) handles MIDI-CI messages and tries to abstract some of the complexity in creating and processing messages. It does not attempt to solve the logic and handling of that data. It is up to the application to send *most* respones to queries from an Iniiator.

There are however some responses to MIDI-CI request that are automatically handled by ```midi2Processor```

* Reply to Discovery Request - upon Recieving a Discovery Request Message a reply based on the public MIDI-CI variables in ```midi2Processor``` are used to send a response.
* Reply to Property Exchange Capability Inquiry - upon recieving a Property Exchange Capability Inquiry, the public MIDI-CI variables in ```midi2Processor``` are used to send a response.

## Public MIDI-CI variables

#### uint32_t m2procMUID = 0; 

This is the MUID for this instance of the ```midi2Processor```. It is a 28Bit integer ranging from 0 to 0xFFFFEFF.

```c++
midi2Processor MIDI2 (0,2,2);
MIDI2.m2procMUID = random(0xFFFFEFF);
```

#### uint8_t ciSupport = 0;

```ciSupport``` is a bitmap indicating the "Capability Inquiry Category Supported" by this application. The bitmap is described in **MIDI Capability Inquiry (MIDI-CI)** version 1.1.

bit 1 Protocol Negotiation Supported
bit 2 Profile Configuration Supported
bit 3 Property Exchange Supported

#### uint16_t sysExMax = 512;

This is the "Receivable Maximum SysEx Message Size" reported by Dicovery Messages. Please see the rules in **MIDI Capability Inquiry (MIDI-CI)** version 1.1 however most implementations are usually between 512 and 2048.

## Common MIDI-CI SysEx Methods

#### void sendDiscoveryRequest(uint8_t group, uint8_t ciVer)

This will generate the SysEx data that is then set to the function provided by ```setRawSysEx```, which is then sent based on how the applications wishes to send out data.

#### void sendNAK(uint8_t group, uint32_t remoteMuid, uint8_t ciVer)

This will generate the SysEx data that is then set to the function provided by ```setRawSysEx```, which is then sent based on how the applications wishes to send out data.

#### void sendInvalidateMUID(uint8_t group, uint32_t terminateMuid, uint8_t ciVersion);

This will generate the SysEx data that is then set to the function provided by ```setRawSysEx```, which is then sent based on how the applications wishes to send out data.

The application should at this point remove this invalidated MUID from it's internal stores (if any)


#### inline void setRecvDiscoveryRequest(void (\*fptr)(uint8_t group, uint32_t remoteMuid, uint8_t ciVer, uint8_t\* manuId, uint8_t\* famId, uint8_t\* modelId, uint8_t\* verId, uint8_t ciSupport, uint16_t maxSysex))
Process Incoming Discovery Request Device details or Reply to Discovery Device details. When the class recieves a Discovery Message it will automatically reply with a Reply to Discovery Message. This is sent to the function set by ```setRawSysEx```.

After triggering off a ```sendDiscoveryRequest``` replies will be sent here.

#### inline void setRecvNAK(void (\*fptr)(uint8_t group, uint32_t remoteMuid))
#### inline void setRecvInvalidateMUID(void (\*fptr)(uint8_t group, uint32_t remoteMuid, uint32_t terminateMuid))

