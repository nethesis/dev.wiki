- [ ] retrieve_conf on nethserver event user-modify (if I change full name of an user, I want it changed on CTI)
- [X] ~~Campon doesn't work in Asterisk 13, it is possible to solve with a module to be used as a busy destination on extensions that replicates the functionality
https://github.com/nethesis/dev/wiki/Campon~~ Remove campon https://github.com/nethesis/dev/issues/5480

- [X] add favicon: FreepBX hasn't a favicon https://github.com/nethesis/dev/issues/5479
- [X] Italian translation for FreePBX and its modules https://github.com/nethesis/dev/issues/5481 and https://github.com/nethesis/dev/wiki/FreePBX-translations-status
- [ ] NethVoice home for FreePBX: at this moment on FreePBX home page there is only "NethVoice
Configurazioni avanzate" title and a link to the wizard page, make it more user-friendly with an image and also a link to the manual page
- [X] EPM: selected time zone shown in EPM Advanced Setting page is wrong


- [X] context intra-company to add in extension_custom for Intra-company trunk
https://github.com/nethesis/dev/issues/5460
- [X] IVR choices are not stored in DB to queue/inbound report
https://github.com/nethesis/dev/issues/5461
- [X] fix lookup when incoming caller ID has international prefix https://github.com/nethesis/dev/issues/5463
- [X] Inbound report shows name /company, on NethVoice they are in different fields https://github.com/nethesis/dev/issues/5464
- [X] Hotel: clean code is not shown in feature code page https://github.com/nethesis/dev/issues/5462
- [X] Hotel: better login/landing https://partner.nethesis.it/t/nethhotel-14-quali-esperienze-avete-avuto-su-nuovi-impianti/226/8
- [X] Add in feature_general and feature code page (like previous version) missing parameters: 

     - [ ] ~~atxferdropcall~~

     - [X] atxfernoanswertimeout

     - [X] featuredigittimeout

     - [X] atxferloopdelay

     - [X] atxfercallbackretries
- [x] Endpoint Manager: fix save function https://github.com/nethesis/dev/issues/5289
- [x] Endpoint Manager: drop down menu doesn't show the real value of fields https://github.com/nethesis/dev/issues/5289
- [x] Asterisk full log:  rotation doesn't work https://github.com/NethServer/dev/issues/5411
- [x] Asterisk full log: there are many lines like this `[2018-01-16 12:23:07] SECURITY[2275] res_security_log.c: SecurityEvent="SuccessfulAuth",EventTV="2018-01-16T12:23:07.303+0100",Severity="Informational",Service="PJSIP",EventVersion="1",AccountID="243",SessionID="cc902cb88de82d8@192.168.5.161",LocalAddress="IPV4/UDP/192.168.5.211/5060",RemoteAddress="IPV4/UDP/192.168.5.161/5060",UsingPassword="1"` that must be eliminated because are not useful. https://github.com/nethesis/dev/issues/5291
- [x] Systemd problem

  - [x]  test: try `loginctl enable-linger asterisk` command on affected system https://github.com/NethServer/dev/issues/5412

- [X] ~~Cel log management~~
- [X] ~~increment console default verbosity~~ Asterisk 13 ignore debug option in configuration file
- [X] ~~Add NethHotel 14 as a yum group~~
- [x] https://github.com/NethServer/dev/issues/5369
- [X] ~~NethCQR: restore the correct order of the page of the module~~ new order is better than the older