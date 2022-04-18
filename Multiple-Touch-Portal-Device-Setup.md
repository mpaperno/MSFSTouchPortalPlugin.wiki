
<div align="center">
<img src="images/show/dual-clients.jpg" />
</div>

## How to use multiple Touch Portal devices

1) First requirement is multiple host computers for Touch Portal, all on the same local network as the simulator PC.
2) Each TP server should have unique `Port One` and `Port Two` settings, and then each corresponding TP client mobile device needs to have matching port settings also. 
   * For example my primary TP uses the default ports (12134, 12135), the next one I set to use 22134 & 22135 and so on (max. port number is 65535)

<img src="images/docs/tp-ports.jpg" />

3) Then, assuming one hasn't done so already, one needs to find their [SimConnect.xml](https://docs.flightsimulator.com/html/Programming_Tools/SimConnect/SimConnect_XML_Definition.htm) 
  config file for their MSFS install. It's in one of two folders depending on install source:
    * Microsoft Store:<br/>
      `C:\Users\<user_name>\AppData\Local\Packages\Microsoft.FlightSimulator_8wekyb3d8bbwe\LocalCache\`
    * Steam:<br/>
      `C:\Users\<user_name>\AppData\Roaming\Microsoft Flight Simulator\`

4) In the XML file I added this entry:<br/>
```xml
<SimConnect.Comm>
    <Descr>Remote Pipe</Descr>
    <Disabled>False</Disabled>
    <Protocol>Pipe</Protocol>
    <Scope>global</Scope>
    <Port>Custom\SimConnectGlobal</Port>
    <MaxClients>12</MaxClients>
    <MaxRecvSize>41088</MaxRecvSize>
</SimConnect.Comm>
```
The important bits are the `<Scope>global</Scope>` and `<Port>...</Port`. "global" means it will accept connections from other computers on the network. And the port name you'll need for the next step.


5) Then last step, on the remote TP computer(s), which have the MSFS Plugin installed of course, 
  one needs to set up a [SimConnect.cfg](https://docs.flightsimulator.com/html/Programming_Tools/SimConnect/SimConnect_CFG_Definition.htm) file to connect to the simulator PC... 
   1) Create a new folder in your AppData: `C:\Users\<user_name>\AppData\Roaming\MSFSTouchPortalPlugin`
   2) Into that folder place a new `SimConnect.cfg` file with these contents:
```ini
; Remote FS pipe
[SimConnect]
Protocol=Pipe
Port=Custom/SimConnectGlobal
Address=<IP address or Name of simulator PC on your network>
```
Where the Addresss line has the remote PC's name or address, eg. `192.168.0.5` or `MySimulatorPC`. And the Port matches the one you set in `SimConnect.xml`.

6) Finally, (re)start the MSFS plugin on the remote TP computer. The plugin will detect the new `SimConnect.cfg` in the user's folder, copy it to the plugin's install folder, 
  and use it for the sim connection!

One final note, if there is a firewall running on the simulator PC, it _may_ block the remote SimConnect client. 
If the firewall alerts you of the block then it should be easy enough to allow the connection.
Otherwise, in case of connection issues, try disabling the firewall to see if that's the cause.

Oh and in case we didn't get enough of "SimConnect" files and need to troubleshoot a connection, one can enable `SimConnect`
logging using the [SimConnect.ini](https://docs.flightsimulator.com/html/Programming_Tools/SimConnect/SimConnect_INI_Definition.htm) config file.
