##Getting devices list
HTTP request:

`GET http://localhost/devices/${device_uid}`

Implementation in OSGi

`
final ServiceReference[] deviceSRefs = context.getServiceReferences(
Device.class.getName(),
'(' + Device.SERVICE_STATUS + '=' + Device.STATUS_ONLINE + ')');
if (null == deviceSRefs) {
return; // no such services
}
for (int i = 0; i < deviceSRefs.length; i++) {
printDevice(deviceSRefs[i]);
}
`

Device.SERVICE_UID

