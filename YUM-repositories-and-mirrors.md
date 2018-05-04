# Mirror

RPM publication on YUM repositories is organized into 2 phases:

1. the package is uploaded to the master mirror
2. at regular intervals, the mirrors are synced with master mirrors

There are 2 master mirrors:

- **packages.nethserver.org**: Community master mirror
- **packages.nethesis.it**: Enterprise master mirror

Access to master mirrors is strictly regulated. See:

- https://github.com/nethesis/ansible-nethinfra
- https://github.com/nethesis/ansible-nethinfra/blob/master/docs/pkg.md

## Community repositories

RPMs are published to `packages.nethserver.org` and are instantly accessible to anyone.

As *exception*, the `nethserver-testing` is not mirrored.

How to create a mirror: http://community.nethserver.org/t/how-to-create-your-own-nethserver-mirror/344

HTTP access: http://packages.nethserver.org/nethserver/

## Enterprise repositories

RPMs are published to `packages.nethesis.it` and are directly accessible only from Nethesis (see below).
The public mirror is synced overnight, once a day

HTTP access: http://packages.nethesis.it/nethserver/enterprise/


### Access to Enterprise master mirror

Enterprise repositories are directly accessible only to Nethesis network without using server registration key.

```
cat > /etc/yum.repos.d/neth_install.repo << EOF

[nethesis-updates]
name=Nethesis - updates
baseurl=http://packages.nethesis.it/nethserver/enterprise/\$releasever/nethesis-updates/\$basearch
gpgcheck=0
enablegroups=1
enabled=1
http_caching=none

[nethesis-upgrades]
name=Nethesis - upgrades
baseurl=http://packages.nethesis.it/nethserver/enterprise/\$releasever/nethesis-upgrades/\$basearch
gpgcheck=0
enablegroups=1
enabled=1
http_caching=none

[nethesis-testing]
name=Nethesis - testing
baseurl=http://packages.nethesis.it/nethserver/enterprise/\$releasever/nethesis-testing/\$basearch
gpgcheck=0
enablegroups=0
enabled=1
http_caching=none

EOF
```

## Calendar of weekly automatic updates

| tier | day | coverage |
|---|---|---|
| base | Tue | 5% |
| t1 | Wed | 15% |
| t2 | Thu | 30% |
| t3 | Fri | 50% |

More info available at [packages.nethesis.it](https://github.com/nethesis/ansible-nethinfra/blob/master/docs/pkg.md#automated-enterprise-repositories-maintenance-schedule).

## FAQ

**Q.** If a developer releases a packages inside `nethserver-testing`, when the package will be available to users?
**A.** Immediately from *packages.nethserver.org*, by enabling `nethserver-testing` repository in the machine.

-----

**Q.**  If a developer releases a packages inside `nethserver-updates` (community), when the package will be available to users?

**A.**  Immediately from community mirror, by enabling `nethserver-updates` repository in the machine; otherwise since the next week, accordingly to above automatic calendar

-----

**A.**  Se uno sviluppatore pubblica un pacchetto su un repository enterprise (testing, updates, upgrades)  quando è disponibile per il cliente **come aggiornamento manuale**?

**R.** Il giorno dopo, da *update.nethesis.it*.

-----

**A.**  Se uno sviluppatore pubblica un aggiornamento su nethesis-upgrades, quando sarà disponibile **come aggiornamento automatico** per il cliente?

**R.** Se spostato (manualmente) in nethesis-updates durante il lunedì, l'aggiornamento sarà disponibile a partire da martedì notte in modo progressivo fino a venerdì notte, secondo il calendario settimanale.


