Windup team has a Jenkins instance on OpenStack.
This is the description of how to set it up.

* Instance size: c3.mxlarge or bigger
* System: RHEL 7 GA Guest

0. Get a RHN account. Your organization should give you one.
1. Add your keys to OpenStack
2. Login to the machine - user is `cloud-user`
3. `subscription-manager register --auto-attach`
4. `subscription-manager repos` - pick some repo(s) to use.
5. 
```
subscription-manager repos --enable=rhel-7-server-htb-rpms
subscription-manager repos --enable=rhel-7-server-optional-rpms
subscription-manager repos --enable=rhel-7-server-rpms/7Server
subscription-manager repos --enable=rhel-7-server-rt-beta-rpms
subscription-manager repos --enable=rhel-7-server-rt-htb-rpms
subscription-manager repos --enable=rhel-7-server-rt-rpms
subscription-manager repos --enable=rhel-ha-for-rhel-7-server-eus-rpms
subscription-manager repos --enable=rhel-ha-for-rhel-7-server-htb-rpms
subscription-manager repos --enable=rhel-ha-for-rhel-7-server-rpms
subscription-manager repos --enable=rhel-lb-for-rhel-7-server-htb-rpms
subscription-manager repos --enable=rhel-rs-for-rhel-7-server-eus-rpms
subscription-manager repos --enable=rhel-rs-for-rhel-7-server-htb-rpms
subscription-manager repos --enable=rhel-rs-for-rhel-7-server-rpms
subscription-manager repos --enable=rhel-sap-for-rhel-7-server-rpms
```