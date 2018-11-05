- [ ] Announcement + Voicemail not translate in offhour destination menu.
- [ ] janus: update client library
- [ ] rest api: add a timeout for each request
- [ ] off hour: different time format (day/month <-> month/day) in modify windows
- [ ] webRTC client: if the webRTC client is deselected, unregister it.
- [ ] opanel: show cellphone number if a user has configured it.
- [ ] permissions: add message alert in main tabs with permission turned off
- [ ] qmanager: add scroll to calls tables as in queues 
- [ ] qmanager summary: agent status in queue doesn't updates correctly 
- [ ] provisioning: manage user/pwd changing from freepbx phone templates. It must reports the credentials also in /etc/nethcti/users.json (otherwise automatic c2c does not work)
- [x] **queues: waiting and connected call list is limited at 20 as maximum limit: other calls are not showed**
- [x] queues: user does not view the pause reason of other agents
- [ ] queues: there is a sporadic bug. In some occasion queues disappears from the user that belong to the queues. In the server the log file /etc/nethcti/ast_objects.json contains the right configuration, for example extension 209 belong to queue 401, but the user francesco associated with 209 does not see the queue in the cti client. Probably some logout event from the queue remove the agent and then it does not receive the next event of login. The problem must be investigated to try to find a method to reproduce it. It can be very useful to have a console into the server to inspect the data at runtime and to have some sort of event history.
- [ ] webrtc: update janus https://goo.gl/yWgDbq
- [x] presence: during reload, the set of possible presence (top right icon) is not updated (for example adding a voicemail to the user)
- [x] call : call management box does not appear when:
    1. ~spy a call~
    2. ~call for example "7777" that test an inbound route~
    3. ~call a queue~
    4. call a conference
- [x] call operator panel: if the caller/called has not a name, the number is shown twice
- [x] call management box: give more prominence to "transfer" button ? (Bigger ?)
- [x] notification: on osx clicking on desktop pop of incoming call, open chrome giving focus to the last opened tab. Investigate if it is possible to open chrome giving focus to cti tab (try it even on windows and linux). Facebook open chrome on its tab
- [x] parking, trunks, offhour, qmanager, streaming: if the user using service and the admin remove permission, the reload is made but the tab service remains visible to the user. The reload must change the url and hide the service tab.
- [ ] personal history: I do not see the calls that I receive as a group member (cri)
- [x] personal history: I do not see the company name (cri)
- [x] phonebook: modification button must be hidden if the users couldn't modify contact ( For example appears for contacts from centralized phonebook)
- [x] Speed dial button must be shown only if a contact is mine (or create a new private cti contact and add it to speed dial)
- [x] phonebook: if I choose company as grouping order clicking on a letter I expect that I will be shown a list of companies starting with the letter selected but the list shows companies with contacts initiated with the same letter.
- [ ] history: add name for calls between extensions: if usual fields are empty, get clid column. In this case the content is ""Cancello" <301>" -> take only the name between ", also in last call on the right
- [ ] History; searching by name or company doesn't work, there are no results
- [ ] History: improve the view to hide "s" and "-" that appears in some scenarios
- [x] oppanel: name and/or company fileds are superimposed on timer

 ![](https://attachment.freshdesk.com/inline/attachment?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpZCI6MzAzODczODE5MywiZG9tYWluIjoibmV0aGVzaXMuZnJlc2hkZXNrLmNvbSIsImFjY291bnRfaWQiOjIxNzM2fQ.XdX8lThH31oIgq3uUkWxcoa9dIvRQwj1TfOhCFDO7qc)
   
## Improvements

- [ ] server: log as a warning message the removing of audio message used for offhour service (it could be useful to know who have deleted an audio message)
- [ ] queue: add custom pause reason for agents
- [ ] personal history: for each entry add the destination (group or queue or direct) (cri)
- [ ] switchboard history: for each entry add the description of a destination. E.g. 402 (Support Queue)
- [ ] history: improve performance, the search is slow (database indexes?) (cri)
- [ ] speeddial: change to add a speed dial from the operator panel
- [ ] phonebook: add more specific source info to results that come from "centralized" phonebook. A tooltip already appears mouse-overing on "cloud" icon, showing "Source: Centralized". It becomes "Source: Centralized (WebTop)" for example. This more specific source info is taken from "type" column of the results.
- [ ] call management box does not appear when: Outbound route with password