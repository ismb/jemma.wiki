***Warning***: the following page is deprecated, visit [this page](Running-JEMMA-release-with-a-FlexKey) for an updated version

Howto: run Jemma with Flexkey and Flexplug on your own PC
============================================================

In order for JEMMA to properly obtain data from zigbee device, the Gateway Abstraction Layer must be downloaded and executed on your pc. Follow instructions below to properly setup your environment. At the moment, JEMMA is tested with [Flexkey and Flexplug by FlexGrid](http://www.flexgrid.it/eng/prodotti.html).

##Setting up Gateway Abstration Layer

###Get GAL

Dowlnoad Gateway Abstraction Layer for your Linux and Windows from [here](http://130.192.85.149:8888/gal-linux-win-5.3.15.zip)

##Running GAL
Connect the FlexKey to your pc, wait for your OS to detect and instantiate a proper driver for it.
Run the GAL launching _start.sh_ (on Linux) or _start COM3.bat_ (on Windows).

##Jemma execution

###Get Jemma

Download Jemma Binary distribution for windows and linux from [here](https://github.com/ismb/jemma/releases/download/v0.0.1/jemma-0.0.1.zip) and unpack it.

###Running Jemma

You can run JEMMA by executing *start_jemma.sh* (on Linux) or *start_jemma.bat* (on Windows).

Now open your browser and visit the page **[http://localhost:8080/system/console/ah](http://localhost:8080/system/console/ah)**. You can login with these credentials:

	user: admin
	password:admin

**NOTE:** you can edit both port and credentials of felix web console by editing the file *configuration/config.ini* in the JEMMA distribution.

On this felix webconsole tab will let you interact with ZigBee plugs and appliances. This GUI will also let you interact with the ZigBee network to install appliances and associate plugs.


