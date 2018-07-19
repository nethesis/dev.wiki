- [x] presence: call forward presence from top right menu sometimes does not work. To reproduce click operator panel, then click queues and dialog of call forward presence does not appear anymore. This can be caused from the reload of controllers which re-attach all listeners
- [ ] streaming: hide the service if the user does not have the permission
- [ ] queues: user does not view the pause reason of other agents
- [ ] queues: there is a sporadic bug. In some occasion queues disappears from the user that belong to the queues. In the server the log file /etc/nethcti/ast_objects.json contains the right configuration, for example extension 209 belong to queue 401, but the user francesco associated with 209 does not see the queue in the cti client. Probably some logout event from the queue remove the agent and then it does not receive the next event of login. The problem must be investigated to try to find a method to reproduce it. It can be very useful to have a console into the server to inspect the data at runtime and to have some sort of event history.
- [ ] webrtc: no warning message is showed if no audio device is present
- [ ] webrtc: update janus https://goo.gl/yWgDbq
- [ ] presence: during reload, the set of possible presence (top right icon) is not updated (for example adding a voicemail to the user)
- [ ] call: call management box does not appear when:
    1. spy a call
    2. call for example "7777" that test an inbound route
    3. Outbound route with password
    4. call a queue
    5. call a conference
- [ ] call: if the caller/called has not a name, the number is shown twice
- [ ] call: "Hangup" button in top bar does not work for incoming call
- [ ] call: call management box show "switch" button even when the user has only one extension (it must be hidden)
- [ ] call management box: give more prominence to "transfer" button ? (Bigger ?)
- [ ] db: wrong query for "identity" customer card (nethcti3.customer_card). It is ```select * from phonebook where homephone like '%' or workphone like '%$NUMBER' or cellphone like '%$NUMBER' or fax like '%$NUMBER'```. Fix homephone search. to be ```where homephone like '%$NUMBER'```
- [ ] notification: on osx clicking on desktop pop of incoming call, open chrome giving focus to the last opened tab. Investigate if it is possible to open chrome giving focus to cti tab (try it even on windows and linux). Facebook open chrome on its tab
- [ ] parking: parking box remains busy after a call came back
- [ ] parking: if the user using parking service and the admin remove "parking" permission, the reload is made but the parking service remains visible to the user. The reload must change the url and hide the parking service.
- [ ] personal history: I do not see the calls that I receive as a group member (cri)
- [ ] personal history: I do not see the company name (cri)
- [ ] personal history: the tooltip that appears on numbers show also the caller name (e.g. call 340../andrea marc/company srl)
- [ ] phonebook: modification button appears also for contacts from centralized phonebook
- [ ] phonebook: if I choose company as grouping order clicking on a letter I expect that I will be shown a list of companies starting with the letter selected but the list shows companies with contacts initiated with the same letter.
- [ ] history: add name for calls between extensions: if usual fields are empty, get clid column. In this case the content is ""Cancello" <301>" -> take only the name between ", also in last call on the right

## Improvements

- [ ] queue: add custom pause reason for agents
- [ ] personal history: for each entry add the destination (group or queue or direct) (cri)
- [ ] switchboard history: for each entry add the description of a destination. E.g. 402 (Support Queue)
- [ ] history: improve performance, the search is slow (database indexes?) (cri)
- [ ] speeddial: change to add a speed dial from the operator panel
- [ ] phonebook: add more specific source info to results that come from "centralized" phonebook. A tooltip already appears mouse-overing on "cloud" icon, showing "Source: Centralized". It becomes "Source: Centralized (WebTop)" for example. This more specific source info is taken from "type" column of the results.