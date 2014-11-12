This page describes the DAL functions exposed by JEMMA devices. Take a look at [DAL Web APIs](https://github.com/ismb/it.ismb.pert.osgi.dal.web-apis) to find out how to interact with these functions wi HTTP REST and WebSocket clients.

**Notes about properites**: when a property is readable it means the a method get${PropertyName} can be invoked. When it's writable it means that a method set${PropertyName} can be invoked. When it's Eventable it means that you can use OSGi EventAdmin to subscribe to DAL events (they use "org/osgi/service/dal/FunctionEvent/PROPERTY_CHANGED" topic)
Example: if a property named "data" is readable it means that getData method can be invoked. When it's writable it means that setData method can be invoked.

## OnOff function
The OnOff function provides functionality to turn On and Off a switch and get its status. OnOff functions uses the "OnOff" suffix in the UID. A function like this is created for every device exposing a ZigBee BooleanControl server.

Example of OnOff function UID:

```
ZigBee:SmartPlug 1:ah.app.3521399293210526015-8:OnOff
```

###Properties

| Name | Type | Description | Readable(R)/Writable(W)/Eventable(E) |
| :--: | :--: | :---------- | :----------------------------------: | 
| data | java.lang.Boolean | the status of the switch | R,E |

### Operations

| Name | Arguments | Description |
| :--: | :--: | :---------- |
| reverse | none | changes the switch status |
| setTrue | none | sets the switch status to true |
| setFalse | none | sets the switch status to false |

##EnergyMeter function

The EnergyMeter function allows to get the current consumption value and the total consumption. It is created for every  device exposing a ZigBee SimpleMetering server.

EnergyMeter functions uses the "EnergyMeter" suffix in the UID.

Example of EnergyMeter function UID:

```
ZigBee:SmartPlug 1:ah.app.3521399293210526015-8:EnergyMeter
```

the ""dal.meter.flow" service property value can be "in" or "out": it is "in" in case the consumption is measured, false in case the production is measured.

###Properties

| Name | Type | Description | Readable(R)/Writable(W)/Eventable(E) |
| :--: | :--: | :---------- | :----------------------------------: | 
| current | java.lang.BigDecimal | The current consumption | R,E |
| total | java.lang.BigDecimal | The total consumption | R,E |

##DoorLock function

The DoorLock function allows to get the current status of a door lock, to open it or close it.It is created for every  device exposing a ZigBee DoorLock server. DoorLock functions uses the "DoorLock" suffix in the UID.

Example of DoorLock function UID:

```
ZigBee:Door Lock 1:ah.app.3781220503199452-1:DoorLock
```

###Properties
| Name | Type | Description | Readable(R)/Writable(W)/Eventable(E) |
| :--: | :--: | :---------- | :----------------------------------: | 
| status | java.lang.String | "OPEN" or "CLOSED" | R,E |

###Operations

| Name | Arguments | Description |
| :--: | :--: | :---------- |
| open | none | open the door |
| close | none | close the door |



