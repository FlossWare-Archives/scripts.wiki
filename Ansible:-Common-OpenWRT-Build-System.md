# common/openWrtBuildSystem
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/common/openWrtBuildSystem) will setup the necessary libraries to provide an OpenWRT build system.  Additionally, it installs the [epel](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/common/yum/epel) repo.  Information on installation was gleaned from the OpenWRT site [here](https://wiki.openwrt.org/doc/howto/buildroot.exigence).

## Variables
### Optional
* branch:  The git branch to checkout.  Defaults to ```chaos_calmer```.
* dest: The location to checkout the git repo.  Defaults to ```/root/openwrt```.