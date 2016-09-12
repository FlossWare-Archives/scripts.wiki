# cloud/cobbler
This [role](https://github.com/FlossWare/scripts/tree/master/ansible/redhat/roles/cloud/cobbler) will setup cobbler, installing and configuring it.  *Please note:  Apache will also be installed.*

## Variables

### /etc/cobbler/modules.conf.j2
The variables defiend below correspond to the sections defined in the modules.conf file and are default to the following values.  We are preceeding each variable to represent those sections with *cobbler_*.

* cobbler_authentication = *authn_configfile*
* cobbler_authorization = *authz_allowall*
* cobbler_dns = *manage_bind*
* cobbler_dhcp = *manage_isc*
* cobbler_tftpd = *manage_in_tftpd*

### /etc/cobbler/users.digest.j2
For the users.digest file,
* cobbler_htdigest_user - if defined assumes our htdigest user value.
* cobbler_htdigest_md5 - if defined assumes our htdigest MD5 value.