Howto: run Jemma with Flexkey and Flexplug on your own Raspberry Pi
===================================================================

Follow istructions below to properly setup your enviroment. At the moment Jemma is tested with [Flexkey and Flexplug by FlexGrid](http://www.flexgrid.it/eng/prodotti.html), [Raspbian](http://www.raspbian.org/RaspbianImages) and Java8.

##Setting up Java8

###Get Java8
Visit [this page](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-arm-downloads-2187472.html), click to Accept License Agreement and download jdk-8-linux-arm-vfp-hflt.tar.gz for Linux ARM v6/v7 Hard Float ABI.

###Install Java8
Log-in Raspberry Pi, run the command for extracting jdk-8u6-linux-arm-vfp-hflt.tar.gz to /opt directory  
`sudo tar zxvf jdk-8u6-linux-arm-vfp-hflt.tar.gz -C /opt`  

Set default java and javac to the new installed jdk8.  
`sudo update-alternatives –install /usr/bin/javac javac /opt/jdk1.8.0/bin/javac 1`  
`sudo update-alternatives –install /usr/bin/java java /opt/jdk1.8.0/bin/java 1`   
`sudo update-alternatives –config javac`   
`sudo update-alternatives –config java`   
After all, verify with the commands with -verion option.   
`java -version`   
`javac -version`   
