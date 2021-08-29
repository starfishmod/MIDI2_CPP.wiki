

---
# midi2Processor M2_ENABLE_PROFILE Methods
This enable processing of MIDI-CI Profiles. These methods are available if ```#define M2_ENABLE_PROFILE``` is set.

## void sendProfileListRequest(uint8_t group, uint32_t remoteMuid, uint8_t ciVer, uint8_t destination)
Send a Request to get list of Profiles. use a destination of 0x7F to get all Profiles across all channels.
Enabled and Disabled Profiles are sent to the ```setRecvProfileEnabled``` and ```setRecvProfileDisabled``` respectively.

## void sendProfileListResponse(uint8_t group, uint32_t remoteMuid, uint8_t ciVer, uint8_t destination, uint8_t profilesEnabledLen, uint8_t\* profilesEnabled, uint8_t profilesDisabledLen , uint8_t\* profilesDisabled)
Send a Profile List Response Message.

```profilesEnabledLen``` and ```profilesDisabledLen``` represent how many Profiles. ```profilesEnabled``` and ```profilesDisabled``` arguments should be 5 times the length of ```profilesEnabledLen``` and ```profilesDisabledLen``` respectively.

## void sendProfileOn(uint8_t group, uint32_t remoteMuid, uint8_t ciVer, uint8_t destination, uint8_t\* profile)
```profile``` is alway 5 bytes.

## void sendProfileOff(uint8_t group, uint32_t remoteMuid, uint8_t ciVer, uint8_t destination, uint8_t\* profile)
## void sendProfileEnabled(uint8_t group, uint32_t remoteMuid, uint8_t ciVer, uint8_t destination, uint8_t\* profile)
## void sendProfileDisabled(uint8_t group, uint32_t remoteMuid, uint8_t ciVer, uint8_t destination, uint8_t\* profile)

## inline void setRecvProfileInquiry(void (\*fptr)(uint8_t group, uint32_t remoteMuid, uint8_t destination))
```sendProfileListResponse``` should be used in Response to this Message.

## inline void setRecvProfileEnabled(void (\*fptr)(uint8_t group, uint32_t remoteMuid, uint8_t destination, uint8_t\* profile))
## inline void setRecvProfileDisabled(void (\*fptr)(uint8_t group, uint32_t remoteMuid, uint8_t destination, uint8_t\* profile))
## inline void setRecvProfileOn(void (\*fptr)(uint8_t group, uint32_t remoteMuid, uint8_t destination, uint8_t\* profile))
## inline void setRecvProfileOff(void (\*fptr)(uint8_t group, uint32_t remoteMuid, uint8_t destination, uint8_t\* profile))