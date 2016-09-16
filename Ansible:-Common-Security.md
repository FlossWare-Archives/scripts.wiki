# common/security
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/common/security) simply uses the [firewalld](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/common/security/firewalld) and [selinux](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/common/security/selinux) roles to represent security.

## Variables
None

## Sub Roles

### common/security/firewalld
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/common/security/firewalld) will enable/disable ```firewalld```.

#### Variables

##### Optional
* firewall_state:  defaults to ```stopped```.

### common/security/selinux
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/common/security/selinux) will enable/disabled ```selinux```.

#### Variables

##### Optional
* selinux_state:  defaults to ```disabled```.