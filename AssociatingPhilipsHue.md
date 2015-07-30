Tutorial: Associating a Philips Hue Lamp with JEMMA
===================================================

(under construction)


<!--
<pre>
# How to associate a Philips Hue Lightbulb or Strip with JEMMA

# What do you need

- A running/configured JEMMA installation (e.g. on a Gateway)
- A FlexKey (i.e. ZigBee dongle)

# Steps

Note: we assume that the running JEMMA installation is available at the <rtsm-local-hag> IP Address.

## Preparing the gateway for association

- On a browser you should open on separate tabs:
	- the [JEMMA GUI](http://rtsm-local-hag/demo/index.html)
	- the [webconsole](http://rtsm-local-hag/system/console)
	- (If you havn't changed the default settings the user/pass will be admin/admin)


## Using your PC to dis-associate the Philips Hue

By default, the Philips Hue I bought came associated with its default gateway. Since I want to control it from JEMMA, I first need to de-associate it. In order to do it I used my PC, following these steps:

- Download a stable binary version of JEMMA from the [releases page](https://github.com/ismb/jemma/releases). In our case we used the [0.9 version](https://github.com/ismb/jemma/releases/download/0.9/jemma-bin-0.9.zip).
- Un-pack it and start it with a FlexKey dongle inserted in the PC.
- Give it around 1 minute to start up and the on a browser open the local [ZigBee JavaGAL GUI](http://localhost:8080/zigbee/home.html)
- From "advanced controls" you can use the "Reset Philps Hue" feature, which will hunt for the Philips Hue lamp on all the ZigBee channels, and reset it.
- When the Lamp blinks red, you can stop the local JEMMA installation and close the tab: the lamp will now try to associate to a new network

## Associate the lamp to your network

- On the [JEMMA GUI](http://rtsm-local-hag/demo/index.html) tab click:
	- Configurations (Configurazioni in the italian version)
	- Devices (Dispositivi in the italian version)
	- Add new devices (Aggiungi dispositivo  in the italian version)
- On the [webconsole](http://rtsm-local-hag/system/console) tab click:
	- Main - AH
	- "go to installing appliances"
	- Open network
- Switch back to the [JEMMA GUI](http://rtsm-local-hag/demo/index.html) tab
- After a few minutes, the "waiting for new devices" sign should change to "new device found - do you want to configure it ?"
- Click "yes" and fill-in the required information about the device
- Your lamp is now connected to JEMMA!
</pre>
-->
