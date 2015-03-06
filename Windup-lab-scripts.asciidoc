Semi-automated installation script (for Linux)

[source:bash]
--------------------------------------------------------------------------------------------
## Check if installed
HAS_MVN=$(echo $((`mvn -v > /dev/null ; echo $?` == 0)) )

##  Download
wget -bc http://download.netbeans.org/netbeans/8.0.2/final/bundles/netbeans-8.0.2-javase-linux.sh & echo $! > nb.pid
wget ftp://mirror.reverse.net/pub/apache/maven/maven-3/3.2.5/binaries/apache-maven-3.2.5-bin.zip  & echo $! > mvn.pid
git clone git@github.com:windup/windup.git windup  & echo $! > windup.pid
git clone git@github.com:windup/windup-quickstarts.git  & echo $! > windup-qs.pid
wait $(<nb.pid) $(<mvn.pid) $(<windup.pid) $(<windup-qs.pid) 
rm nb.pid mvn.pid windup.pid

##  Install
chmod +x netbeans-8.0.2-javase-linux.sh
./netbeans-8.0.2-javase-linux.sh --silent & echo $! > nb.pid

##  Maven 3.2.5+
mvn -v > /dev/null
if [ ! $HAS_MVN ] ; then
  unzip apache-maven-3.2.5-bin.zip  & echo $! > mvn.pid
  MVN=$PWD/apache-maven-3.2.5/bin/mvn
fi

##  Windup
#firefox https://github.com/windup/windup
cd windup/
$MVN install -DskipTests  & echo $! > windup.pid
cd ..

##  Windup QuickStarts
#firefox https://github.com/windup/windup-quickstarts
cd windup-quickstarts/
$MVN install -DskipTests  & echo $! > windup-qs.pid
cd ..

wait $(<nb.pid) $(<mvn.pid) $(<windup.pid) $(<windup-qs.pid)
--------------------------------------------------------------------------------------------



== Bash snipptes


[source:bash]
--------------------------------------------------------------------------------------------
##  Java 8 download
firefox http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html &


##  NetBeans IDE
wget -bc http://download.netbeans.org/netbeans/8.0.2/final/bundles/netbeans-8.0.2-javase-linux.sh & echo
chmod +x netbeans-8.0.2-javase-linux.sh
bash ./netbeans-8.0.2-javase-linux.sh 

##  Maven 3.2.5+
mvn -v
wget ftp://mirror.reverse.net/pub/apache/maven/maven-3/3.2.5/binaries/apache-maven-3.2.5-bin.zip
unzip apache-maven-3.2.5-bin.zip
MVN=$PWD/apache-maven-3.2.5/bin/mvn

##  Windup
firefox https://github.com/windup/windup
git co git@github.com:windup/windup.git
git clone git@github.com:windup/windup.git windup
cd windup/
mvn install -DskipTests
cd ..

##  Windup QuickStarts
firefox https://github.com/windup/windup-quickstarts
git clone git@github.com:windup/windup-quickstarts.git
cd windup-quickstarts/
$MVN install -DskipTests
cd ..

##  Windup Example ruleset
mkdir windup-demo
cd windup-demo
--------------------------------------------------------------------------------------------

