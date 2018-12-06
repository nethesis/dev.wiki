- [ ] opanel: show "transfer" action on incoming call on a user box, but only if the user has the advanced transfer permission
- [ ] opanel: show cellphone number if a user has configured it.
- [ ] Modifying a private contact, the default flag is on public.
- [ ] Phonebook: add a third search filter, filtering for both name and agency
- [ ] History: fix search input forms graphics (remove search icon from text input and increase search btn dimensions)
- [ ] History: the search does not work with name or company
- [ ] last call box: number of outgoing call is not associated to phonebook name, at least the one made by click to call on phonebook tab.
- [ ] Give feedback on call button click (call fail) because of lack of headset
- [ ] Announcement + Voicemail not translate in offhour destination menu.
- [ ] janus: update client library
- [...] rest api: add a timeout for each request (ALEP)
- [ ] off hour: different time format (day/month <-> month/day) in modify windows
- [ ] webRTC client: if the webRTC client is deselected, unregister it.
- [ ] permissions: add message alert in main tabs with permission turned off
- [ ] qmanager: add scroll to calls tables as in queues 
- [ ] qmanager summary: agent status in queue doesn't updates correctly 
- [ ] provisioning: manage user/pwd changing from freepbx phone templates. It must reports the credentials also in /etc/nethcti/users.json (otherwise automatic c2c does not work)
- [ ] queues: there is a sporadic bug. In some occasion queues disappears from the user that belong to the queues. In the server the log file /etc/nethcti/ast_objects.json contains the right configuration, for example extension 209 belong to queue 401, but the user francesco associated with 209 does not see the queue in the cti client. Probably some logout event from the queue remove the agent and then it does not receive the next event of login. The problem must be investigated to try to find a method to reproduce it. It can be very useful to have a console into the server to inspect the data at runtime and to have some sort of event history.
- [ ] webrtc: update janus https://goo.gl/yWgDbq
- [ ] personal history: I do not see the calls that I receive as a group member (cri)
- [ ] history: add name for calls between extensions: if usual fields are empty, get clid column. In this case the content is ""Cancello" <301>" -> take only the name between ", also in last call on the right
- [ ] History: improve the view to hide "s" and "-" that appears in some scenarios

 ![](https://attachment.freshdesk.com/inline/attachment?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpZCI6MzAzODczODE5MywiZG9tYWluIjoibmV0aGVzaXMuZnJlc2hkZXNrLmNvbSIsImFjY291bnRfaWQiOjIxNzM2fQ.XdX8lThH31oIgq3uUkWxcoa9dIvRQwj1TfOhCFDO7qc)
   
## Improvements

- [ ] History: add form to sum search results calls duration within a certain limit
- [ ] server: log as a warning message the removing of audio message used for offhour service (it could be useful to know who have deleted an audio message)
- [ ] queue: add custom pause reason for agents
- [ ] personal history: for each entry add the destination (group or queue or direct) (cri)
- [ ] switchboard history: for each entry add the description of a destination. E.g. 402 (Support Queue)
- [ ] history: improve performance, the search is slow (database indexes?) (cri)
- [ ] speeddial: change to add a speed dial from the operator panel
- [ ] phonebook: add more specific source info to results that come from "centralized" phonebook. A tooltip already appears mouse-overing on "cloud" icon, showing "Source: Centralized". It becomes "Source: Centralized (WebTop)" for example. This more specific source info is taken from "type" column of the results.
- [ ] call management box does not appear when: Outbound route with password