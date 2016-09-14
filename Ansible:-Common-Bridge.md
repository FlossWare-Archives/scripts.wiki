# common/bridge
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/common/bridge) will install and setup an ethernet bridge.

An ```/etc/sysconfig/ifcfg-[bridge_name]``` will be created for you and assigned to ethernet adapter as well as enabling packet forwarding.

## Variables

### Optional
* bridge_interface:  defaults to ```ansible_default_ipv4.interface```
* bridge_name:  defaults to ```bridge0```