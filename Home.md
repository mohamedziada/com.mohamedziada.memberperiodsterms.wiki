Welcome to the com.mohamedziada.memberperiodsterms wiki!

[Reference](https://docs.civicrm.org/dev/en/master/extensions)

## Create CiviCRM extension
* civix generate:module com.mohamedziada.memberperiodsterms
* cd com.mohamedziada.memberperiodsterms   
* civix generate:page MembershipPeriods civicrm/membership_periods

## Add a database upgrader, installer and uninstaller
* create a class for managing database upgrades. `civix generate:upgrader`

## Add a hook function
* CiviCRM hook functions allow extensions to run extra logic as part of the normal CiviCRM processing. 

