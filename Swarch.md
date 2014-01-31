### 1. [jemma.osgi.zgd]

######################################################	
[1.] - #Bundle name [jemma.osgi.zgd]
	- Declarative Service (OSGI-INF)
		1. EquinoxZgdCommandProvider 
			Used to extend the command lines for OSGi (ZigBee Gateway commands)
		2. GatewayActivator
			Manage and Register The  GatewayInterface.
			Configuration Parameters
				1. PROP_ZGD_BIND_DEVICE_NAME = "it.telecomitalia.zgd.bind-device"
				2. jgal.debug
				3. zgd.port
				4. GATEWAY_ROOT_URI
				5. osgi.command.scope
				
	- Activator Services  (registerService)
		1. GatewayInterface 
			Endpoint for Interacting with the GAL device like Events, Nodes, Discovery.
			
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		1. Gateway Interface
		2. iGAL
		
	- Configuration Parameters
		- GatewayProperties 
			 1.  GATEWAY_NAMESPACE = "it.telecomitalia.zgd.gateway-namespace"
			 2.  REST_NAMESPACE = "it.telecomitalia.zgd.rest-namespace"
			 3.  GATEWAY_NAMESPACE_PREFIX = "it.telecomitalia.zgd.gateway-prefix"
			 4.  REST_NAMESPACE_PREFIX = "it.telecomitalia.zgd.rest-prefix"
			 5.  GATEWAY_ROOT_URI = "it.telecomitalia.zgd.gateway-root"
			 6.  NETWORK_RESOURCES_URI = "it.telecomitalia.zgd.network-resources"
			 7.  LOCAL_PORT = "it.telecomitalia.zgd.local-port"
			 8.  LOCAL_ADDRESS = "it.telecomitalia.zgd.local-address"
			 9.  PUBLIC_ADDRESS_RESOLUTION = "it.telecomitalia.zgd.public-address-resolution"
			 10. USE_PUBLIC_ADDRESS_RESOLUTION = "it.telecomitalia.zgd.use-public-address-resolution"
			 11. FACTORY_IMPLEMENTATION_CLASS = "it.telecomitalia.zgd.factory-implementation-class"
			 12. ENABLE_RESTLET_CONSOLE = "it.telecomitalia.zgd.enable-restlet-console"
			 13. CONNECTION_TIMEOUT = "it.telecomitalia.zgd.connection-timeout"
######################################################			 
			 
[2.] - #Bundle  [jemma.osgi.utils]
	- Declarative Service (OSGI-INF)
		- None
	- Activator
		 1. ExecutorObject
				is used to manage scheduled future Tasks
		 2. DateTimeObject
			Is used to manage the system clock.
	
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		None
	- Configuration Parameters
		None
######################################################		
		
[3.] - #Bundle  [jemma.osgi.javagal]
	- Declarative Service (OSGI-INF)
		- None
	- Activator
		 1. GatewayInterface
				Endpoint for Interacting with the GAL device like Events, Nodes, Discovery.
		 2. GalExtenderProxyFactory
			Is used to manage the system clock.
	
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		None
	- Configuration Parameters
		- GatewayProperties.ZGD_DONGLE_URI_PROP_NAME
		- GatewayProperties.ZGD_DONGLE_SPEED_PROP_NAME
		- GatewayProperties.ZGD_DONGLE_TYPE_PROP_NAME
		- GATEWAY_NAMESPACE = "it.telecomitalia.zgd.gateway-namespace"
        - REST_NAMESPACE = "it.telecomitalia.zgd.rest-namespace"
        - GATEWAY_NAMESPACE_PREFIX = "it.telecomitalia.zgd.gateway-prefix"
        - REST_NAMESPACE_PREFIX = "it.telecomitalia.zgd.rest-prefix"
        - GATEWAY_ROOT_URI = "it.telecomitalia.zgd.gateway-root"
        - NETWORK_RESOURCES_URI = "it.telecomitalia.zgd.network-resources"
        - LOCAL_PORT = "it.telecomitalia.zgd.local-port"
        - LOCAL_ADDRESS = "it.telecomitalia.zgd.local-address"
        - PUBLIC_ADDRESS_RESOLUTION = "it.telecomitalia.zgd.public-address-resolution"
        - USE_PUBLIC_ADDRESS_RESOLUTION = "it.telecomitalia.zgd.use-public-address-resolution"
        - FACTORY_IMPLEMENTATION_CLASS = "it.telecomitalia.zgd.factory-implementation-class"
        - ENABLE_RESTLET_CONSOLE = "it.telecomitalia.zgd.enable-restlet-console"
        - CONNECTION_TIMEOUT = "it.telecomitalia.zgd.connection-timeout"
        - ZGD_DONGLE_URI_PROP_NAME = "zgd.dongle.uri"
        - ZGD_DONGLE_TYPE_PROP_NAME = "zgd.dongle.type"
        - ZGD_DONGLE_SPEED_PROP_NAME = "zgd.dongle.speed"
        - ZGD_DEBUG_PROP_NAME = "zgd.log.debug"
######################################################		
		
[4.] - #Bundle  [jemma.osgi.javagal.rest]
	- Declarative Service (OSGI-INF)
		- None
	- Activator
		None
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		- GatewayInterfaceFactoryTracker [ServiceTracker]
	- Configuration Parameters
		None
######################################################		
		
