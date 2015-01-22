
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
|   |   |   |   |   |
|   |   |   |   |   |


# Could Be Improved

| Module | Function  | Submitter comment  | Reviewer comment  | Action  |
|---|---|---|---|---|
| Cleanup the message build/parse code – Could be much smaller and simpler using struct to represent message
  |   |   |   |   |
| Inconsistent Port Identity and Clock Identity code – in some code clock identity is treated as a string in others as a C++ object
  |   |   |   |   |
| Inconsistent timestamp mathematics – mixture of C++ operator overloading and macros
  |   |   |   |   |
| Timer API design and usage could be simplified
  |   |   |   |   |
| Change “low-level” APIs to conform to those in AVnu docs
  |   |   |   |   |
| Change #defines in code to conform to IEEE standards doc
  |   |   |   |   |
|   |   |   |   |   |


# Minor Wishes

| Module | Function  | Submitter comment  | Reviewer comment  | Action  |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
