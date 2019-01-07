- [ ] Add search box: the purpose is to insert a "word" to find a menu item (freepbx style)
- [ ] "Users->Extensions" page: add a user counter (it is useful to know how many users are present into the list)
- [ ] Video Sources: a space in the name makes save function fails
- [ ] Scan and Play app: only uppercase mac addresses are accepted. Fix it accepting upper and lower case mac
- [x] ~db: wrong query for "identity" customer card (nethcti3.customer_card). It is ```select * from phonebook where homephone like '%' or workphone like '%$NUMBER' or cellphone like '%$NUMBER' or fax like '%$NUMBER'```. Fix homephone search. to be ```where homephone like '%$NUMBER'```~ (it is already ```where homephone like '%$NUMBER'```)
- [x] outbound number on bulk extension doesn't show first 0 of telephone number
- [ ] permissions: better pemissions descriptions
    - hangup, pickup, transfer, advanced phone into "Presence Panel" macro permission
    - check all the others
- [ ] permissions: from the profile page of the wizard, the following permissions have to be removed:
    - "SMS" & "Operato Panel" from the "Settings" macro permission
    - "Advanced SMS" from the "CDR" macro permission
- [ ] Remove Legacy/UC: just use internal/external user providers
- [ ] If user provider isn't installed and remote isn't configured, ask to install (like old legacy)
- [ ] add user and import from csv isn't shown if mode is UC but user provider is installed locally. 
- [ ] users: add delete users function if user provider is local.
- [x] Configuration page: add a filter to show only the devices of the selected user
- [x] ~Configuration page: add a button to start provisioning only of devices of the selected user~ (???)
- [ ] i18n: add spanish translation
- [ ] trunks-physical: show configured gateways even before starting the network scan
- [ ] change menu voice from settings to password (or add here some other settings )From [Projetc Card](https://github.com/nethesis/dev/projects/1#card-6159134)
- [ ] add an example CSV file download or an explanation
- [ ] select a default profile in wizard profiles page  to add automatically to users
- [ ] set IT as default language and download it automatically
- [ ] change extension creation defaults:
    MWI Subscription Type -> Unsolicited
    Mailbox -> EXTENSION@default
- [X] CTI GROUPS: once a user has been removed, he remains into the groups where he was added. Step to reproduce: 1. create & configure a user 2. add it to a group 3. remove it disabling from the extensions page 4. the user reamins visible into the groups from the cti https://github.com/nethesis/nethvoice-wizard-restapi/pull/56
- [x] devices page: groups select goes down the footer (add padding-bottom to wizard-pf-contents)


***
Deleted
* ~Users -> Configurations: add warning/note if there are unprovisioned devices (not possible)~