[5.] - #Bundle [jemma.osgi.device.zgd]
	- Declarative Service (OSGI-INF)
		- GalProcess  
			Spawn the gal process and control it
	- Activator
		- IGal
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		- None
	- Configuration Parameters
		- os.name
		- os.arch
		- ZGD_WSNC_URL_PROP_NAME = "zgd.wsnc.uri"
        - DEFAULT_ZGD_WSNC_URL_PROP = "http://163.162.180.176:8080";
        - ZGD_DONGLE_URI_PROP_NAME = "zgd.dongle.uri"
        - ZGD_DONGLE_TYPE_PROP_NAME = "zgd.dongle.type"
        - ZGD_DONGLE_SPEED_PROP_NAME = "zgd.dongle.speed"
        - ZGD_DEBUG_PROP_NAME = "zgd.log.debug"
        - ZGD_SECURITY_PROP_NAME = "zgd.security"
        - ZGD_SECURITY_WATCHDOG_TIME_NAME = "zgd.watchdog"
        - ZGD_WSNC_ID_PROP_NAME = "zgd.wsnc.id"
        - PROP_ZGD_PORT = "zgd.port"
        - PROP_ZGD_CHANNEL = "zgd.channel"
        - String PROP_ZGD_AUTODISCOVERY = "zgd.autodiscovery"
		- FRAGMENT_BUNDLES_PREFIX = "org.energy_home.jemma.osgi.zgd"
		- DEFAULT_ZGD_DONGLE_TYPE_PROP = "ezsp"
        - DEFAULT_ZGD_DONGLE_SPEED_PROP = 115200
        - DEFAULT_ZGD_SECURITY = true
        - DEFAULT_ZGD_AUTODISCOVERY = true
######################################################		
		
[6.] - #Bundle  [jemma.osgi.ah.zigbee]
	- Declarative Service (OSGI-INF)
		- ZigBeeCommandProvider
			The command lines for ZigBee Network Manager Service 
		- ZigBeeManagerImpl
			The network manager for the Zigbee network and interacts with the GA
	- Activator
		- ZigBeeDevice
		exposing APIs to interact with the device
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		- setNetworkManager [OSGI_INF]
		- org.eclipse.equinox.internal.util.timer.Timer [OSGI_INF]
		- rg.energy_home.jemma.zgd.GatewayInterface
	- Configuration Parameters
		1. osgi.command.scope
		2. GATEWAY_NAMESPACE = "usenvm"
		3. network.type = ZigBee
		4. it.telecomitalia.ah.zigbee.properties
		5. osgi.instance.area
		6. org.osgi.service.device.Constants.DEVICE_CATEGORY,
		7. org.osgi.service.device.Constants.DEVICE_CATEGORY= "ZigBee"
        8. org.osgi.service.device.Constants.DEVICE_SERIAL = ieeeAddr
        9. org.osgi.framework.Constants.SERVICE_PID = ieeeAddr
        10. "zigbee.device.ep.id"
        11. "zigbee.device.profile.id"
        12. "zigbee.device.device.id"
        13. "zigbee.device.eps"
        14. "zigbee.device.eps.number"
		15. igbee.device.manufacturer.id"
######################################################		
		
[7.] - #Bundle  [jemma.osgi.ah.zigbee.appliances.generic]
	- Declarative Service (OSGI-INF)
		- None
	- Activator
		 - None
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		None
	- Configuration Parameters
		None
######################################################		
		
[8.] - #Bundle  [jemma.osgi.ah.webui.energyathome]
	- Declarative Service (OSGI-INF)
		- EnergyAtHome
		a web interface to configure appliances and the entire system
	- Activator
		 - None
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		- HttpService
		- UserAdmin
	- Configuration Parameters
		- service.exported.configs
		- it.telecomitalia.ah.energyathome.auth
		- it.telecomitalia.ah.energyathome.https
		
######################################################		
		
[9.*] - #Bundle  [jemma.osgi.ah.m2m.device]	
- Declarative Service (OSGI-INF)
		- None
	- Activator
		 - M2MDeviceConfigurator
		 - M2MCommandProvider 
			Command line for M2M Device Service
		 - M2MNetworkScl
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		None
	- Configuration Parameters
		None
######################################################		
		
[10.] - #Bundle  [jemma.osgi.ah.io]	
- Declarative Service (OSGI-INF)
		- FlexGatewayButtons
		 state machine to properly handle FlexGateway's leds
		- CedacIO
		- CedacIOConsole
	- Activator
		None
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		- EventAdmin [OSGI_INF]
		- EventHandler [OSGI_INF]
	- Configuration Parameters
		- osgi.command.scope

######################################################		
		
[11.] - #Bundle  [jemma.osgi.ah.hap.client]	
- Declarative Service (OSGI-INF)
		- HapServiceComponent
		- HapProxy
	- Activator
		None
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		- DateTimeService [OSGI_INF]
		- IHapCoreService [OSGI_INF]
		- HttpService [OSGI_INF]
		- M2MNetworkScl [OSGI_INF]
		- IAppliancesProxy [OSGI_INF]
		- IM2MHapService [OSGI_INF]
		- INetworkManager [OSGI_INF]
	- Configuration Parameters
		- 
######################################################		
		
[12.] - #Bundle  [jemma.osgi.ah.hac]	
- Declarative Service (OSGI-INF)
		- CmaCommandProvider
		 Commection Manager Admin Service , Home Automation Core Commands
		- CedacIO
		- CedacIOConsole
	- Activator
		None
	- Refrenced Services (ServiceTracker, getServiceReference or OSGI_INF)
		- IConnectionAdminService [OSGI_INF]
		- EventHandler [OSGI_INF]
	- Configuration Parameters
		- osgi.command.scope
		- osgi.command.descriptio

######################################################














	* 

**This WIKI is Under construction!**
JEMMA will be officially released on Oct. 15, 2013.