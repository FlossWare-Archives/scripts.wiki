# common/email/server/postfix
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/common/email/server/postfix) will install/configure [postfix] (http://www.postfix.org) for sending/receiving email.
The variables denoted below are the same name/values one uses to configure postfix.  However, those are preceded with *postfix_*.

## Variables

### Optional
* postfix_myhostname
* postfix_mydomain
* postfix_mydestination 

### Required
* postfix_myorigin
* postfix_proxy_interfaces
* postfix_relayhost