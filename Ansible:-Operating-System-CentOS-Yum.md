# operatingSystem/centos/yum
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum) use the following roles to enable CentOS yum repositories:
* [centosplus](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum/centosplus)
* [extras](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum/extras)
* [updates](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum/updates)

## Variables
None

## Sub Roles

### operatingSystem/centos/yum/centosplus
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum/centosplus) enables the CentOS ```centosplus``` repo.  Additionally it uses the [yum](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum) role for ```yum-config-manager``` to enable the repo.

#### Variables
None

### operatingSystem/centos/yum/extras
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum/extras) enables the CentOS ```extras``` repo.  Additionally it uses the [yum](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum) role for ```yum-config-manager``` to enable the repo.

#### Variables
None

### operatingSystem/centos/yum/updates
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum/updates) enables the CentOS ```updates``` repo.  Additionally it uses the [yum](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/centos/yum) role for ```yum-config-manager``` to enable the repo.

#### Variables
None