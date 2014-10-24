## Installation of the EOS Diamond Bundle
### Setting up the CERN YUM repository
Create the file `/etc/yum.repos.d/diamond.repo `
```[eos-diamond]
name=EOS Diamond 0.5 Version
baseurl=http://eos.cern.ch/rpms/eos-diamond/slc-6-x86_64/
gpgcheck=0
enabled=1
```
### Install required packages
```
yum install -y xrootd4 radosfs librados2opt xrootd-diamond-ofs xrootd-rados-oss xrootd-auth-change-uid
```

