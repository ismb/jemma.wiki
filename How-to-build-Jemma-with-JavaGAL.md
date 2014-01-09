First of all, make sure you have a fresh and clean local copy of JEMMA

	git pull
	mvn clean

Then modify the parent pom.xml, in the section "Modules": uncomment jemma.osgi.javagal and jemma.osgi.javagal.rest and comment jemma.osgi.device.zgd and jemma.osgi.zgd. The result should be similar to the code shown below:

         <modules>
                <module>jemma.launch</module>
                <module>jemma.osgi.ah.hac.lib</module>
                <module>jemma.osgi.ah.configurator</module>
                <module>jemma.osgi.utils</module>
                <module>jemma.osgi.ah.m2m.device</module>
                <module>jemma.osgi.ah.hac</module>
                <module>jemma.osgi.ah.hap.client</module>
                <module>jemma.osgi.ah.upnp.energyathome</module>
                <module>jemma.osgi.ah.io</module>
                <module>jemma.osgi.javagal</module>
                <module>jemma.osgi.javagal.rest</module>
                <!--<module>jemma.osgi.device.zgd</module>-->
                <module>jemma.osgi.ah.felix.console.web</module>
                <!--<module>jemma.osgi.zgd</module>-->
                <module>jemma.osgi.ah.energyathome</module>
                <module>jemma.osgi.ah.greenathome</module>
                <module>jemma.osgi.ah.webui.base</module>
                <module>jemma.osgi.ah.webui.energyathome</module>
                <module>jemma.osgi.ah.adapter.http</module>
                <module>jemma.osgi.ah.app</module>
                <module>jemma.osgi.ah.zigbee</module>
                <module>jemma.osgi.ah.zigbee.appliances.generic</module>
                <module>Distribution</module>
        </modules>


The target platform and the eclipse projects will be generated according to the Java GAL requirements.

