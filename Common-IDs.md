This is a place to share common id's.
Every id starting with izou MUST to be in this document!
Also Every common ID has to work with Objects of the JDK. (resource can contain hash maps/lists/primitives, but not proprietary classes) 
***

Resources:

| ID | Description |
|----|-------------|
| izou.presence   | returns an boolean, true if the user may be new izou (addons who provide strict and general information respond) |
| izou.presence.strict   | returns an boolean, true if the addon can guarantee the user is near izou  |
| izou.presence.general | returns an boolean, true if the user may be near izou (e.g. his phone is in the wifi)  |

Event-Descriptors:

| ID | Description |
|----|-------------|
|izou.alarm | if the type of event is based on comparing the current time a fixed or dynamic time AND the of the other systems reaction should be consistent ignoring environment variables |
| izou.presence.general | see resources, this event does not mean the user is able to notice anything (can be used for warm-up|
| izou.presence.general.leaving | see resources, it means the user has probably left (he could have left a while ago)|
| izou.presence.strict | see resources |
| izou.FullResponse | Event for maximum response. Every component that can contribute should contribute to this Event. Examples: alarm, User coming home etc. Handle them carefully, they should be only fired rarely! |
| izou.MajorResponse | Event for major response. Every component that is import should contribute to this Event. MajorResponse is intended to be the most common Response-Event |
| izou.MinorResponse | Event for a Welcome with minor response. Only components that have information of great importance should contribute to this event! |