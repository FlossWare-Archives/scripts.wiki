# Cobbler
This page will describe how to use the ```cobbler-util.sh``` script.  A good example can be found in my [personal git repo] (https://github.com/sfloess/scripts/blob/master/bash/cobbler.sh).

## Adjusting ksmeta
```bash
cobbler-exec distro edit --name="CentOS-7.1-x86_64" --ksmeta="tree=http://@@server@@/cblr/links/CentOS-7.1-x86_64 ${ENTERPISE_KSMETA_DATA}"
```
