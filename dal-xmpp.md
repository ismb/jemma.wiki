Mapping API - Data model DAL

		DAL Device -> DEVICE_CATEGORY: Smart plug
						SERVICE_UID: ZigBee:Plogg
						SERVICE_DRIVER: ZigBee
						SERVICE_NAME: Plogg
						SERVICE_STATUS: STATUS_ONLINE
						
			Function Switch -> 	SERVICE_UID = ZigBee:Plogg:switch
								SERVICE_DEVICE_UID  = ZigBee:Plogg
							   
							----------------> Operation: turnStatus
													OperationMetadata
														META_INFO_DESCRIPTION: operation to turn on and of the device

			Function SmartPlug -> SERVICE_UID = ZigBee:Plogg:smartplug
								SERVICE_TYPE = energy consumption meter
								SERVICE_DEVICE_UID  = ZigBee:Plogg
								
							----------------> Property: state
													PropertyMetadata
														DESCRIPTION: state of the smart plug
														PROPERTY_ACCESS:  PropertyAccess.READABLE & PropertyAccess.WRITABLE
														
							----------------> Property: sensorData
													PropertyMetadata
														DESCRIPTION: consumption measured by the smart plug
														PROPERTY_ACCESS:  PropertyAccess.READABLE | PROPERTY_ACCESS_EVENTABLE
														UNITS: kW



	
XMPP Extensions (XEP0326)
	
List of all available devices	
	
	<iq type='get'
       from='client@ismb.it/client'
       to='concentrator@ismb.it'
       id='13'>
      <getAllNodes xmlns='urn:xmpp:iot:concentrators' sourceId='MeteringTopology' xml:lang='en'/>
   </iq>
   
   
   `return deviceSRefs = context.getServiceReferences(`
			`Device.class.getName(),`
			`'(' + Device.SERVICE_STATUS + '=' + Device.STATUS_ONLINE + ')');`
   
   
   <iq type='result'
       from='concentrator@ismb.it'
       to='client@ismb.it/client'
       id='13'>
      <getAllNodesResponse xmlns='urn:xmpp:iot:concentrators' result='OK'>
          <node nodeId='Node1' nodeType='Namespace.NodeType1' cacheType='Node' state='WarningUnsigned' hasChildren='false' 
                isReadable='true' isControllable='true' hasCommands='true' parentId='Root'/>
          <node nodeId='Node2' nodeType='Namespace.NodeType2' cacheType='Node' state='None' hasChildren='false' 
                isReadable='true' isControllable='true' hasCommands='true' parentId='Root'/>
          <node nodeId='Node3' nodeType='Namespace.NodeType3' cacheType='Node' state='None' hasChildren='false' 
                isReadable='true' isControllable='true' hasCommands='true' parentId='Root'/>
          <node nodeId='Root' nodeType='Namespace.Root' cacheType='Node' state='None' hasChildren='true' 
                isReadable='false' isControllable='false' hasCommands='true'/>
      </getAllNodesResponse>
   </iq>
   
   
------------------------------------------------------------------------------------------------------------------

Read of device sensor data
	
	 <iq type='get'
       from='client@ismb.it/amr'
       to='concentrator@ismb.it'
       id='S0005'>
      <req xmlns='urn:xmpp:iot:sensordata' seqnr='5' momentary='true'>
         <node nodeId='ZigBee:Plogg:smartplug'/>
      </req>
   </iq>
	
	<iq type='result'
       from='device@ismb.it'
       to='client@ismb.it/amr'
       id='S0005'>
      <accepted xmlns='urn:xmpp:iot:sensordata' seqnr='5'/>
   </iq>
   
		deviceSRefs = context.getServiceReferences(
			SmartPlug.class.getName(),
			'(' + Function.SERVICE_UID + '= ZigBee:Plogg:smartplug)');
		
		return deviceSRefs[0].getSensorData();
   
   
   <message from='concentrator@ismb.it'
            to='client@ismb.it/amr'>
      <fields xmlns='urn:xmpp:iot:sensordata' seqnr='5'>
         <node nodeId='ZigBee:Plogg:smartplug'>
            <timestamp value='2013-03-07T19:31:15'>
               <numeric name='sensorData' momentary='true' automaticReadout='true' value='100' unit='kw'/> 
            </timestamp>
         </node>
      </fields>
   </message>
   
   
