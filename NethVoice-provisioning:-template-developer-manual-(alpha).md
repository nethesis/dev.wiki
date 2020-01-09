When adding a new brand and model to Tancredi, you have to create different files:

## A pattern file
   a pattern file contains patterns that allows to recognise scope id and template from the name of the requested file. For instance, snome pattern file contains three different sections: one for the general file, common for all snom phones, one model generic file, one that is specific for each phone
   in each section there is a "pattern" variable, that contains a regular expression that match the requested file name. If the pattern match, the "scope-id" variable contains the name of the scope to use. In this field it's possible to use the regular expression matches variables.
   Finally, the template variable contains the name of the variable that contains the template file name. the file name will be found into the phone scope, and its name will be into this variable

```
[snom-MODEL]
pattern = "snom([D]{0,1}[0-9]{3})\.htm"
scopeid = "snom-$1"
template = "model_template"
[snom-MODEL-MAC_ADDRESS]
pattern = "snom([D]{0,1}[0-9]{3})-([A-F0-9]{2})([A-F0-9]{2})([A-F0-9]{2})([A-F0-9]{2})([A-F0-9]{2})([A-F0-9]{2})\.htm"
scopeid = "$2-$3-$4-$5-$6-$7"
template = "model_mac_template"
[snom-general]
pattern = "general\.xml"
scopeid = "globals"
template = "general_template"
```

if a phone request a file named "snomD750.htm" it will match the first section pattern "snom([D]{0,1}[0-9]{3})\.htm". scopeid will be snom-D750 and the name of the template to use will be stored into "model_template" variable into phone scope

## Scope file
The scope file contains the default variables for the model. It inherits variables from globals scope and will be inherited from mac address specific scope file.

## Template files
template files can be found in data/templates directory. Tancredi uses Twig 1 as templating language, see documentation here https://twig.symfony.com/doc/1.x/

Sometime, a variable needs to be translated, for instance Snom uses localized name for languages: "Italiano" instead of "Italian". Those translations are done with a Twig macro in a file included (snom-includes.twig) into Snom template file (snom-MODEL-MAC_ADDRESS.tmpl). translated language is retrieved into template calling macro snom.language(language)

## Variables

Variable names must be the same used by interface and templates. Here there's the list of used variables and a brief description where needed

admin_mode

admin_mode_password

call_waiting

date_format

defaultringer

displayname_line_1

displayname_line_2

dkey_conf

dkey_directory

dkey_dnd

dkey_help

dkey_hold

dkey_label_page_next

dkey_record

dkey_redial

dkey_retrieve

dkey_snom

dkey_transfer

gui_fkey1

gui_fkey2

gui_fkey3

gui_fkey4

http_pass

ldap_base

ldap_name_attr

ldap_name_display

ldap_name_filter

ldap_number_attr

ldap_number_filter

ldap_port

ldap_server

mac

secret_line_1

server_host_line_1

server_ip_1

language

timezone

svlan_id

svlan_qos

time_24_format

token

tones_scheme

username_line_1

vlan_pc_id

vlan_pc_priority

vlan_port_tagging
