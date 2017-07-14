Welcome to the com.mohamedziada.memberperiodsterms wiki!

[Reference](https://docs.civicrm.org/dev/en/master/extensions)

[Membership](https://docs.civicrm.org/user/en/stable/membership/what-is-civimember/)

[The CiviCRM API](https://docs.civicrm.org/dev/en/master/api/)

## Create CiviCRM extension
* civix generate:module com.mohamedziada.memberperiodsterms
* cd com.mohamedziada.memberperiodsterms   
* civix generate:page MembershipPeriods civicrm/membership_periods

## Add a database upgrader, installer and uninstaller
* create a class for managing database upgrades. `civix generate:upgrader`
* * add functions to CRM_Memberperiodsterms_Upgrader 

## Add a hook function
* CiviCRM hook functions allow extensions to run extra logic as part of the normal CiviCRM processing. 

