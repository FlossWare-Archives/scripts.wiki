# operatingSystem/rhel/subscriptionManager
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/rhel/subscriptionManager) uses the [register](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/rhel/subscriptionManager/register) and [repos](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/rhel/subscriptionManager/repos) roles to enable the RHEL SubscriptionManager.

## Variables
None

## Sub Roles

### operatingSystem/rhel/subscriptionManager/register
This [role](https://github.com/FlossWare/scripts/blob/master/ansible/redhat/roles/operatingSystem/rhel/subscriptionManager/register/defaults/main.yml) will first attempt to unsubscribe and then resubscribe using the Subscription Manager.

#### Variables

##### Required
* rhel_rhn_user: the RHN user.
* rhel_rhn_password:  the password.

##### Optional
* rhel_rhn_pool: if provided, will be the pool subscribed to (not auto attached).

### operatingSystem/rhel/subscriptionManager/repos
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/operatingSystem/rhel/subscriptionManager/repos) will first disable all repos and then enable the ones denoted in the variable ```repos```.

#### Variables

##### Optional
* repos:  by default this will contain the children ```rhel-7-server-rpms```, ```rhel-7-server-extras-rpms``` and ```rhel-7-server-optional-rpms```.