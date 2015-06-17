
This page is a public site to politely record comments on the gPTP code base

# Documentation Request

| Module | Function  | Submitter comment  | Reviewer comment  | Action  |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |

# Highly Suspicious

| Module | Function  | Submitter comment  | Reviewer comment  | Action  |
|---|---|---|---|---|
| [avbts_message.hpp](https://github.com/AVnu/Open-AVB/blob/master/daemons/gptp/common/avbts_message.hpp)  | FollowUpTLV::toByteString()  | memcpy(byte_str, this, sizeof(*this)) operation looks weird (AndrewE)  |   |   |
| [avbts_osnet.hpp](https://github.com/AVnu/Open-AVB/blob/master/daemons/gptp/common/avbts_osnet.hpp) | LinkLayerAddress::toOctetArray and LinkLayerAddress(uint8_t *)  | Method does not verify if pointer is valid. Might segfault(DavidC)  | It should be fixed  | Issue [#241](https://github.com/AVnu/Open-AVB/issues/241)  |
| [avbts_osnet.hpp](https://github.com/AVnu/Open-AVB/blob/master/daemons/gptp/common/avbts_osnet.hpp) | InterfaceName::~InterfaceName()  | destructor does not delete this->name created at the constructor (DavidC) | It should be fixed  | Issue [#242](https://github.com/AVnu/Open-AVB/issues/242)  |
| [avbts_osnet.hpp](https://github.com/AVnu/Open-AVB/blob/master/daemons/gptp/common/avbts_osnet.hpp) | InterfaceName::toString | if string is null, strncpy might fail silently and the method returns successfully (DavidC)  | It should be fixed  | Issue [#241](https://github.com/AVnu/Open-AVB/issues/241)  |
| [ieee1588port.cpp](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ieee1588port.cpp#L176) | IEEE1588Port::serializeState | The return semantic is confusing. First if (line 176) returns true when the pointer is null. Other ifs test if *count has room first and then set to return to false when it fails to write to buf. (DavidC)  |   |   |
| [PTPMessageCommon](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ptp_message.cpp#L522) | PTPMessageCommon::buildCommonHeader  | correctionField assumes Little-endian Machine. We should be able to detect endianness either in compile or run time and set this value accordingly (DavidC)  |   |   | 
|   |   |   |   |   |


# Could Be Improved

| Description  | Submitter comment  | Reviewer comment  | Action  |
|---|---|---|---|
| Cleanup the message build/parse code – Could be much smaller and simpler using struct to represent message | by ChrisH  |   |   |
| Inconsistent Port Identity and Clock Identity code – in some code clock identity is treated as a string in others as a C++ object | by ChrisH  |   |   |
| Inconsistent timestamp mathematics – mixture of C++ operator overloading and macros |  by ChrisH |   |   |
| Timer API design and usage could be simplified |  by ChrisH |   |   |
| Change “low-level” APIs to conform to those in AVnu docs |  by ChrisH |   |   |
| Change #defines in code to conform to IEEE standards doc |  by ChrisH |   |   |
| Remove duplicate struct gPtpTimeData defns  | by AndrewE  |   |   |
| Magic numbers at [ieee1588Port](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ieee1588port.cpp#L108) constructor  | by DavidC  |   |   |
| Method [IEEE1588Port::recoverPort](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ieee1588port.cpp#L899) doesnt do anything. Just returns.  | by DavidC  |   |   |
| Method [IEEE1588Port::addForeignMaster](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/avbts_port.hpp#L268) not implemented. | by DavidC |   |   |
| Method [IEEE1588Port::removeForeignMaster](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/avbts_port.hpp#L269) not implemented. | by DavidC |   |   |
| Method [IEEE1588Port::removeForeignMasterAll](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/avbts_port.hpp#L270) not implemented. | by DavidC |   |   |
| Method [IEEE1588Port::getParentLastSyncSequenceNumber](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/avbts_port.hpp#L308) not implemented. | by DavidC |   |   |
| Method [IEEE1588Port::setParentLastSyncSequenceNumber](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/avbts_port.hpp#L309) not implemented. | by DavidC |   |   |
| Magic number being added to [messageType](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ptp_message.cpp#L520)  |  by DavidC  |   |   |
| Improve code clarity at [buildPTPMessage](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ptp_message.cpp#L98)  | by DavidC  |   |   |
| Improve code clarity at [buildPTPMessage](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ptp_message.cpp#L99)  | by DavidC  |   |   |
| Improve code clarity at [buildPTPMessage](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ptp_message.cpp#L117)  | by DavidC  |   |   |
| Magic number at [buildPTPMessage](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ptp_message.cpp#L237)  | by DavidC  |   |   |
| Remove commented code at [buildPTPMessage](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ptp_message.cpp#L245) if not in use  | by DavidC  |   |   |
| Duplicated define at [OUTSTANDING_MESSAGES](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/windows/daemon_cl/IPCListener.cpp#L39) from [OUTSTANDING_MESSAGES](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/windows/daemon_cl/ipcdef.hpp#L44) | by DavidC  |   |   |
| [ClockIdentity](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ieee1588.hpp#L94) set() doesn't have matching get(). getIdentityString() should have matching setIDentityString() | by DavidC  |   |   |
| Should msg pointer be const at [IEEE1588Port::setLastSync(PTPMessageSync *msg)](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/avbts_port.hpp#L313) ? | by DavidC  |   |   |
| [HWTimestamper_final](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ieee1588.hpp#L311) not used  | by DavidC  |   |   |
| Should we remove unused code as for instance [scaledNs](https://github.com/AVnu/Open-AVB/blob/master/daemons/gptp/common/avbts_message.hpp#L322) ? | by DavidC  |   |   |
| [HWTimestamper_get_extderror](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ieee1588.hpp#L343) not in use.  | by DavidC  |   |   |
| Remove [HWTimestamper_get_extclk_offset](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ieee1588.hpp#L336). It was a hack to get a specific board working.  | by DavidC |   |   | 
|   |   |   |   |




# Minor Wishes

| Description  | Submitter comment  | Reviewer comment  | Action  |
|---|---|---|---|
| Encapsulate the formatting of data into byte buffers/byte streams into a small library of functions  | Levi  |   |   |
| [daemon_cl.cpp] Indent code between lines 273 and 323 (open-avb-next @ 56f990a)   | DavidC  |   |   |
| add comments describing difference between linux_hal_common.cpp and linux_hal_genric.cpp  | AndrewE   |   |   |
| ieee1588port.cpp has different indentation throughout the file. Some functions are using 2 spaces and some are using 1 tab of 4 spaces. | DavidC |   |   |
| Evaluate commented code at [IEEE1588Port::becomeSlave] (https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ieee1588port.cpp#L944) | DavidC |  |  | 
| Evaluate commented code at [PTPMessageCommon::buildCommonHeader](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/ptp_message.cpp#L521) | DavidC |   |   |
| Remove the double semi-colon at [PTPMessageCommon::getTimestampCounterValue](https://github.com/AVnu/Open-AVB/blob/open-avb-next/daemons/gptp/common/avbts_message.hpp#L207). Probably a typo. | DavidC |  |  | 