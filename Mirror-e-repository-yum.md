# Mirror 
La pubblicazione degli rpm sui repository yum avviene in due fase:

1. il pacchetto viene pubblicato sul master mirror
2. ad intervalli regolari, i mirorr vengono sincronizzati con i master mirror

Esistono due master mirror:

- **packages.nethserver.org**: master mirror community
- **packages.nethesis.it**: master mirror enterprise

L'accesso ad entrambi i master mirror è strettamente regolato.
Si veda:

- https://github.com/nethesis/ansible-nethinfra
- https://github.com/nethesis/ansible-nethinfra/blob/master/docs/pkg.md

## Repository community

Gli RPM vengono pubblicati su packages.nethserver.org e sono subito accessibili da chiunque.
Solitamente i mirror sono completamente sincronizzati nel giro di 12 ore.

*Eccezione*: il repository nethserver-testing è sempre accedibile dal master mirror quindi non è necessario attendere che i mirror siano sincronizzati.

Come creare un mirror community: http://community.nethserver.org/t/how-to-create-your-own-nethserver-mirror/344

Accesso HTTP: http://packages.nethserver.org/nethserver/

## Repository enterprise

Gli RPM vengono pubblicati su packages.nethesis.it e sono accessibili solo da Nethesis (vedi sotto).
Il mirror pubblico viene sincronizzato una volta al giorno, di notte

Accesso HTTP: http://packages.nethesis.it/nethserver/enterprise/


### Accesso master mirror enterprise

Configurazione repository enterprise accedibili **solo** dalla rete di Nethesis senza la necessità di registrare il server.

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

## Calendario settimanale aggiornamenti automatici

| tier | day | coverage |
|---|---|---|
| base | Tue | 5% |
| t1 | Wed | 15% |
| t2 | Thu | 30% |
| t3 | Fri | 50% |

Per maggiori dettagli vedere la documentazione di [packages.nethesis.it](https://github.com/nethesis/ansible-nethinfra/blob/master/docs/pkg.md#automated-enterprise-repositories-maintenance-schedule).

## FAQ

**A.** Se uno sviluppatore pubblica un pacchetto su nethserver-testing (community) quando è disponibile per il cliente?

**R.** Subito direttamente da *packages.nethserver.org*, abilitando esplicitamente il repository nethserver-testing.

-----

**A.**  Se uno sviluppatore pubblica un pacchetto su nethserver-updates (community) quando è disponibile per il cliente?

**R.** Subito dai mirror community, abilitando esplicitamente il repository nethserver-updates; altrimenti dalla settimana successiva, secondo il calendario settimanale.

-----

**A.**  Se uno sviluppatore pubblica un pacchetto su un repository enterprise (testing, updates, upgrades)  quando è disponibile per il cliente **come aggiornamento manuale**?

**R.** Il giorno dopo, da *update.nethesis.it*.

-----

**A.**  Se uno sviluppatore pubblica un aggiornamento su nethesis-upgrades, quando sarà disponibile **come aggiornamento automatico** per il cliente?

**R.** Se spostato (manualmente) in nethesis-updates durante il lunedì, l'aggiornamento sarà disponibile a partire da martedì notte in modo progressivo fino a venerdì notte, secondo il calendario settimanale.


# Processo di rilascio

Il processo di rilascio vale per **tutti** i progetti.

Golden rules:

- NON si rilascia nulla senza documentazione
- Quando si rilasciano minor release di un software, non si possono eliminare feature

**Leggere** il manuale dello sviluppatore: http://docs.nethserver.org/projects/nethserver-devel/en/latest/ (particolare attenzione al capitolo sul processo).
Se qualcosa non è presente nel manuale, chiedere a Davide P, Filippo o Giacomo.

Quando i pacchetti sono stati verificati e la documentazione è pronta:

- lo sviluppatore scrive le release notes ed invia una mail a tecnici@nethesis.it (opzionale)
- l'incaricato della newsletter si occupa di preparare la newsletter
- i pacchetti vengono rilasciati insieme alla newsletter, nel frattempo restano su testing o su upgrades
- il responsabile del progetto ha il compito di revisionare la documentazione per i rivenditori
- bugfix e release minori sono esclusi da questo processo 