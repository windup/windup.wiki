Windup team has a Jenkins instance on OpenStack.
This is the description of how to set it up.

* Instance size: c3.mxlarge or bigger
* System: RHEL 7 GA Guest

0. Get a RHN account. Your organization should give you one.
1. Add your keys to OpenStack
2. Login to the machine - user is `cloud-user`
2. `sudo su -`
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

yum install -y java-1.7.0-openjdk java-1.7.0-openjdk-devel
yum install -y wget git unzip mc lsof

subscription-manager repos \
--enable  rhel-server-7-ose-beta-rpms \
--enable jb-eap-6.3-for-rhel-7-server-source-rpms  \
--enable jb-eap-6-for-rhel-7-server-source-rpms  \
--enable jb-ews-2-for-rhel-7-server-rpms

yum update -y

wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
yum install -y jenkins
```
6. `service jenkins start` # or stop or restart
7. Install Maven 3.2.5
```
wget http://apache.miloslavbrada.cz/maven/maven-3/3.3.1/binaries/apache-maven-3.3.1-bin.zip
unzip -q apache-maven-3.3.1-bin.zip
mkdir /sw
mv apache-maven-3.3.1 /sw/maven-3.3.1
ln -s /sw/maven-3.3.1/bin/mvn /usr/bin/mvn
``` 