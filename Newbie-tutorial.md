# Company accounts

* Ask an administrator to create a new account on NethService
* Ask an administrator to create a new DHCP reservation on NethSecurity
* Ask an administrator to create a new account at https://mattermost.nethesis.it
* Ask an administrator to create a new account at https://helpdesk.nethesis.it
* Ask an administrator to create a new account at https://my.nethesis.it
* Access Nethesis Telegram group (Italian only)

See also: [Nuovo collaboratore](http://helpdesk.nethesis.it/support/solutions/articles/3000063803-nuovo-collaboratore)

# Prepare your workstation

* Install Fedora or another Linux distribution
* Access your webmail: https://nethservice.nethesis.it/webmail or https://nethservice.nethesis.it/webtop
* If needed, configure a local mail client (Evolution, Thunderbird)
* Install a text editor: you need to know vim basics (http://vim.wikia.com/wiki/Tutorial)
* Generate SSH keys: ``ssh-keygen``

## Virtual machines

Virtual machines are used to develop and test software.

Prepare a NethServer VM inside your workstation:

* Enable virtualization inside the BIOS
* Install a virtual machine engine. For KVM:
 ``sudo dnf install libvirt-daemon-kvm``
* Download NethServer ISO from http://www.nethserver.org
* Install NethServer and play with it


# Git & Co.

All code must be saved under a Git repository, see [Reporting bugs and tracking new features (Enterprise vs Community)](Reporting-bugs-and-tracking-new-features)

Then: 

* Create a GitHub account
* Ask an administrator to add your account under NethServer and/or Nethesis organizations


## How to create a pull request

See https://guides.github.com/introduction/flow/

Some common commands for creating pull request:
* ``git checkout -b newbranch``
* ``git status``
* ``git add``
* ``git diff``
* ``git commit``
* ``git log``
* ``git push origin newbranch``


How to modify wrong commits:

* ``git rm``    
* ``git remote (-v)``
* ``git branch (-r)``
* ``git log -p``
* ``git log --stat``
* ``git log --graph --all``
* ``git checkout -- <nomefile>``
* ``git commit --amend``
* ``git commit --fixup <commithash>``
* ``git rebase -i <master>``
* ``git push origin -f <nomebranch>``

Align local branch to a the upstream one:

* ``git remote add upstream <linkbranchupstream>``
* ``git checkout master``
* ``git pull upstream master``
* ``git checkout <branchmodifiche>``
* ``git rebase master``
* ``git checkout master``
* ``git merge <branchmodifiche>``
* **``git pull -r origin master``**
* Fix conflicts
* ``git push -f origin <nomebranchdestinazione>``
* [HowTo - Update forked Repository](http://stackoverflow.com/questions/7244321/how-do-i-update-a-github-forked-repository)


# Essentials bash commands

* ``CTRL+A CTRL+E CTRL+B CTRL+F`` 
* ``CTRL+R``
* ``mkdir``
* ``pwd``
* ``history (-a)``
* ``tail (-f)``
* ``head``
* ``ls ((-l) = ll)``
* ``find <x> - type f``
* ``find -(i)name '...'``
* ``cd``
* ``cat (-n)``
* ``rpm``
* ``cp``
* ``scp``
* ``diff (-u)``
* ``rm (-r)``
* ``ln -s``
* ``mv``
* ``cp``
* ``mkdir``
* ``chown``
* ``chmod``
* ``less``
* [Linux Shortcuts and Commands](http://www.unixguide.net/linux/linuxshortcuts.shtml)


## Other useful commands

* ``logrotate (-f)`` 
* ``weekly-report (-w)``
* ``sed -i s/<from>/<to>/g <dir>``
* ``curl -v -x $(hostname):3128 <website>``
* ``grep``
* ``config set <servicName> service status enabled TCPPort <port1>,<port2> access green,red``
* ``signal-event runlevel-adjust; signal-event firewall-adjust``


# Building RPMs

* [RPM package rules](http://docs.nethserver.org/projects/nethserver-devel/en/v7/rpm_rules.html)
* [Building RPMS](http://docs.nethserver.org/projects/nethserver-devel/en/v7/building_rpms.html#buildrpm-section)


# Things to know

* [Regular expressions in PERL](https://it.wikibooks.org/wiki/Perl/Espressioni_regolari)
* [NethServer - Actions and events](http://docs.nethserver.org/projects/nethserver-devel/en/v7/events.html)
* [ProstgreSQL](https://www.postgresql.org/docs/9.4/static/tutorial-install.html)
* [MySQL](https://dev.mysql.com/doc/refman/5.7/en/introduction.html)
* [Networking: Gateway, DNS, Netmask ](https://migliorsoftware.wordpress.com/2015/04/24/indirizzo-ip-subnet-mask-gateway-cosa-sono/)
* [RPM .spec](http://ftp.rpm.org/max-rpm/ch-rpm-inside.html)
* [QA/Testing Team basic](http://docs.nethserver.org/projects/nethserver-devel/en/v7/building_rpms.html#buildrpm-section)
* [CIDR notations](http://docs.nethserver.org/projects/nethserver-devel/en/v7/building_rpms.html#buildrpm-section)
http://www.dis.uniroma1.it/~ficarola/notazione-cidr/ , [Tool CIDR](https://www.httplab.it/ipcalc.php)
* [Cordova & Plugins](https://cordova.apache.org/)
* [PHP Rest - Slim](https://www.slimframework.com/)
* [AngularJS](https://docs.angularjs.org/api) - [Yeoman](https://github.com/yeoman/generator-angular#readme)
* [NodeJS](https://nodejs.org/en/) - [Express](http://expressjs.com/it/) - [API](https://github.com/edospadoni/travelmap-api)
* https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control


