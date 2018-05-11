- [x] ~wizard: remove "remote site" permission [5397](https://github.com/nethesis/dev/issues/5397)~
- [x] ~speeddial: refresh speed dial list when delete its contact from phonebook search: 1. search a speed dial contact 2. delete it 3. it remains into the list [5395](https://github.com/nethesis/dev/issues/5395)~
- [x] ~speeddial: tooltip is sometimes cut (massi reports this during transfer of a call)~
- [x] ~speeddial: without phonebook permission user still show "+" button to add a phonebook contact~

- [ ] queues: there is a sporadic bug. In some occasion queues disappears from the user that belong to the queues. In the server the log file /etc/nethcti/ast_objects.json contains the right configuration, for example extension 209 belong to queue 401, but the user francesco associated with 209 does not see the queue in the cti client. Probably some logout event from the queue remove the agent and then it does not receive the next event of login. The problem must be investigated to try to find a method to reproduce it. It can be very useful to have a console into the server to inspect the data at runtime and to have some sort of event history.
- [ ] webrtc: no warning message is showed if no audio device is present
- [ ] webrtc: update janus https://goo.gl/yWgDbq
- [ ] presence: during reload, the set of possible presence (top right icon) is not updated (for example adding a voicemail to the user)
- [ ] call: call management box does not appear when:
    1. spy a call
    2. call for example "7777" that test an inbound route
    3. Outbound route with password
- [ ] call: "Hangup" button in top bar does not work for incoming call
- [ ] call: call management box show "switch" button even when the user has only one extension (it must be hidden)
- [ ] call management box: give more prominence to "transfer" button ? (Bigger ?)
- [ ] db: wrong query for "identity" customer card (nethcti3.customer_card). It is ```select * from phonebook where homephone like '%' or workphone like '%$NUMBER' or cellphone like '%$NUMBER' or fax like '%$NUMBER'```. Fix homephone search. to be ```where homephone like '%$NUMBER'```
- [ ] notification: on osx clicking on desktop pop of incoming call, open chrome giving focus to the last opened tab. Investigate if it is possible to open chrome giving focus to cti tab (try it even on windows and linux). Facebook open chrome on its tab
- [ ] parking: parking box remains busy after a call came back
- [ ] parking: if the user using parking service and the admin remove "parking" permission, the reload is made but the parking service remains visible to the user. The reload must change the url and hide the parking service.
- [ ] personal history: I do not see the calls that I receive as a group member (cri)
- [ ] personal history: I do not see the company name (cri)
- [ ] phonebook: if I choose company as grouping order clicking on a letter I expect that I will be shown a list of companies starting with the letter selected but the list shows companies with contacts initiated with the same letter.

## Improvements

- [ ] personal history: for each entry add the destination (group or queue or direct) (cri)
- [ ] switchboard history: for each entry add the description of a destination. E.g. 402 (Support Queue)
- [ ] history: improve performance, the search is slow (database indexes?) (cri)
- [ ] speeddial: add possibility to remove speed dial from the speed dial list directly
- [ ] speeddial: change to add a speed dial from the operator panel