------------------------------------------------------------------------------------------------------------------   

Read a device control property

 <iq type='get'
       from='client@ismb.it/amr'
       to='concentrator@ismb.it'
       id='3'>
      <getForm xmlns='urn:xmpp:iot:control' xml:lang='en'
	   <node nodeId='ZigBee:Plogg:smartplug'/>
	  />
   </iq>
   
   		deviceSRefs = context.getServiceReferences(
			SmartPlug.class.getName(),
			'(' + Function.SERVICE_UID + '= ZigBee:Plogg:smartplug)');
		
		return deviceSRefs[0].getState();
   
   <iq type='result'
       from='concentrator@ismb.it'
       to='client@ismb.it/amr'
       id='3'>
       <x type='form' 
          xmlns='jabber:x:data' 
           <title></title>
           <field var='State' type='text-single' label='State'>
               <desc>If the plug is turned on or off.</desc>
               <value>ON</value>
           </field>
       </x>
   </iq>
   
   
------------------------------------------------------------------------------------------------------------------      

Set a device control property (response to a form)

<iq type='set'
       from='client@ismb.it/amr'
       to='concentrator@ismb.it'
       id='10'>
      <set xmlns='urn:xmpp:iot:control' xml:lang='en'>
          <node nodeId='ZigBee:Plogg'/>
          <x type='submit' xmlns='jabber:x:data'>
              <field var='State' type='text-single'>
                  <value>OFF</value>
              </field>
          </x>
      </set>
   </iq>
   
   
   		deviceSRefs = context.getServiceReferences(
			SmartPlug.class.getName(),
			'(' + Function.SERVICE_UID + '= ZigBee:Plogg:sensor)');
		
		deviceSRefs[0].setState(ON);
   
   <iq type='result'
       from='concentrator@ismb.it'
       to='client@ismb.it/amr'
       id='10'>
      <setResponse xmlns='urn:xmpp:iot:control' />
   </iq>
   
   
------------------------------------------------------------------------------------------------------------------         
   
Set a device control property (directly set)
   
	<message from='client@ismb.it/amr'
            to='concentrator@ismb.it'>
      <set xmlns='urn:xmpp:iot:control'>
         <node nodeId='ZigBee:Plogg:smartplug'/>
         <string name='State' value='ON'/>
      </set>
   </message>   
   
   		deviceSRefs = context.getServiceReferences(
			SmartPlug.class.getName(),
			'(' + Function.SERVICE_UID + '= ZigBee:Plogg:sensor)');
		
		deviceSRefs[0].setState(ON);
   
   
------------------------------------------------------------------------------------------------------------------            
   
Execution of device command


	<iq type='set'
       from='client@ismb.it/client'
       to='concentrator@ismb.it'
       id='44'>
      <executeNodeCommand xmlns='urn:xmpp:iot:concentrators' sourceId='MeteringGroups' nodeId='ZigBee:Plogg:smartplug' command='turnStatus' xml:lang='en'/>
   </iq>
   
   
		deviceSRefs = context.getServiceReferences(
			Switch.class.getName(),
			'(' + Function.SERVICE_UID + '= ZigBee:Plogg:switch)');
		
		deviceSRefs[0].turnStatus();
   
   
   <iq type='result'
       from='concentrator@ismb.it'
       to='client@ismb.it/client'
       id='44'>
      <executeNodeCommandResponse xmlns='urn:xmpp:iot:concentrators' result='OFF'/>
   </iq>
   
------------------------------------------------------------------------------------------------------------------

Send event

	FunctionEvent {
		dal.function.UID=ZigBee:Plogg:smartplug
		dal.function.property.name=”consumption”
		dal.function.property.value=ACMEFuntionData("100")
	}

	EventAdmin.send(FunctionEvent);

Currently supported via XEP-0060
One collection node for every device
one leaf node for every node data
