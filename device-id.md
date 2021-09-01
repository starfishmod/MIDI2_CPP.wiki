# midi2Processor M2_ENABLE_IDREQ Methods
These are available if ```#define M2_DISABLE_IDREQ``` is not set. 

If a Device ID Request is received the class will automatically send a reply based on the DeviceId, Model, Famil and Version information provided.

## void sendIdentityRequest (uint8_t group)
Send out a Universal SysEx Device ID Request

## inline void setHandleIdResponse(void (\*fptr)(uint8_t\* devId, uint8_t\* famId, uint8_t\* modelId, uint8_t\* ver))
Set handler for recieving Universal SysEx Device ID Reply.