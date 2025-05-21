# MSFS Touch Portal Plugin Documentation

This plugin provides tools for Touch Portal macro launcher software to build two-way interactive interfaces with Microsoft Flight Simulator 2020 and 2024.

For further documentation, please see https://github.com/mpaperno/MSFSTouchPortalPlugin/wiki

This documentation generated for plugin v1.6.2.0

---

## Table of Contents

[Plugin Settings](#plugin-settings)

[Actions and States by Category](#actions-and-states-by-category)

* [Plugin](#plugin)

* [Custom States & Variables](#custom-states--variables)

* [AutoPilot](#autopilot)

* [Radio & Navigation](#radio--navigation)

* [Electrical](#electrical)

* [Engine](#engine)

* [Environment](#environment)

* [Flight Instruments](#flight-instruments)

* [Flight Systems](#flight-systems)

* [Fuel](#fuel)

* [Simulator System](#simulator-system)

---

## Plugin Settings
<details><summary><sub>Click to expand</sub></summary>

### Connect To Flight Sim on Startup (0/1)

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| boolean (on/off) | 0 | 0 | 1 |

Set to 1 to automatically attempt connection to flight simulator upon Touch Portal startup. Set to 0 to only connect manually via the Action "MSFS - Plugin -> Connect & Update".

### Check For New Plugin Version on Startup (0/1)

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| boolean (on/off) | 0 | 0 | 1 |

Set to 1 to check for new versions of this plugin when it starts, or 0 to disable update checks.
A version check is also performed when this value is changed from 0 to 1 and the settings are saved.
The minimum time between update checks is 6 hours, even if the plugin is restarted. It will never check more often than that.
Update checks require an active Internet connection.

### Sim Variable State Config File(s) (blank = Default)

| Type | Default Value | Max. Length |
| --- | --- | --- |
| text | Default | 255 |

Here you can specify one or more custom configuration files which define SimConnect variables to request as Touch Portal States. This plugin comes with an extensive default set of states, however since the possibilities between which variables are requested, which units they are displayed in,and how they are formatted are almost endless. This option provides a way to customize the output as desired.

Enter a file name here, with or w/out the suffix (".ini" is assumed). Separate multiple files with commas (and optional space). To include the default set of variables/states, use the name `Default` as one of the file names (in any position of the list).

Files are loaded in the order in which they appear in the list, and in case of conflicting state IDs, the last one found will be used.

The custom file(s) are expected to be in the folder specified in the "User Config Files Path" setting (see below).

See https://github.com/mpaperno/MSFSTouchPortalPlugin/wiki/Using-Custom-States-and-Simulator-Variables for more details.

### SimConnect.cfg Index (0 for MSFS, 1 for FSX, or custom)

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| number | 0 | 0 | 20 |

A "SimConnect.cfg" file can contain a number of connection configurations, identified in sections with the `[SimConnect.N]` title. A default "SimConnect.cfg" is included with this plugin (in the installation folder). You may also use a custom configuration file stored in the "User Config Files Path" folder (see below). 

The index number can be specified in this setting. This is useful for: 
* Compatibility with FSX.
* Custom configurations over network connections (running Touch Portal on a different computer than the sim). 

The default configuration index is zero, which (in the included default SimConnect.cfg) is suitable for MSFS (2020). Use the index 1 for compatibility with FSX (or perhaps other sims).

See here for more info about the file format: https://docs.flightsimulator.com/html/Programming_Tools/SimConnect/SimConnect_CFG_Definition.htm  

For more information on using Touch Portal remotely see https://github.com/mpaperno/MSFSTouchPortalPlugin/wiki/Multiple-Touch-Portal-Device-Setup

### User Config Files Path (blank for default)

| Type | Default Value | Max. Length |
| --- | --- | --- |
| text |  | 255 |

The system path where plugin settings are stored, including custom user State configuration files for sate definitions & the "SimConnect.cfg" configuration file.
 Keep it blank for default, which is "C:\Users\<UserName>\AppData\Roaming\MSFSTouchPortalPlugin".

Note that using this plugin's installation folder for custom data storage is not recommended, since anything in there will likely get overwritten during a plugin update/re-install.

### Ignore Local Number Format Rules (0/1)

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| boolean (on/off) | 1 | 0 | 1 |

Touch Portal cannot perform math or numeric comparison operations on decimal numbers formatted with comma decimal separator, even in locations where this is the norm. Set this setting to 1 (one) to always format numbers in "neutral" format with period decimal separators.

**NOTE** that this affects **input** number formatting as well (the plugin will expect all numbers with period decimal separators regardless of your location).

### Update HubHop Data on Startup (0/1)

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| boolean (on/off) | 0 | 0 | 1 |

Set to 1 (one) to automatically load latest HubHop data when plugin starts. Set to 0 (zero) to disable. Updates can always be triggered manually via the Action "MSFS - Plugin -> Connect & Update".
**Updates require a working Internet connection!**

### HubHop Data Update Timeout (seconds)

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| number | 60 | 0 | 600 |

Maximum number of seconds to wait for a HubHop data update check or download via the Internet.

### Sort Local Variables Alphabetically (0/1)

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| boolean (on/off) | 1 | 0 | 1 |

Set to 1 (one) to have all Local ('L') simulator variables sorted in alphabetical order within selection lists. Setting to 0 (zero) will keep them in the original order they're loaded in on the simulator (by ascending ID).

This setting only applies when using WASimModule integration since there is no other way to get a list.

### Default Held Action Repeat Delay (milliseconds)

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| number | 0 | 25 | 4294967295 |

Default delay period before a held action starts repeating.
* A value of 0 will make the delay be the same as the current repeat interval
	(this is the default value for this setting).
* If set to > 0, the smallest effective value is 25ms, same as the repeat interval.
	This is how often the plugin checks for events to fire.

Typically the delay would be same or longer than the repeat interval.
For example with a very short interval it may be possible to get unintentional repeating if a button is pressed for a little too long. Introducing a longer delay time before the repeat starts would help the issue.

A delay can also be specified per action when it is used in the "On Hold" button setup area, which would override this setting.

### Maximum Length of Descriptions in Action Lists

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| number | 75 | 0 | 300 |

Some plugin actions and connectors allow selecting Variables and Events from lists. These may have some informative descriptions (imported from the FS documentation or HubHop data).This setting controls how much of that description will be shown in the selection lists along with the variable/event name. The longer they are, the more space they will need in the TP button editor.

Enter zero (0) to disable showing descriptions entirely. Maximum value is 300.

### Maximum Recent Log Messages to Send

| Type | Default Value | Min. Value | Max. Value |
| --- | --- | --- | --- |
| number | 12 | 0 | 50 |

Maximum number of log messages to include in the "Most recent plugin log messages" State value.
Enter zero (0) to disable sending any log entries. Maximum value is 50.

</details>

---

## Actions and States by Category

### Plugin
<details><summary><sub>Click to expand</sub></summary>

[Actions](#plugin-actions) | [Connectors](#plugin-connectors) | [States](#plugin-states) | [Events](#plugin-events)

<a id='plugin-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>Connect & Update</td><td>Control connection to the Simulator, or perform various data update tasks.</td><td>
Plugin Action:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle Simulator Connection</li><li style='padding: 0 5px; font-weight: normal'>Connect to Simulator</li><li style='padding: 0 5px; font-weight: normal'>Disconnect from Simulator</li><li style='padding: 0 5px; font-weight: normal'>Reload State Files</li><li style='padding: 0 5px; font-weight: normal'>Re-Send All State Values</li><li style='padding: 0 5px; font-weight: normal'>Re-Send All Connector Feedback Values</li><li style='padding: 0 5px; font-weight: normal'>Update Airplane Local Vars List</li><li style='padding: 0 5px; font-weight: normal'>Update Airplane Input Events List</li><li style='padding: 0 5px; font-weight: normal'>Re-Submit Input Event Value Requests</li><li style='padding: 0 5px; font-weight: normal'>Update HubHop Data</li></ul> &nbsp; </td>
<td align='center'></td></tr>
<tr valign='top'><td>Action Repeat Interval</td><td>Set the default held action repeat rate, in milliseconds. The minimum value is 25ms.</td><td>
Repeat Interval:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Set</li><li style='padding: 0 5px; font-weight: normal'>Increment</li><li style='padding: 0 5px; font-weight: normal'>Decrement</li></ul> &nbsp;  to/by:  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>25<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span> </td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Activate a Selected Simulator Event</td><td>Activate a Selected Simulator Event. Parameter values are optional and event-specific. The list is imported from MSFS SDK Event IDs Docs (may contain errors or omissions).
The value(s), if any, should evaluate to numeric or remain blank if the value is unused by the event. Using basic math operators and dynamic states in values is possible.</td><td>
System /
Category  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Event
Name <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a category]</li></ul> &nbsp;  with
Value(s) 0: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  
1: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  
2: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Activate a Named Simulator Event</td><td>Trigger any Simulator Event by name with optional parameter value(s). See MSFS SDK Documentation 'Event IDs' for reference.
The value(s), if any, should evaluate to numeric or remain blank if the value is unused by the event. Using basic math operators and dynamic state values is possible.</td><td>
Activate Event  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  with
Value(s) 0: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  
1: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  
2: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  
3: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  
4: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Activate an Input Event From HubHop</td><td>													** Requires WASimModule or MobiFlight. **
Trigger a Simulator Event from loaded HubHop data.		"Potentiometer" type events are indicated with (@) in the name and are only supported with WASimModule (using the provided numeric value).</td><td>
Aircraft/Device:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  System:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select an aircraft]</li></ul> &nbsp;  Event Name:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a system]</li></ul> &nbsp;  with value  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  (if any)</td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Set a Selected Simulator Variable</td><td>Set a Selected Simulator Variable.
The list of Sim Vars is imported from MSFS SDK Simulator Variables Docs (may contain errors or omissions). Variables with ":N" in the name require an Index value.</td><td>
System /
Category <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Variable: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a category]</li></ul> &nbsp;  Index
(if req'd): <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;99<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  Unit: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a variable]</li></ul> &nbsp;  Value: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Set a Selected Airplane Local Variable</td><td>Sets a value on a Local variable from currently loaded aircraft.
The Unit type is usually "number" and will be ignored except in a few specific instances for some 3rd-party models.</td><td>
Set Variable: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  To Value: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  in Units:
(opt) <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>number</li></ul> &nbsp; </td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Set a Selected Input Event Value</td><td>Sets a value on an Input Event from currently loaded aircraft. These are sometimes also referred to as 'B' type variables and are always model-specific.
The value meaning and type (numeric/string) depends entirely on the specific event. A list of Input Events can be found in the MSFS Dev Mode 'Behaviors' window.</td><td>
Set Input Event:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  To Value:  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Set a Named Variable</td><td>Set a Named Variable.	Sets a value on any named variable of various types.					** Using 'C', 'H', 'K', and 'Z' types require WASimModule. **
'L' type variables can also be created. 'A' and 'C' types require a Unit, for 'B' and 'L' it is optional (default is 'number'). For SimVars requiring an index, include it in the name after a : (colon), eg. "VARIABLE NAME:1".</td><td>
Variable
Type <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>A: SimVar</li><li style='padding: 0 5px; font-weight: normal'>B: Input Event</li><li style='padding: 0 5px; font-weight: normal'>C: GPS</li><li style='padding: 0 5px; font-weight: normal'>H: HTML Event</li><li style='padding: 0 5px; font-weight: normal'>K: Key Event</li><li style='padding: 0 5px; font-weight: normal'>L: Local</li><li style='padding: 0 5px; font-weight: normal'>Z: Custom SimVar</li></ul> &nbsp;  Variable
Name <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Unit  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Value  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  </td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Execute Calculator Code</td><td>Execute Calculator Code.					** Requires WASimModule **
Runs any entered string of RPN code through the 'execute_calculator_code' Gauge API function. You may use TP state value macros to insert dynamic data.</td><td>
Execute this code:  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  (must be valid RPN format)                             </td>
<td align='center'>&#9745;</td></tr>
</table>


<a id='plugin-connectors'></a>

#### Connectors
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th></tr>
<tr valign='top'><td>Action Repeat Interval</td><td>Set the default held action repeat rate, in milliseconds. The minimum value is 25ms.</td><td>
Set Repeat Interval Milliseconds in Range (min: 25ms): <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>25<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>25<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span> </td>
<tr valign='top'><td>Activate a Selected Simulator Event</td><td>Activate a Selected Simulator Event, setting one parameter value with a slider, with optional extra parameter value(s). The list is imported from MSFS SDK Event IDs Docs.
The extra value(s), if any, should evaluate to numeric or remain blank if the value is unused by the event. Using basic math operators and dynamic states in the extra values is possible.</td><td>
System /
Category  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Event
Name  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a category]</li></ul> &nbsp;  in Value
Range  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  | With Other
| Values (opt)  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>   <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  Connector
Value Index  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>0-first</li><li style='padding: 0 5px; font-weight: normal'>1-mid</li><li style='padding: 0 5px; font-weight: normal'>2-last</li></ul> &nbsp; </td>
<tr valign='top'><td>Activate a Named Simulator Event</td><td>Trigger any Simulator Event by name setting one parameter value with a slider, with optional extra parameter value(s). See MSFS SDK Documentation 'Event IDs' for reference.
The extra value(s), if any, should evaluate to numeric or remain blank if the value is unused by the event. Using basic math operators and dynamic state the extra values is possible.</td><td>
Set Event: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  in Value
Range  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  | With Other
| Values (opt)  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>   <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  Connector
Value Index  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>0-first</li><li style='padding: 0 5px; font-weight: normal'>1-mid</li><li style='padding: 0 5px; font-weight: normal'>2-last</li></ul> &nbsp; </td>
<tr valign='top'><td>Activate an Input Event From HubHop</td><td>													** Requires WASimModule or MobiFlight. **
Trigger a Simulator Event from loaded HubHop data.		"Potentiometer" type events are indicated with (@) in the name and are only supported with WASimModule (using the provided numeric value).</td><td>
Aircraft
Device: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp; System: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select an aircraft]</li></ul> &nbsp; Event
Name: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a system]</li></ul> &nbsp; Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<tr valign='top'><td>Set a Selected Simulator Variable</td><td>Set a Selected Simulator Variable.
The list of Sim Vars is imported from MSFS SDK Simulator Variables Docs (may contain errors or omissions). Variables with ":N" in the name require an Index value.</td><td>
System /
Category <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Variable: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a category]</li></ul> &nbsp;  Index
(if req'd): <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;99<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  Unit: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a variable]</li></ul> &nbsp;  in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span>  | With
</td>
<tr valign='top'><td>Set a Selected Airplane Local Variable</td><td>Sets a value on a Local variable from currently loaded aircraft.
The Unit type is usually "number" and will be ignored except in a few specific instances for some 3rd-party models.</td><td>
Set Variable: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Unit:
(opt) <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>number</li></ul> &nbsp;  in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<tr valign='top'><td>Set a Selected Input Event Value</td><td>Sets a value on an Input Event from currently loaded aircraft. These are sometimes also referred to as 'B' type variables and are always model-specific.
The value meaning and type (numeric/string) depends entirely on the specific event. A list of Input Events can be found in the MSFS Dev Mode 'Behaviors' window.</td><td>
Set Input Event:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<tr valign='top'><td>Set a Named Variable</td><td>Set a Named Variable.	Sets a value on any named variable of various types.					** Using 'C', 'H', 'K', and 'Z' types require WASimModule. **
'L' type variables can also be created. 'A' and 'C' types require a Unit, for 'B' and 'L' it is optional (default is 'number'). For SimVars requiring an index, include it in the name after a : (colon), eg. "VARIABLE NAME:1".</td><td>
Variable
Type <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>A: SimVar</li><li style='padding: 0 5px; font-weight: normal'>B: Input Event</li><li style='padding: 0 5px; font-weight: normal'>C: GPS</li><li style='padding: 0 5px; font-weight: normal'>H: HTML Event</li><li style='padding: 0 5px; font-weight: normal'>K: Key Event</li><li style='padding: 0 5px; font-weight: normal'>L: Local</li><li style='padding: 0 5px; font-weight: normal'>Z: Custom SimVar</li></ul> &nbsp;  Variable
Name <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Unit  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<tr valign='top'><td>Execute Calculator Code</td><td>Runs any entered string of RPN code through the 'execute_calculator_code' Gauge API function. Use a '@' placeholder for the connector value.</td><td>
Calculator Code:
(use @ as placeholder(s) for slider value) <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<tr valign='top'><td>Visual Feedback Connector</td><td>This connector provides only visual feedback by setting the position of a slider based on an existing State/variable value.</td><td>
Set Connector Value Based on
Feedback From Category: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp; Variable: <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a category]</li></ul> &nbsp; Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
</table>


<a id='plugin-states'></a>

#### States
 **Base Id:** MSFSTouchPortalPlugin.Plugin.State.

| Id | SimVar Name | Description | Unit | Format | DefaultValue |
| --- | --- | --- | --- | --- | --- |
| LoadedStateConfigFiles |  | List of currently loaded state configuration file(s). | string |  |  |
| LogMessages |  | Most recent plugin log messages. | string |  |  |
| UserConfigFilesPath |  | Plugin configuration files path. | string |  |  |
| RunningState |  | Plugin running state (stopped/starting/started) | string |  | stopped |
| WasmStatus |  | Status of WASM module (unknown/undetected/disconnected/connected) | string |  | unknown |
| ActionRepeatInterval |  | The current Held Action Repeat Rate (ms) | millisecond |  | 450 |
| EntryVersion |  | The loaded entry.tp plugin version number. | number |  | 0 |
| CurrentTouchPortalPage |  | The most recently loaded Touch Portal page name. | string |  |  |
| RunningVersion |  | The running plugin version number. | number |  | 0 |
| Connected |  | The status of SimConnect (true/false/connecting) | string |  | false |
| TouchPortalConfigPath |  | Touch Portal configuration files path. | string |  |  |


<a id='plugin-events'></a>

#### Events

<table>
<tr valign='bottom'><th>Name</th><th>Details</th></tr>
<tr valign='top'><td>Plugin Message Event</td><td>When the plugin sends an important informational message<p> <details style='display:inline;'><summary>Local States</summary>
<table><thead><th>State ID</th><th>State Name</th></thead>
<tr><td>MSFS.PluginMessageEvent.Type</td><td>Event Type (PluginInfo, PluginError, SimError)</td></tr>
<tr><td>MSFS.PluginMessageEvent.Message</td><td>Event Message</td></tr></table></details></p>
<hr>
<p>This event is emitted when the plugin logs an informative message. This could be an error, warning, or simply informational. These are the same messages as contained in the 'Most recent plugin log messages' State, but arrive individually.<br>
<li><tt>Type</tt> - source and severity of the message; Can be one of <tt>PluginInfo</tt>, <tt>PluginError</tt>, or <tt>SimError</tt>.<br></li>

<li><tt>Message</tt> - the message text.</li>
</p>
</td>
</tr>
<tr valign='top'><td>Simulator Connection Change</td><td>When simulator connection status changes<p> <details style='display:inline;'><summary>Local States</summary>
<table><thead><th>State ID</th><th>State Name</th></thead>
<tr><td>MSFS.SimConnectionEvent.Status</td><td>Status (disconnected/connecting/connected)</td></tr></table></details></p>
<hr>
<p>This event is emitted when connection to the simulator changes. Using this event is an alternative to watching the 'The status of SimConnect' State for changes, or using the individual event types in 'Simulator System Event'.<br>
<li><tt>Status</tt> - the current simulator connection status, which can be one of <tt>disconnected</tt>, <tt>connecting</tt>, or <tt>connected</tt>.</li>
</p>
</td>
</tr>
<tr valign='top'><td>Touch Portal Device Page Change</td><td>When the current page on a Touch Portal device changes<p> <details style='display:inline;'><summary>Local States</summary>
<table><thead><th>State ID</th><th>State Name</th></thead>
<tr><td>MSFS.PageChangeEvent.PageName</td><td>New Page Name</td></tr>
<tr><td>MSFS.PageChangeEvent.PreviousPage</td><td>Previous Page Name</td></tr>
<tr><td>MSFS.PageChangeEvent.DeviceName</td><td>Device Name</td></tr>
<tr><td>MSFS.PageChangeEvent.DeviceId</td><td>Device ID</td></tr>
<tr><td>MSFS.PageChangeEvent.DeviceIP</td><td>Device IP Address</td></tr></table></details></p>
<hr>
<p>This event is emitted when the plugin detects a new page has been loaded on a Touch Portal device. The local states contain the new and previous page names and information about the device, all forwarded from the original Touch Portal notification the plugin received.<br>
<li><tt>New Page Name</tt> - Name of the page that was loaded, including the full folder path, if any.<br></li>

<li><tt>Previous Page Name</tt> - Name of the page that was unloaded, including any folder path.<br></li>

<li><tt>Device Name</tt> - Name of the TP device on which the page was loaded.<br></li>

<li><tt>Device ID</tt> - ID of the TP device on which the page was loaded.<br></li>

<li><tt>Device IP Address</tt> - IP Address of the TP device on which the page was loaded.<br></li>

</p>
</td>
</tr>
</table>


</details>

---

### Custom States & Variables
<details><summary><sub>Click to expand</sub></summary>

[Actions](#stateseditor-actions)

<a id='stateseditor-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>Request a Selected Simulator Variable</td><td>Request a Selected Simulator Variable.
The list of Sim Vars is imported from MSFS SDK Simulator Variables Docs (may contain errors or omissions). Variables with ":N" in the name require an Index value.</td><td>
System <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Variable  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a category]</li></ul> &nbsp;  Index
(if req'd) <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;99<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  Unit <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a variable]</li></ul> &nbsp;  for Plugin
Category <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Format <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Default
Value <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Update
Period <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>Once</li><li style='padding: 0 5px; font-weight: bold'>SimFrame</li><li style='padding: 0 5px; font-weight: normal'>Second</li><li style='padding: 0 5px; font-weight: normal'>Millisecond</li></ul> &nbsp;  Update
Interval <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span>  Delta
Epsilon <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span> </td>
<td align='center'></td></tr>
<tr valign='top'><td>Request an Airplane Local Variable</td><td>Request an Airplane Local Variable.					** Requires WASimModule for list (otherwise use "Request Named Variable") **
The list of variables is loaded live from the Simulator.The Unit type is usually "number" and will be ignored except in a few specific instances for some 3rd-party models.</td><td>
Request
Variable  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[simulator not connected]</li></ul> &nbsp;  Unit
(opt)  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>number</li></ul> &nbsp;  for Plugin
Category <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Format <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Default
Value <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Update
Period <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>Once</li><li style='padding: 0 5px; font-weight: bold'>SimFrame</li><li style='padding: 0 5px; font-weight: normal'>Second</li><li style='padding: 0 5px; font-weight: normal'>Millisecond</li></ul> &nbsp;  Update
Interval <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span>  Delta
Epsilon <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span> </td>
<td align='center'></td></tr>
<tr valign='top'><td>Request an Input Event Value</td><td>Request an "Input Event" Value.
The list of available variables is loaded live from the Simulator. Input Events are a.k.a. 'B' variables and are always model-specific.</td><td>
Request
Variable  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[simulator not connected]</li></ul> &nbsp;  for Plugin
Category <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Format <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Default
Value <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Update
Period <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>Once</li><li style='padding: 0 5px; font-weight: bold'>SimFrame</li><li style='padding: 0 5px; font-weight: normal'>Second</li><li style='padding: 0 5px; font-weight: normal'>Millisecond</li></ul> &nbsp;  Update
Interval <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span>  Delta
Epsilon <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span> </td>
<td align='center'></td></tr>
<tr valign='top'><td>Request a Named Variable</td><td>Request a Named Variable.					** Using types other than 'A', 'B', or 'L' requires WASimModule. **
'A', 'C', & 'E' types require a Unit type, and for 'L' it is optional (default is 'number'). For SimVars requiring an index, include it in the name after a : (colon), eg. "VARIABLE NAME:1".</td><td>
Type <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>A: SimVar</li><li style='padding: 0 5px; font-weight: normal'>B: Input Event</li><li style='padding: 0 5px; font-weight: normal'>C: GPS</li><li style='padding: 0 5px; font-weight: normal'>E: Env.</li><li style='padding: 0 5px; font-weight: normal'>L: Local</li><li style='padding: 0 5px; font-weight: normal'>M: Mouse</li><li style='padding: 0 5px; font-weight: normal'>R: Rsrc.</li><li style='padding: 0 5px; font-weight: normal'>T: Token</li><li style='padding: 0 5px; font-weight: normal'>Z: Custom</li></ul> &nbsp;  Name <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Unit <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  for Plugin
Category <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Format <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Default
Value <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Update
Period <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>Once</li><li style='padding: 0 5px; font-weight: bold'>SimFrame</li><li style='padding: 0 5px; font-weight: normal'>Second</li><li style='padding: 0 5px; font-weight: normal'>Millisecond</li></ul> &nbsp;  Update
Interval <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span>  Delta
Epsilon <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span> </td>
<td align='center'></td></tr>
<tr valign='top'><td>Request a Calculated Value</td><td>Request a Calculated Value.					** Requires WASimModule **</td><td>
Calculator
Code <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Result
Type <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Double</li><li style='padding: 0 5px; font-weight: normal'>Integer</li><li style='padding: 0 5px; font-weight: normal'>String</li><li style='padding: 0 5px; font-weight: normal'>Formatted</li></ul> &nbsp;  State
Name <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  for Plugin
Category <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Format <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Default
Value <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  Update
Period <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>Once</li><li style='padding: 0 5px; font-weight: bold'>SimFrame</li><li style='padding: 0 5px; font-weight: normal'>Second</li><li style='padding: 0 5px; font-weight: normal'>Millisecond</li></ul> &nbsp;  Update
Interval <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span>  Delta
Epsilon <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp></ruby>)]</span> </td>
<td align='center'></td></tr>
<tr valign='top'><td>Update a Variable Value</td><td>Request a value update for an added variable. This is especially useful for variables with a "Once" type Update Period.</td><td>
From Category  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Update Variable  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a category]</li></ul> &nbsp; </td>
<td align='center'></td></tr>
<tr valign='top'><td>Remove a Simulator Variable</td><td>Remove an existing Simulator Variable.</td><td>
From Category  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[plugin not connected]</li></ul> &nbsp;  Remove Variable  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>[select a category]</li></ul> &nbsp; </td>
<td align='center'></td></tr>
<tr valign='top'><td>Clear Variable Definitions</td><td>Removes either all or only custom-added variable state definitions.</td><td>
Clear Variables:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Custom</li><li style='padding: 0 5px; font-weight: normal'>All</li><li style='padding: 0 5px; font-weight: normal'>Loaded From Selected File</li><li style='padding: 0 5px; font-weight: normal'>Of Selected Type</li></ul> &nbsp;  Select File/Type:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: normal'>N/A</li></ul> &nbsp; </td>
<td align='center'></td></tr>
<tr valign='top'><td>Load Variable Definitions From File</td><td>Load a set of variable state definitions from a configuration file.</td><td>
Load definitions from file  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  (file name only for user config. folder, or full path with file name)</td>
<td align='center'></td></tr>
<tr valign='top'><td>Save Variable Definitions To File</td><td>Save Variable Definitions To File.
Save the current simulator variable state definitions to a configuration file.</td><td>
Save  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Custom</li><li style='padding: 0 5px; font-weight: normal'>All</li></ul> &nbsp;  states to file  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[text]</span>  (file name only for user config. folder, or full path with file name)</td>
<td align='center'></td></tr>
</table>


</details>

---

### AutoPilot
<details><summary><sub>Click to expand</sub></summary>

[Actions](#autopilot-actions) | [Connectors](#autopilot-connectors) | [States](#autopilot-states)

<a id='autopilot-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>Airspeed Hold Value  Adj/Sel/Hold</td><td></td><td>
Airspeed Hold Value -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Select</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Hold Current</li></ul> &nbsp; </td>
<td><dl><dt>Select</dt><dd>AIRSPEED_BUG_SELECT</dd><dt>Increase</dt><dd>AP_SPD_VAR_INC</dd><dt>Decrease</dt><dd>AP_SPD_VAR_DEC</dd><dt>Hold Current</dt><dd>AP_PANEL_SPEED_HOLD_TOGGLE</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Airspeed Hold Value Set</td><td></td><td>
Set Airspeed Hold Value to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;50000.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  kts</td>
<td><dl><dd>AP_SPD_VAR_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Altitude Hold Value Adj/Sel</td><td></td><td>
Altitude Hold Value -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Select</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li></ul> &nbsp; </td>
<td><dl><dt>Select</dt><dd>ALTITUDE_BUG_SELECT</dd><dt>Increase</dt><dd>AP_ALT_VAR_INC</dd><dt>Decrease</dt><dd>AP_ALT_VAR_DEC</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Altitude Hold Value Set</td><td></td><td>
Altitude Hold Value  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Set English</li><li style='padding: 0 5px; font-weight: normal'>Set Metric</li></ul> &nbsp;  to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-1000.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;150000.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Set English</dt><dd>AP_ALT_VAR_SET_ENGLISH</dd><dt>Set Metric</dt><dd>AP_ALT_VAR_SET_METRIC</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>AP Switches</td><td></td><td>
Auto Pilot  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Master</li><li style='padding: 0 5px; font-weight: normal'>Airspeed Hold</li><li style='padding: 0 5px; font-weight: normal'>Panel Airspeed Hold</li><li style='padding: 0 5px; font-weight: normal'>Altitude Hold</li><li style='padding: 0 5px; font-weight: normal'>Panel Altitude Hold</li><li style='padding: 0 5px; font-weight: normal'>Approach Mode</li><li style='padding: 0 5px; font-weight: normal'>Attitude Hold</li><li style='padding: 0 5px; font-weight: normal'>Back Course Mode</li><li style='padding: 0 5px; font-weight: normal'>Bank Mode</li><li style='padding: 0 5px; font-weight: normal'>Flight Level Change</li><li style='padding: 0 5px; font-weight: normal'>Heading Hold</li><li style='padding: 0 5px; font-weight: normal'>Panel Heading Hold</li><li style='padding: 0 5px; font-weight: normal'>Localizer</li><li style='padding: 0 5px; font-weight: normal'>Mach Hold</li><li style='padding: 0 5px; font-weight: normal'>Panel Mach Hold</li><li style='padding: 0 5px; font-weight: normal'>N1 Hold</li><li style='padding: 0 5px; font-weight: normal'>Nav1 Hold</li><li style='padding: 0 5px; font-weight: normal'>Vertical Speed</li><li style='padding: 0 5px; font-weight: normal'>Panel Vertical Speed</li><li style='padding: 0 5px; font-weight: normal'>Wing Leveler</li><li style='padding: 0 5px; font-weight: normal'>Yaw Dampener</li></ul> &nbsp;  Switch  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>On</li><li style='padding: 0 5px; font-weight: normal'>Off</li></ul> &nbsp; </td>
<td><dl><dt>Master + Toggle</dt><dd>AP_MASTER</dd><dt>Master + On</dt><dd>AUTOPILOT_ON</dd><dt>Master + Off</dt><dd>AUTOPILOT_OFF</dd><dt>Airspeed Hold + Toggle</dt><dd>AP_AIRSPEED_HOLD</dd><dt>Airspeed Hold + On</dt><dd>AP_AIRSPEED_ON</dd><dt>Airspeed Hold + Off</dt><dd>AP_AIRSPEED_OFF</dd><dt>Panel Airspeed Hold + Toggle</dt><dd>AP_PANEL_SPEED_HOLD</dd><dt>Panel Airspeed Hold + On</dt><dd>AP_PANEL_SPEED_ON</dd><dt>Panel Airspeed Hold + Off</dt><dd>AP_PANEL_SPEED_OFF</dd><dt>Altitude Hold + Toggle</dt><dd>AP_ALT_HOLD</dd><dt>Altitude Hold + On</dt><dd>AP_ALT_HOLD_ON</dd><dt>Altitude Hold + Off</dt><dd>AP_ALT_HOLD_OFF</dd><dt>Panel Altitude Hold + Toggle</dt><dd>PANEL_ALTITUDE_HOLD</dd><dt>Panel Altitude Hold + On</dt><dd>PANEL_ALTITUDE_ON</dd><dt>Panel Altitude Hold + Off</dt><dd>PANEL_ALTITUDE_OFF</dd><dt>Approach Mode + Toggle</dt><dd>AP_APR_HOLD</dd><dt>Approach Mode + On</dt><dd>AP_APR_HOLD_ON</dd><dt>Approach Mode + Off</dt><dd>AP_APR_HOLD_OFF</dd><dt>Attitude Hold + Toggle</dt><dd>AP_ATT_HOLD</dd><dt>Attitude Hold + On</dt><dd>AP_ATT_HOLD_ON</dd><dt>Attitude Hold + Off</dt><dd>AP_ATT_HOLD_OFF</dd><dt>Back Course Mode + Toggle</dt><dd>AP_BC_HOLD</dd><dt>Back Course Mode + On</dt><dd>AP_BC_HOLD_ON</dd><dt>Back Course Mode + Off</dt><dd>AP_BC_HOLD_OFF</dd><dt>Bank Mode + Toggle</dt><dd>AP_BANK_HOLD</dd><dt>Bank Mode + On</dt><dd>AP_BANK_HOLD_ON</dd><dt>Bank Mode + Off</dt><dd>AP_BANK_HOLD_OFF</dd><dt>Flight Level Change + Toggle</dt><dd>AP_FLIGHT_LEVEL_CHANGE</dd><dt>Flight Level Change + On</dt><dd>AP_FLIGHT_LEVEL_CHANGE_ON</dd><dt>Flight Level Change + Off</dt><dd>AP_FLIGHT_LEVEL_CHANGE_OFF</dd><dt>Heading Hold + Toggle</dt><dd>AP_HDG_HOLD</dd><dt>Heading Hold + On</dt><dd>AP_HDG_HOLD_ON</dd><dt>Heading Hold + Off</dt><dd>AP_HDG_HOLD_OFF</dd><dt>Panel Heading Hold + Toggle</dt><dd>AP_PANEL_HEADING_HOLD</dd><dt>Panel Heading Hold + On</dt><dd>AP_PANEL_HEADING_ON</dd><dt>Panel Heading Hold + Off</dt><dd>AP_PANEL_HEADING_OFF</dd><dt>Localizer + Toggle</dt><dd>AP_LOC_HOLD</dd><dt>Localizer + On</dt><dd>AP_LOC_HOLD_ON</dd><dt>Localizer + Off</dt><dd>AP_LOC_HOLD_OFF</dd><dt>Mach Hold + Toggle</dt><dd>AP_MACH_HOLD</dd><dt>Mach Hold + On</dt><dd>AP_MACH_ON</dd><dt>Mach Hold + Off</dt><dd>AP_MACH_OFF</dd><dt>Panel Mach Hold + Toggle</dt><dd>AP_PANEL_MACH_HOLD</dd><dt>Panel Mach Hold + On</dt><dd>AP_PANEL_MACH_ON</dd><dt>Panel Mach Hold + Off</dt><dd>AP_PANEL_MACH_OFF</dd><dt>N1 Hold + Toggle</dt><dd>AP_N1_HOLD</dd><dt>Nav1 Hold + Toggle</dt><dd>AP_NAV1_HOLD</dd><dt>Nav1 Hold + On</dt><dd>AP_NAV1_HOLD_ON</dd><dt>Nav1 Hold + Off</dt><dd>AP_NAV1_HOLD_OFF</dd><dt>Vertical Speed + Toggle</dt><dd>AP_VS_HOLD</dd><dt>Vertical Speed + On</dt><dd>AP_VS_ON</dd><dt>Vertical Speed + Off</dt><dd>AP_VS_OFF</dd><dt>Panel Vertical Speed + On</dt><dd>AP_PANEL_VS_ON</dd><dt>Panel Vertical Speed + Off</dt><dd>AP_PANEL_VS_OFF</dd><dt>Wing Leveler + Toggle</dt><dd>AP_WING_LEVELER</dd><dt>Wing Leveler + On</dt><dd>AP_WING_LEVELER_ON</dd><dt>Wing Leveler + Off</dt><dd>AP_WING_LEVELER_OFF</dd><dt>Yaw Dampener + Toggle</dt><dd>YAW_DAMPER_TOGGLE</dd><dt>Yaw Dampener + On</dt><dd>YAW_DAMPER_ON</dd><dt>Yaw Dampener + Off</dt><dd>YAW_DAMPER_OFF</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Attitude Hold Pitch Value Adj/Sel</td><td></td><td>
Attitude Hold Pitch Value  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Select</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li></ul> &nbsp; </td>
<td><dl><dt>Select</dt><dd>AP_PITCH_REF_SELECT</dd><dt>Increase</dt><dd>AP_PITCH_REF_INC_UP</dd><dt>Decrease</dt><dd>AP_PITCH_REF_INC_DN</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Attitude Hold Pitch Value Set</td><td></td><td>
Set Attitude Hold Pitch Value to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dd>AP_PITCH_REF_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Auto Brake</td><td></td><td>
Auto Brake -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Disarm</li><li style='padding: 0 5px; font-weight: normal'>Set Low</li><li style='padding: 0 5px; font-weight: normal'>Set Medium</li><li style='padding: 0 5px; font-weight: normal'>Set Maximum</li></ul> &nbsp; </td>
<td><dl><dt>Increase</dt><dd>INC_AUTOBRAKE_CONTROL</dd><dt>Decrease</dt><dd>INC_AUTOBRAKE_CONTROL</dd><dt>Disarm</dt><dd>AUTOBRAKE_DISARM</dd><dt>Set Low</dt><dd>AUTOBRAKE_LO_SET</dd><dt>Set Medium</dt><dd>AUTOBRAKE_MED_SET</dd><dt>Set Maximum</dt><dd>AUTOBRAKE_HI_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Auto Brake Set</td><td></td><td>
Set Auto Brake Value to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;4<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dd>SET_AUTOBRAKE_CONTROL</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Auto Throttle</td><td></td><td>
Toggle Auto Throttle -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Arm</li><li style='padding: 0 5px; font-weight: normal'>GoAround</li><li style='padding: 0 5px; font-weight: normal'>Disconnect</li></ul> &nbsp; </td>
<td><dl><dt>Arm</dt><dd>AUTO_THROTTLE_ARM</dd><dt>GoAround</dt><dd>AUTO_THROTTLE_TO_GA</dd><dt>Disconnect</dt><dd>AUTO_THROTTLE_DISCONNECT</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Flight Director Switches</td><td></td><td>
Toggle Flight Director  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Master</li><li style='padding: 0 5px; font-weight: normal'>Pitch Sync</li></ul> &nbsp;  Switch</td>
<td><dl><dt>Master</dt><dd>TOGGLE_FLIGHT_DIRECTOR</dd><dt>Pitch Sync</dt><dd>SYNC_FLIGHT_DIRECTOR_PITCH</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Heading Hold Value Adj/Sel</td><td></td><td>
Heading Hold Value -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Select</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li></ul> &nbsp; </td>
<td><dl><dt>Select</dt><dd>HEADING_BUG_SELECT</dd><dt>Increase</dt><dd>HEADING_BUG_INC</dd><dt>Decrease</dt><dd>HEADING_BUG_DEC</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Heading Hold Value Set</td><td></td><td>
Set Heading Hold Value -  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;359.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>HEADING_BUG_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Mach Hold Value Adjust/Hold</td><td></td><td>
Mach Hold Value -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Hold Current</li></ul> &nbsp; </td>
<td><dl><dt>Increase</dt><dd>AP_MACH_VAR_INC</dd><dt>Decrease</dt><dd>AP_MACH_VAR_DEC</dd><dt>Hold Current</dt><dd>AP_PANEL_MACH_HOLD_TOGGLE</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Mach Hold Value Set</td><td></td><td>
Set Mach Hold Value to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;20.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>AP_MACH_VAR_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Max. Bank Angle Adjust</td><td></td><td>
Max Bank Angle -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li></ul> &nbsp; </td>
<td><dl><dt>Increase</dt><dd>AP_MAX_BANK_INC</dd><dt>Decrease</dt><dd>AP_MAX_BANK_DEC</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Max. Bank Set</td><td></td><td>
Set Max Bank  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Limit Preset</li><li style='padding: 0 5px; font-weight: normal'>Angle</li><li style='padding: 0 5px; font-weight: normal'>Velocity</li></ul> &nbsp;  Value to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;180.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Limit Preset</dt><dd>AP_MAX_BANK_SET</dd><dt>Angle</dt><dd>AP_MAX_BANK_ANGLE_SET</dd><dt>Velocity</dt><dd>AP_MAX_BANK_VELOCITY_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>N1 Reference Value Adjust/Hold</td><td></td><td>
N1 Reference Value -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Hold Current</li></ul> &nbsp; </td>
<td><dl><dt>Increase</dt><dd>AP_N1_REF_INC</dd><dt>Decrease</dt><dd>AP_N1_REF_DEC</dd><dt>Hold Current</dt><dd>AP_N1_HOLD</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>N1 Reference Value Set</td><td></td><td>
Set N1 Reference Value to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;150.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>AP_N1_REF_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Nav Mode Select</td><td></td><td>
Select Nav Mode  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li></ul> &nbsp; </td>
<td><dl><dt>1</dt><dd>AP_NAV_SELECT_SET</dd><dt>2</dt><dd>AP_NAV_SELECT_SET</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Vertical Speed Value Adj/Sel/Hold</td><td></td><td>
Vertical Speed Value -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Select</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Hold Current</li></ul> &nbsp; </td>
<td><dl><dt>Select</dt><dd>VSI_BUG_SELECT</dd><dt>Increase</dt><dd>AP_VS_VAR_INC</dd><dt>Decrease</dt><dd>AP_VS_VAR_DEC</dd><dt>Hold Current</dt><dd>AP_VS_VAR_SET_CURRENT</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Vertical Speed Value Set</td><td></td><td>
Vertical Speed Hold  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Set English</li><li style='padding: 0 5px; font-weight: normal'>Set Metric</li></ul> &nbsp;  to Value  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-5000.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;5000.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Set English</dt><dd>AP_VS_VAR_SET_ENGLISH</dd><dt>Set Metric</dt><dd>AP_VS_VAR_SET_METRIC</dd></dl></td>
<td align='center'>&#9745;</td></tr>
</table>


<a id='autopilot-connectors'></a>

#### Connectors
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th></tr>
<tr valign='top'><td>Airspeed Hold Value Set</td><td></td><td>
Set Airspeed Hold
in Value Range (kts): <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;50000.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;50000.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>AP_SPD_VAR_SET</dd></dl></td>
<tr valign='top'><td>Attitude Hold Pitch Value Set</td><td></td><td>
Set Attitude Pitch Hold
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>AP_PITCH_REF_SET</dd></dl></td>
<tr valign='top'><td>Auto Brake Set</td><td></td><td>
Set Auto Brake
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;4<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;4<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>SET_AUTOBRAKE_CONTROL</dd></dl></td>
<tr valign='top'><td>Heading Hold Value Set</td><td></td><td>
Set Heading Hold
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;359.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;359.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>HEADING_BUG_SET</dd></dl></td>
<tr valign='top'><td>Mach Hold Value Set</td><td></td><td>
Set Mach Hold
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;20.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;20.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>AP_MACH_VAR_SET</dd></dl></td>
<tr valign='top'><td>Max. Bank Set</td><td></td><td>
Set Max Bank  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Limit Preset</li><li style='padding: 0 5px; font-weight: normal'>Angle</li><li style='padding: 0 5px; font-weight: normal'>Velocity</li></ul> &nbsp; in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;180.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;180.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Limit Preset</dt><dd>AP_MAX_BANK_SET</dd><dt>Angle</dt><dd>AP_MAX_BANK_ANGLE_SET</dd><dt>Velocity</dt><dd>AP_MAX_BANK_VELOCITY_SET</dd></dl></td>
<tr valign='top'><td>N1 Reference Value Set</td><td></td><td>
Set N1 Reference
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;150.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;150.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>AP_N1_REF_SET</dd></dl></td>
<tr valign='top'><td>Vertical Speed Value Set</td><td></td><td>
Vertical Speed Hold  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Set English</li><li style='padding: 0 5px; font-weight: normal'>Set Metric</li></ul> &nbsp; in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-5000.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;5000.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-5000.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;5000.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Set English</dt><dd>AP_VS_VAR_SET_ENGLISH</dd><dt>Set Metric</dt><dd>AP_VS_VAR_SET_METRIC</dd></dl></td>
</table>


<a id='autopilot-states'></a>

#### States
 **Base Id:** MSFSTouchPortalPlugin.AutoPilot.State.

| Id | SimVar Name | Description | Unit | Format | DefaultValue |
| --- | --- | --- | --- | --- | --- |
| AutoThrottleArm | AUTOPILOT THROTTLE ARM | Auto Throttle Armed | Bool |  |  |
| AutoThrottleGoAround | AUTOPILOT TAKEOFF POWER ACTIVE | Auto Throttle GoAround | Bool |  |  |
| AutoPilotAirSpeedHold | AUTOPILOT AIRSPEED HOLD | AutoPilot Air Speed Status | Bool |  |  |
| AutoPilotAirSpeedVar | AUTOPILOT AIRSPEED HOLD VAR | AutoPilot Air Speed Value | knots | 0.0# |  |
| AutoPilotAltitudeHold | AUTOPILOT ALTITUDE LOCK | AutoPilot Altitude Status | Bool |  |  |
| AutoPilotAltitudeVar | AUTOPILOT ALTITUDE LOCK VAR | AutoPilot Altitude Value | feet |  |  |
| AutoPilotApproachHold | AUTOPILOT APPROACH HOLD | AutoPilot Approach Status | Bool |  |  |
| AutoPilotAttitudeHold | AUTOPILOT ATTITUDE HOLD | AutoPilot Attitude Status | Bool |  |  |
| AutoPilotAvailable | AUTOPILOT AVAILABLE | AutoPilot Availability | Bool |  |  |
| AutoPilotBackCourseHold | AUTOPILOT BACKCOURSE HOLD | AutoPilot Back Course Status | Bool |  |  |
| AutoPilotFlightDirector | AUTOPILOT FLIGHT DIRECTOR ACTIVE | AutoPilot Flight Director Status | Bool |  |  |
| AutoPilotHeadingVar | AUTOPILOT HEADING LOCK DIR | AutoPilot Heading Direction | degrees | F0 |  |
| AutoPilotHeadingHold | AUTOPILOT HEADING LOCK | AutoPilot Heading Status | Bool |  |  |
| AutoPilotMach | AUTOPILOT MACH HOLD | AutoPilot Mach Hold | Bool |  |  |
| AutoPilotMachVar | AUTOPILOT MACH HOLD VAR | AutoPilot Mach Value | number | 0.## |  |
| AutoPilotMaster | AUTOPILOT MASTER | AutoPilot Master Status | Bool |  |  |
| AutoPilotBanking | AUTOPILOT MAX BANK | AutoPilot Max Bank Angle | degrees | F2 |  |
| AutoPilotNavSelected | AUTOPILOT NAV SELECTED | AutoPilot Nav Selected Index | number |  |  |
| AutoPilotNav1Hold | AUTOPILOT NAV1 LOCK | AutoPilot Nav1 Status | Bool |  |  |
| AutoPilotAttitudeVar | AUTOPILOT PITCH HOLD REF | AutoPilot Pitch Reference Value | degrees | F2 |  |
| AutoPilotVerticalSpeedHold | AUTOPILOT VERTICAL HOLD | AutoPilot Vertical Speed Status | Bool |  |  |
| AutoPilotVerticalSpeedVar | AUTOPILOT VERTICAL HOLD VAR | AutoPilot Vertical Speed Value | feet/minute |  |  |
| AutoPilotWingLeveler | AUTOPILOT WING LEVELER | AutoPilot Wing Leveler | Bool |  |  |
| AutoPilotFlightDirectorCurrentBank | AUTOPILOT FLIGHT DIRECTOR BANK | Flight Director Current Bank | degrees | F2 |  |
| AutoPilotFlightDirectorCurrentPitch | AUTOPILOT FLIGHT DIRECTOR PITCH | Flight Director Current Pitch | degrees | F2 |  |
| AutoPilotPitchHold | AUTOPILOT PITCH HOLD | The status of Auto Pilot Pitch Hold button | Bool |  |  |
| AutoPilotYawDampener | AUTOPILOT YAW DAMPER | Yaw Dampener Status | Bool |  |  |


</details>

---

### Radio & Navigation
<details><summary><sub>Click to expand</sub></summary>

[Actions](#communication-actions) | [Connectors](#communication-connectors) | [States](#communication-states)

<a id='communication-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>ADF Adjust</td><td></td><td>
ADF  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li></ul> &nbsp;  -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Standby Swap</li><li style='padding: 0 5px; font-weight: normal'>Decrement frequency by 1 KHz</li><li style='padding: 0 5px; font-weight: normal'>Increment frequency by 1 KHz</li><li style='padding: 0 5px; font-weight: normal'>Decrement frequency by 10 KHz</li><li style='padding: 0 5px; font-weight: normal'>Increment frequency by 10 KHz</li><li style='padding: 0 5px; font-weight: normal'>Decrement frequency by 100 KHz</li><li style='padding: 0 5px; font-weight: normal'>Increment frequency by 100 KHz</li><li style='padding: 0 5px; font-weight: normal'>Decrement frequency by 1 KHz with carry</li><li style='padding: 0 5px; font-weight: normal'>Increment frequency by 1 KHz with carry</li><li style='padding: 0 5px; font-weight: normal'>Decrement frequency by 0.1 KHz with carry</li><li style='padding: 0 5px; font-weight: normal'>Increment frequency by 0.1 KHz with carry</li><li style='padding: 0 5px; font-weight: normal'>Volume Increase</li><li style='padding: 0 5px; font-weight: normal'>Volume Decrease</li><li style='padding: 0 5px; font-weight: normal'>Decrement Card by 1° (ADF1 Only)</li><li style='padding: 0 5px; font-weight: normal'>Increment Card by 1° (ADF1 Only)</li><li style='padding: 0 5px; font-weight: normal'>IDENT Disable</li><li style='padding: 0 5px; font-weight: normal'>IDENT Enable</li><li style='padding: 0 5px; font-weight: normal'>IDENT Toggle</li></ul> &nbsp; </td>
<td><dl><dt>1 + Standby Swap</dt><dd>ADF1_RADIO_SWAP</dd><dt>1 + Decrement frequency by 1 KHz</dt><dd>ADF_1_DEC</dd><dt>1 + Increment frequency by 1 KHz</dt><dd>ADF_1_INC</dd><dt>1 + Decrement frequency by 10 KHz</dt><dd>ADF_10_DEC</dd><dt>1 + Increment frequency by 10 KHz</dt><dd>ADF_10_INC</dd><dt>1 + Decrement frequency by 100 KHz</dt><dd>ADF_100_DEC</dd><dt>1 + Increment frequency by 100 KHz</dt><dd>ADF_100_INC</dd><dt>1 + Decrement frequency by 1 KHz with carry</dt><dd>ADF1_WHOLE_DEC</dd><dt>1 + Increment frequency by 1 KHz with carry</dt><dd>ADF1_WHOLE_INC</dd><dt>1 + Decrement frequency by 0.1 KHz with carry</dt><dd>ADF1_RADIO_TENTHS_DEC</dd><dt>1 + Increment frequency by 0.1 KHz with carry</dt><dd>ADF1_RADIO_TENTHS_INC</dd><dt>1 + Volume Increase</dt><dd>ADF_VOLUME_INC</dd><dt>1 + Volume Decrease</dt><dd>ADF_VOLUME_DEC</dd><dt>1 + Decrement Card by 1° (ADF1 Only)</dt><dd>ADF_CARD_DEC</dd><dt>1 + Increment Card by 1° (ADF1 Only)</dt><dd>ADF_CARD_INC</dd><dt>1 + IDENT Disable</dt><dd>RADIO_ADF_IDENT_DISABLE</dd><dt>1 + IDENT Enable</dt><dd>RADIO_ADF_IDENT_ENABLE</dd><dt>1 + IDENT Toggle</dt><dd>RADIO_ADF_IDENT_TOGGLE</dd><dt>2 + Standby Swap</dt><dd>ADF2_RADIO_SWAP</dd><dt>2 + Decrement frequency by 1 KHz</dt><dd>ADF2_1_DEC</dd><dt>2 + Increment frequency by 1 KHz</dt><dd>ADF2_1_INC</dd><dt>2 + Decrement frequency by 10 KHz</dt><dd>ADF2_10_DEC</dd><dt>2 + Increment frequency by 10 KHz</dt><dd>ADF2_10_INC</dd><dt>2 + Decrement frequency by 100 KHz</dt><dd>ADF2_100_DEC</dd><dt>2 + Increment frequency by 100 KHz</dt><dd>ADF2_100_INC</dd><dt>2 + Decrement frequency by 1 KHz with carry</dt><dd>ADF2_WHOLE_DEC</dd><dt>2 + Increment frequency by 1 KHz with carry</dt><dd>ADF2_WHOLE_INC</dd><dt>2 + Decrement frequency by 0.1 KHz with carry</dt><dd>ADF2_RADIO_TENTHS_DEC</dd><dt>2 + Increment frequency by 0.1 KHz with carry</dt><dd>ADF2_RADIO_TENTHS_INC</dd><dt>2 + Volume Increase</dt><dd>ADF2_VOLUME_INC</dd><dt>2 + Volume Decrease</dt><dd>ADF2_VOLUME_DEC</dd><dt>2 + IDENT Disable</dt><dd>RADIO_ADF2_IDENT_DISABLE</dd><dt>2 + IDENT Enable</dt><dd>RADIO_ADF2_IDENT_ENABLE</dd><dt>2 + IDENT Toggle</dt><dd>RADIO_ADF2_IDENT_TOGGLE</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>ADF Values Set</td><td></td><td>
Set ADF  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Active Frequency (BCD32)</li><li style='padding: 0 5px; font-weight: normal'>IDENT (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Needle (radians)</li><li style='padding: 0 5px; font-weight: normal'>Outside Source (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Standby Frequency (BCD32)</li><li style='padding: 0 5px; font-weight: normal'>Volume (0-100)</li></ul> &nbsp;  to Value  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<td><dl><dt>1 + Active Frequency (BCD32)</dt><dd>ADF_COMPLETE_SET</dd><dt>1 + IDENT (0/1)</dt><dd>RADIO_ADF_IDENT_SET</dd><dt>1 + Needle (radians)</dt><dd>ADF_NEEDLE_SET</dd><dt>1 + Outside Source (0/1)</dt><dd>ADF_OUTSIDE_SOURCE</dd><dt>1 + Standby Frequency (BCD32)</dt><dd>ADF_STBY_SET</dd><dt>1 + Volume (0-100)</dt><dd>ADF_VOLUME_SET</dd><dt>2 + Active Frequency (BCD32)</dt><dd>ADF2_COMPLETE_SET</dd><dt>2 + IDENT (0/1)</dt><dd>RADIO_ADF2_IDENT_SET</dd><dt>2 + Needle (radians)</dt><dd>ADF2_NEEDLE_SET</dd><dt>2 + Outside Source (0/1)</dt><dd>ADF2_OUTSIDE_SOURCE</dd><dt>2 + Standby Frequency (BCD32)</dt><dd>ADF2_STBY_SET</dd><dt>2 + Volume (0-100)</dt><dd>ADF2_VOLUME_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Radio Interaction</td><td></td><td>
Radio  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>COM1</li><li style='padding: 0 5px; font-weight: normal'>COM2</li><li style='padding: 0 5px; font-weight: normal'>COM3</li><li style='padding: 0 5px; font-weight: normal'>NAV1</li><li style='padding: 0 5px; font-weight: normal'>NAV2</li><li style='padding: 0 5px; font-weight: normal'>NAV3</li><li style='padding: 0 5px; font-weight: normal'>NAV4</li></ul> &nbsp;  -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Standby Swap</li><li style='padding: 0 5px; font-weight: normal'>Decrease 1Mhz</li><li style='padding: 0 5px; font-weight: normal'>Increase 1 MHz</li><li style='padding: 0 5px; font-weight: normal'>Decrease 25 KHz</li><li style='padding: 0 5px; font-weight: normal'>Decrease 25 KHz w/ Carry Digits</li><li style='padding: 0 5px; font-weight: normal'>Increase 25 KHz</li><li style='padding: 0 5px; font-weight: normal'>Increase 25 KHz w/ Carry Digits</li><li style='padding: 0 5px; font-weight: normal'>Autoswitch Toggle</li><li style='padding: 0 5px; font-weight: normal'>Volume Increase</li><li style='padding: 0 5px; font-weight: normal'>Volume Decrease</li><li style='padding: 0 5px; font-weight: normal'>Pilot Transmit Select (COM only)</li><li style='padding: 0 5px; font-weight: normal'>Copilot Transmit Select (COM only)</li><li style='padding: 0 5px; font-weight: normal'>Receive Select (COM only)</li><li style='padding: 0 5px; font-weight: normal'>Receive De-select (COM only)</li><li style='padding: 0 5px; font-weight: normal'>Toggle Spacing Mode (COM only)</li><li style='padding: 0 5px; font-weight: normal'>Copilot Transmit Select (COM1 only)</li></ul> &nbsp; </td>
<td><dl><dt>COM1 + Standby Swap</dt><dd>COM1_RADIO_SWAP</dd><dt>COM1 + Decrease 1Mhz</dt><dd>COM_RADIO_WHOLE_DEC</dd><dt>COM1 + Increase 1 MHz</dt><dd>COM_RADIO_WHOLE_INC</dd><dt>COM1 + Decrease 25 KHz</dt><dd>COM_RADIO_FRACT_DEC</dd><dt>COM1 + Decrease 25 KHz w/ Carry Digits</dt><dd>COM_RADIO_FRACT_DEC_CARRY</dd><dt>COM1 + Increase 25 KHz</dt><dd>COM_RADIO_FRACT_INC</dd><dt>COM1 + Increase 25 KHz w/ Carry Digits</dt><dd>COM_RADIO_FRACT_INC_CARRY</dd><dt>COM1 + Autoswitch Toggle</dt><dd>RADIO_COMM1_AUTOSWITCH_TOGGLE</dd><dt>COM1 + Volume Increase</dt><dd>COM1_VOLUME_INC</dd><dt>COM1 + Volume Decrease</dt><dd>COM1_VOLUME_DEC</dd><dt>COM1 + Pilot Transmit Select (COM only)</dt><dd>PILOT_TRANSMITTER_SET</dd><dt>COM1 + Copilot Transmit Select (COM only)</dt><dd>COPILOT_TRANSMITTER_SET</dd><dt>COM1 + Receive Select (COM only)</dt><dd>COM1_RECEIVE_SELECT</dd><dt>COM1 + Receive De-select (COM only)</dt><dd>COM1_RECEIVE_SELECT</dd><dt>COM1 + Toggle Spacing Mode (COM only)</dt><dd>COM_1_SPACING_MODE_SWITCH</dd><dt>COM2 + Standby Swap</dt><dd>COM2_RADIO_SWAP</dd><dt>COM2 + Decrease 1Mhz</dt><dd>COM2_RADIO_WHOLE_DEC</dd><dt>COM2 + Increase 1 MHz</dt><dd>COM2_RADIO_WHOLE_INC</dd><dt>COM2 + Decrease 25 KHz</dt><dd>COM2_RADIO_FRACT_DEC</dd><dt>COM2 + Decrease 25 KHz w/ Carry Digits</dt><dd>COM2_RADIO_FRACT_DEC_CARRY</dd><dt>COM2 + Increase 25 KHz</dt><dd>COM2_RADIO_FRACT_INC</dd><dt>COM2 + Increase 25 KHz w/ Carry Digits</dt><dd>COM2_RADIO_FRACT_INC_CARRY</dd><dt>COM2 + Autoswitch Toggle</dt><dd>RADIO_COMM2_AUTOSWITCH_TOGGLE</dd><dt>COM2 + Volume Increase</dt><dd>COM2_VOLUME_INC</dd><dt>COM2 + Volume Decrease</dt><dd>COM2_VOLUME_DEC</dd><dt>COM2 + Pilot Transmit Select (COM only)</dt><dd>PILOT_TRANSMITTER_SET</dd><dt>COM2 + Copilot Transmit Select (COM1 only)</dt><dd>COPILOT_TRANSMITTER_SET</dd><dt>COM2 + Receive Select (COM only)</dt><dd>COM2_RECEIVE_SELECT</dd><dt>COM2 + Receive De-select (COM only)</dt><dd>COM2_RECEIVE_SELECT</dd><dt>COM2 + Toggle Spacing Mode (COM only)</dt><dd>COM_2_SPACING_MODE_SWITCH</dd><dt>COM3 + Standby Swap</dt><dd>COM3_RADIO_SWAP</dd><dt>COM3 + Decrease 1Mhz</dt><dd>COM3_RADIO_WHOLE_DEC</dd><dt>COM3 + Increase 1 MHz</dt><dd>COM3_RADIO_WHOLE_INC</dd><dt>COM3 + Decrease 25 KHz</dt><dd>COM3_RADIO_FRACT_DEC</dd><dt>COM3 + Decrease 25 KHz w/ Carry Digits</dt><dd>COM3_RADIO_FRACT_DEC_CARRY</dd><dt>COM3 + Increase 25 KHz</dt><dd>COM3_RADIO_FRACT_INC</dd><dt>COM3 + Increase 25 KHz w/ Carry Digits</dt><dd>COM3_RADIO_FRACT_INC_CARRY</dd><dt>COM3 + Volume Increase</dt><dd>COM3_VOLUME_INC</dd><dt>COM3 + Volume Decrease</dt><dd>COM3_VOLUME_DEC</dd><dt>COM3 + Pilot Transmit Select (COM only)</dt><dd>PILOT_TRANSMITTER_SET</dd><dt>COM3 + Copilot Transmit Select (COM only)</dt><dd>COPILOT_TRANSMITTER_SET</dd><dt>COM3 + Receive Select (COM only)</dt><dd>COM3_RECEIVE_SELECT</dd><dt>COM3 + Receive De-select (COM only)</dt><dd>COM3_RECEIVE_SELECT</dd><dt>COM3 + Toggle Spacing Mode (COM only)</dt><dd>COM_3_SPACING_MODE_SWITCH</dd><dt>NAV1 + Standby Swap</dt><dd>NAV1_RADIO_SWAP</dd><dt>NAV1 + Decrease 1Mhz</dt><dd>NAV1_RADIO_WHOLE_DEC</dd><dt>NAV1 + Increase 1 MHz</dt><dd>NAV1_RADIO_WHOLE_INC</dd><dt>NAV1 + Decrease 25 KHz</dt><dd>NAV1_RADIO_FRACT_DEC</dd><dt>NAV1 + Decrease 25 KHz w/ Carry Digits</dt><dd>NAV1_RADIO_FRACT_DEC_CARRY</dd><dt>NAV1 + Increase 25 KHz</dt><dd>NAV1_RADIO_FRACT_INC</dd><dt>NAV1 + Increase 25 KHz w/ Carry Digits</dt><dd>NAV1_RADIO_FRACT_INC_CARRY</dd><dt>NAV1 + Autoswitch Toggle</dt><dd>RADIO_NAV1_AUTOSWITCH_TOGGLE</dd><dt>NAV1 + Volume Increase</dt><dd>NAV1_VOLUME_INC</dd><dt>NAV1 + Volume Decrease</dt><dd>NAV1_VOLUME_DEC</dd><dt>NAV2 + Standby Swap</dt><dd>NAV2_RADIO_SWAP</dd><dt>NAV2 + Decrease 1Mhz</dt><dd>NAV2_RADIO_WHOLE_DEC</dd><dt>NAV2 + Increase 1 MHz</dt><dd>NAV2_RADIO_WHOLE_INC</dd><dt>NAV2 + Decrease 25 KHz</dt><dd>NAV2_RADIO_FRACT_DEC</dd><dt>NAV2 + Decrease 25 KHz w/ Carry Digits</dt><dd>NAV2_RADIO_FRACT_DEC_CARRY</dd><dt>NAV2 + Increase 25 KHz</dt><dd>NAV2_RADIO_FRACT_INC</dd><dt>NAV2 + Increase 25 KHz w/ Carry Digits</dt><dd>NAV2_RADIO_FRACT_INC_CARRY</dd><dt>NAV2 + Autoswitch Toggle</dt><dd>RADIO_NAV2_AUTOSWITCH_TOGGLE</dd><dt>NAV2 + Volume Increase</dt><dd>NAV2_VOLUME_INC</dd><dt>NAV2 + Volume Decrease</dt><dd>NAV2_VOLUME_DEC</dd><dt>NAV3 + Standby Swap</dt><dd>NAV3_RADIO_SWAP</dd><dt>NAV3 + Decrease 1Mhz</dt><dd>NAV3_RADIO_WHOLE_DEC</dd><dt>NAV3 + Increase 1 MHz</dt><dd>NAV3_RADIO_WHOLE_INC</dd><dt>NAV3 + Decrease 25 KHz</dt><dd>NAV3_RADIO_FRACT_DEC</dd><dt>NAV3 + Decrease 25 KHz w/ Carry Digits</dt><dd>NAV3_RADIO_FRACT_DEC_CARRY</dd><dt>NAV3 + Increase 25 KHz</dt><dd>NAV3_RADIO_FRACT_INC</dd><dt>NAV3 + Increase 25 KHz w/ Carry Digits</dt><dd>NAV3_RADIO_FRACT_INC_CARRY</dd><dt>NAV3 + Volume Increase</dt><dd>NAV3_VOLUME_INC</dd><dt>NAV3 + Volume Decrease</dt><dd>NAV3_VOLUME_DEC</dd><dt>NAV4 + Standby Swap</dt><dd>NAV4_RADIO_SWAP</dd><dt>NAV4 + Decrease 1Mhz</dt><dd>NAV4_RADIO_WHOLE_DEC</dd><dt>NAV4 + Increase 1 MHz</dt><dd>NAV4_RADIO_WHOLE_INC</dd><dt>NAV4 + Decrease 25 KHz</dt><dd>NAV4_RADIO_FRACT_DEC</dd><dt>NAV4 + Decrease 25 KHz w/ Carry Digits</dt><dd>NAV4_RADIO_FRACT_DEC_CARRY</dd><dt>NAV4 + Increase 25 KHz</dt><dd>NAV4_RADIO_FRACT_INC</dd><dt>NAV4 + Increase 25 KHz w/ Carry Digits</dt><dd>NAV4_RADIO_FRACT_INC_CARRY</dd><dt>NAV4 + Volume Increase</dt><dd>NAV4_VOLUME_INC</dd><dt>NAV4 + Volume Decrease</dt><dd>NAV4_VOLUME_DEC</dd><dt>COM1 + Transmit Select</dt><dd>COM1_TRANSMIT_SELECT</dd><dt>COM2 + Transmit Select</dt><dd>COM2_TRANSMIT_SELECT</dd><dt>COM3 + Transmit Select</dt><dd>COM3_TRANSMIT_SELECT</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Radio Values Set</td><td></td><td>
Set Radio  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>COM1</li><li style='padding: 0 5px; font-weight: normal'>COM2</li><li style='padding: 0 5px; font-weight: normal'>COM3</li><li style='padding: 0 5px; font-weight: normal'>NAV1</li><li style='padding: 0 5px; font-weight: normal'>NAV2</li><li style='padding: 0 5px; font-weight: normal'>NAV3</li><li style='padding: 0 5px; font-weight: normal'>NAV4</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Frequency (Hz)</li><li style='padding: 0 5px; font-weight: normal'>Frequency (BCD16)</li><li style='padding: 0 5px; font-weight: normal'>Standby Frequency (Hz)</li><li style='padding: 0 5px; font-weight: normal'>Standby Frequency (BCD16)</li><li style='padding: 0 5px; font-weight: normal'>Stored Frequency (Hz) (COM only)</li><li style='padding: 0 5px; font-weight: normal'>Stored Frequency (BCD16) (COM only)</li><li style='padding: 0 5px; font-weight: normal'>Volume (0.0-1.0)</li><li style='padding: 0 5px; font-weight: normal'>Receive Select (0/1) (COM only)</li></ul> &nbsp;  to Value  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<td><dl><dt>COM1 + Frequency (Hz)</dt><dd>COM_RADIO_SET_HZ</dd><dt>COM1 + Frequency (BCD16)</dt><dd>COM_RADIO_SET</dd><dt>COM1 + Standby Frequency (Hz)</dt><dd>COM_STBY_RADIO_SET_HZ</dd><dt>COM1 + Standby Frequency (BCD16)</dt><dd>COM_STBY_RADIO_SET</dd><dt>COM1 + Stored Frequency (Hz) (COM only)</dt><dd>COM1_STORED_FREQUENCY_SET_HZ</dd><dt>COM1 + Stored Frequency (BCD16) (COM only)</dt><dd>COM1_STORED_FREQUENCY_SET</dd><dt>COM1 + Volume (0.0-1.0)</dt><dd>COM1_VOLUME_SET</dd><dt>COM1 + Receive Select (0/1) (COM only)</dt><dd>COM1_RECEIVE_SELECT</dd><dt>COM2 + Frequency (Hz)</dt><dd>COM2_RADIO_SET_HZ</dd><dt>COM2 + Frequency (BCD16)</dt><dd>COM2_RADIO_SET</dd><dt>COM2 + Standby Frequency (Hz)</dt><dd>COM2_STBY_RADIO_SET_HZ</dd><dt>COM2 + Standby Frequency (BCD16)</dt><dd>COM2_STBY_RADIO_SET</dd><dt>COM2 + Stored Frequency (Hz) (COM only)</dt><dd>COM2_STORED_FREQUENCY_SET_HZ</dd><dt>COM2 + Stored Frequency (BCD16) (COM only)</dt><dd>COM2_STORED_FREQUENCY_SET</dd><dt>COM2 + Volume (0.0-1.0)</dt><dd>COM2_VOLUME_SET</dd><dt>COM2 + Receive Select (0/1) (COM only)</dt><dd>COM2_RECEIVE_SELECT</dd><dt>COM3 + Frequency (Hz)</dt><dd>COM3_RADIO_SET_HZ</dd><dt>COM3 + Frequency (BCD16)</dt><dd>COM3_RADIO_SET</dd><dt>COM3 + Standby Frequency (Hz)</dt><dd>COM3_STBY_RADIO_SET_HZ</dd><dt>COM3 + Standby Frequency (BCD16)</dt><dd>COM3_STBY_RADIO_SET</dd><dt>COM3 + Stored Frequency (Hz) (COM only)</dt><dd>COM3_STORED_FREQUENCY_SET_HZ</dd><dt>COM3 + Stored Frequency (BCD16) (COM only)</dt><dd>COM3_STORED_FREQUENCY_SET</dd><dt>COM3 + Volume (0.0-1.0)</dt><dd>COM3_VOLUME_SET</dd><dt>COM3 + Receive Select (0/1) (COM only)</dt><dd>COM3_RECEIVE_SELECT</dd><dt>NAV1 + Frequency (Hz)</dt><dd>NAV1_RADIO_SET_HZ</dd><dt>NAV1 + Frequency (BCD16)</dt><dd>NAV1_RADIO_SET</dd><dt>NAV1 + Standby Frequency (Hz)</dt><dd>NAV1_STBY_SET_HZ</dd><dt>NAV1 + Standby Frequency (BCD16)</dt><dd>NAV1_STBY_SET</dd><dt>NAV1 + Volume (0.0-1.0)</dt><dd>NAV1_VOLUME_SET</dd><dt>NAV2 + Frequency (Hz)</dt><dd>NAV2_RADIO_SET_HZ</dd><dt>NAV2 + Frequency (BCD16)</dt><dd>NAV2_RADIO_SET</dd><dt>NAV2 + Standby Frequency (Hz)</dt><dd>NAV2_STBY_SET_HZ</dd><dt>NAV2 + Standby Frequency (BCD16)</dt><dd>NAV2_STBY_SET</dd><dt>NAV2 + Volume (0.0-1.0)</dt><dd>NAV2_VOLUME_SET</dd><dt>NAV3 + Frequency (Hz)</dt><dd>NAV3_RADIO_SET_HZ</dd><dt>NAV3 + Frequency (BCD16)</dt><dd>NAV3_RADIO_SET</dd><dt>NAV3 + Standby Frequency (Hz)</dt><dd>NAV3_STBY_SET_HZ</dd><dt>NAV3 + Standby Frequency (BCD16)</dt><dd>NAV3_STBY_SET</dd><dt>NAV3 + Volume (0.0-1.0)</dt><dd>NAV3_VOLUME_SET</dd><dt>NAV4 + Frequency (Hz)</dt><dd>NAV4_RADIO_SET_HZ</dd><dt>NAV4 + Frequency (BCD16)</dt><dd>NAV4_RADIO_SET</dd><dt>NAV4 + Standby Frequency (Hz)</dt><dd>NAV4_STBY_SET_HZ</dd><dt>NAV4 + Standby Frequency (BCD16)</dt><dd>NAV4_STBY_SET</dd><dt>NAV4 + Volume (0.0-1.0)</dt><dd>NAV4_VOLUME_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Transponder Adjust</td><td></td><td>
Transponder Action:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>IDENT Off</li><li style='padding: 0 5px; font-weight: normal'>IDENT On</li><li style='padding: 0 5px; font-weight: normal'>IDENT Toggle</li><li style='padding: 0 5px; font-weight: normal'>Cycle Selected Digit for +/-</li><li style='padding: 0 5px; font-weight: normal'>Decrement the first digit</li><li style='padding: 0 5px; font-weight: normal'>Increment the first digit</li><li style='padding: 0 5px; font-weight: normal'>Decrement the second digit</li><li style='padding: 0 5px; font-weight: normal'>Increment the second digit</li><li style='padding: 0 5px; font-weight: normal'>Decrement the third digit</li><li style='padding: 0 5px; font-weight: normal'>Increment the third digit</li><li style='padding: 0 5px; font-weight: normal'>Decrement the fourth digit</li><li style='padding: 0 5px; font-weight: normal'>Increment the fourth digit</li><li style='padding: 0 5px; font-weight: normal'>Decrement the fourth digit with carry</li><li style='padding: 0 5px; font-weight: normal'>Increment the fourth digit with carry</li></ul> &nbsp; </td>
<td><dl><dt>IDENT Off</dt><dd>XPNDR_IDENT_OFF</dd><dt>IDENT On</dt><dd>XPNDR_IDENT_ON</dd><dt>IDENT Toggle</dt><dd>XPNDR_IDENT_TOGGLE</dd><dt>Cycle Selected Digit for +/-</dt><dd>XPNDR</dd><dt>Decrement the first digit</dt><dd>XPNDR_1000_DEC</dd><dt>Increment the first digit</dt><dd>XPNDR_1000_INC</dd><dt>Decrement the second digit</dt><dd>XPNDR_100_DEC</dd><dt>Increment the second digit</dt><dd>XPNDR_100_INC</dd><dt>Decrement the third digit</dt><dd>XPNDR_10_DEC</dd><dt>Increment the third digit</dt><dd>XPNDR_10_INC</dd><dt>Decrement the fourth digit</dt><dd>XPNDR_1_DEC</dd><dt>Increment the fourth digit</dt><dd>XPNDR_1_INC</dd><dt>Decrement the fourth digit with carry</dt><dd>XPNDR_DEC_CARRY</dd><dt>Increment the fourth digit with carry</dt><dd>XPNDR_INC_CARRY</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Transponder Set</td><td></td><td>
Set Transponder  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Frequency Code (BCD16)</li><li style='padding: 0 5px; font-weight: normal'>IDENT (0/1)</li></ul> &nbsp;  to Value  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;30583<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Frequency Code (BCD16)</dt><dd>XPNDR_SET</dd><dt>IDENT (0/1)</dt><dd>XPNDR_IDENT_SET</dd></dl></td>
<td align='center'></td></tr>
</table>


<a id='communication-connectors'></a>

#### Connectors
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th></tr>
<tr valign='top'><td>ADF Values Set</td><td></td><td>
Set ADF  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Active Frequency (BCD32)</li><li style='padding: 0 5px; font-weight: normal'>IDENT (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Needle (radians)</li><li style='padding: 0 5px; font-weight: normal'>Outside Source (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Standby Frequency (BCD32)</li><li style='padding: 0 5px; font-weight: normal'>Volume (0-100)</li></ul> &nbsp;  in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<td><dl><dt>1 + Active Frequency (BCD32)</dt><dd>ADF_COMPLETE_SET</dd><dt>1 + IDENT (0/1)</dt><dd>RADIO_ADF_IDENT_SET</dd><dt>1 + Needle (radians)</dt><dd>ADF_NEEDLE_SET</dd><dt>1 + Outside Source (0/1)</dt><dd>ADF_OUTSIDE_SOURCE</dd><dt>1 + Standby Frequency (BCD32)</dt><dd>ADF_STBY_SET</dd><dt>1 + Volume (0-100)</dt><dd>ADF_VOLUME_SET</dd><dt>2 + Active Frequency (BCD32)</dt><dd>ADF2_COMPLETE_SET</dd><dt>2 + IDENT (0/1)</dt><dd>RADIO_ADF2_IDENT_SET</dd><dt>2 + Needle (radians)</dt><dd>ADF2_NEEDLE_SET</dd><dt>2 + Outside Source (0/1)</dt><dd>ADF2_OUTSIDE_SOURCE</dd><dt>2 + Standby Frequency (BCD32)</dt><dd>ADF2_STBY_SET</dd><dt>2 + Volume (0-100)</dt><dd>ADF2_VOLUME_SET</dd></dl></td>
<tr valign='top'><td>Radio Values Set</td><td></td><td>
Set Radio  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>COM1</li><li style='padding: 0 5px; font-weight: normal'>COM2</li><li style='padding: 0 5px; font-weight: normal'>COM3</li><li style='padding: 0 5px; font-weight: normal'>NAV1</li><li style='padding: 0 5px; font-weight: normal'>NAV2</li><li style='padding: 0 5px; font-weight: normal'>NAV3</li><li style='padding: 0 5px; font-weight: normal'>NAV4</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Frequency (Hz)</li><li style='padding: 0 5px; font-weight: normal'>Frequency (BCD16)</li><li style='padding: 0 5px; font-weight: normal'>Standby Frequency (Hz)</li><li style='padding: 0 5px; font-weight: normal'>Standby Frequency (BCD16)</li><li style='padding: 0 5px; font-weight: normal'>Stored Frequency (Hz) (COM only)</li><li style='padding: 0 5px; font-weight: normal'>Stored Frequency (BCD16) (COM only)</li><li style='padding: 0 5px; font-weight: normal'>Volume (0.0-1.0)</li><li style='padding: 0 5px; font-weight: normal'>Receive Select (0/1) (COM only)</li></ul> &nbsp; in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<td><dl><dt>COM1 + Frequency (Hz)</dt><dd>COM_RADIO_SET_HZ</dd><dt>COM1 + Frequency (BCD16)</dt><dd>COM_RADIO_SET</dd><dt>COM1 + Standby Frequency (Hz)</dt><dd>COM_STBY_RADIO_SET_HZ</dd><dt>COM1 + Standby Frequency (BCD16)</dt><dd>COM_STBY_RADIO_SET</dd><dt>COM1 + Stored Frequency (Hz) (COM only)</dt><dd>COM1_STORED_FREQUENCY_SET_HZ</dd><dt>COM1 + Stored Frequency (BCD16) (COM only)</dt><dd>COM1_STORED_FREQUENCY_SET</dd><dt>COM1 + Volume (0.0-1.0)</dt><dd>COM1_VOLUME_SET</dd><dt>COM1 + Receive Select (0/1) (COM only)</dt><dd>COM1_RECEIVE_SELECT</dd><dt>COM2 + Frequency (Hz)</dt><dd>COM2_RADIO_SET_HZ</dd><dt>COM2 + Frequency (BCD16)</dt><dd>COM2_RADIO_SET</dd><dt>COM2 + Standby Frequency (Hz)</dt><dd>COM2_STBY_RADIO_SET_HZ</dd><dt>COM2 + Standby Frequency (BCD16)</dt><dd>COM2_STBY_RADIO_SET</dd><dt>COM2 + Stored Frequency (Hz) (COM only)</dt><dd>COM2_STORED_FREQUENCY_SET_HZ</dd><dt>COM2 + Stored Frequency (BCD16) (COM only)</dt><dd>COM2_STORED_FREQUENCY_SET</dd><dt>COM2 + Volume (0.0-1.0)</dt><dd>COM2_VOLUME_SET</dd><dt>COM2 + Receive Select (0/1) (COM only)</dt><dd>COM2_RECEIVE_SELECT</dd><dt>COM3 + Frequency (Hz)</dt><dd>COM3_RADIO_SET_HZ</dd><dt>COM3 + Frequency (BCD16)</dt><dd>COM3_RADIO_SET</dd><dt>COM3 + Standby Frequency (Hz)</dt><dd>COM3_STBY_RADIO_SET_HZ</dd><dt>COM3 + Standby Frequency (BCD16)</dt><dd>COM3_STBY_RADIO_SET</dd><dt>COM3 + Stored Frequency (Hz) (COM only)</dt><dd>COM3_STORED_FREQUENCY_SET_HZ</dd><dt>COM3 + Stored Frequency (BCD16) (COM only)</dt><dd>COM3_STORED_FREQUENCY_SET</dd><dt>COM3 + Volume (0.0-1.0)</dt><dd>COM3_VOLUME_SET</dd><dt>COM3 + Receive Select (0/1) (COM only)</dt><dd>COM3_RECEIVE_SELECT</dd><dt>NAV1 + Frequency (Hz)</dt><dd>NAV1_RADIO_SET_HZ</dd><dt>NAV1 + Frequency (BCD16)</dt><dd>NAV1_RADIO_SET</dd><dt>NAV1 + Standby Frequency (Hz)</dt><dd>NAV1_STBY_SET_HZ</dd><dt>NAV1 + Standby Frequency (BCD16)</dt><dd>NAV1_STBY_SET</dd><dt>NAV1 + Volume (0.0-1.0)</dt><dd>NAV1_VOLUME_SET</dd><dt>NAV2 + Frequency (Hz)</dt><dd>NAV2_RADIO_SET_HZ</dd><dt>NAV2 + Frequency (BCD16)</dt><dd>NAV2_RADIO_SET</dd><dt>NAV2 + Standby Frequency (Hz)</dt><dd>NAV2_STBY_SET_HZ</dd><dt>NAV2 + Standby Frequency (BCD16)</dt><dd>NAV2_STBY_SET</dd><dt>NAV2 + Volume (0.0-1.0)</dt><dd>NAV2_VOLUME_SET</dd><dt>NAV3 + Frequency (Hz)</dt><dd>NAV3_RADIO_SET_HZ</dd><dt>NAV3 + Frequency (BCD16)</dt><dd>NAV3_RADIO_SET</dd><dt>NAV3 + Standby Frequency (Hz)</dt><dd>NAV3_STBY_SET_HZ</dd><dt>NAV3 + Standby Frequency (BCD16)</dt><dd>NAV3_STBY_SET</dd><dt>NAV3 + Volume (0.0-1.0)</dt><dd>NAV3_VOLUME_SET</dd><dt>NAV4 + Frequency (Hz)</dt><dd>NAV4_RADIO_SET_HZ</dd><dt>NAV4 + Frequency (BCD16)</dt><dd>NAV4_RADIO_SET</dd><dt>NAV4 + Standby Frequency (Hz)</dt><dd>NAV4_STBY_SET_HZ</dd><dt>NAV4 + Standby Frequency (BCD16)</dt><dd>NAV4_STBY_SET</dd><dt>NAV4 + Volume (0.0-1.0)</dt><dd>NAV4_VOLUME_SET</dd></dl></td>
</table>


<a id='communication-states'></a>

#### States
 **Base Id:** MSFSTouchPortalPlugin.Communication.State.

| Id | SimVar Name | Description | Unit | Format | DefaultValue |
| --- | --- | --- | --- | --- | --- |
| Com1ActiveFrequency | COM ACTIVE FREQUENCY:1 | The frequency of the active COM1 radio | MHz | 0.000# |  |
| Com2ActiveFrequency | COM ACTIVE FREQUENCY:2 | The frequency of the active COM2 radio | MHz | 0.000# |  |
| Nav1ActiveFrequency | NAV ACTIVE FREQUENCY:1 | The frequency of the active NAV1 radio | MHz | 0.000# |  |
| Nav2ActiveFrequency | NAV ACTIVE FREQUENCY:2 | The frequency of the active NAV2 radio | MHz | 0.000# |  |
| Com1StandbyFrequency | COM STANDBY FREQUENCY:1 | The frequency of the standby COM1 radio | MHz | 0.000# |  |
| Com2StandbyFrequency | COM STANDBY FREQUENCY:2 | The frequency of the standby COM2 radio | MHz | 0.000# |  |
| Nav1StandbyFrequency | NAV STANDBY FREQUENCY:1 | The frequency of the standby NAV1 radio | MHz | 0.000# |  |
| Nav2StandbyFrequency | NAV STANDBY FREQUENCY:2 | The frequency of the standby NAV2 radio | MHz | 0.000# |  |


</details>

---

### Electrical
<details><summary><sub>Click to expand</sub></summary>

[Actions](#electrical-actions) | [Connectors](#electrical-connectors) | [States](#electrical-states)

<a id='electrical-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>Alternator Control</td><td></td><td>
 <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>Turn On</li><li style='padding: 0 5px; font-weight: normal'>Turn Off</li></ul> &nbsp;  Alternator at Index  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;99<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Toggle</dt><dd>TOGGLE_MASTER_ALTERNATOR</dd><dt>Turn On</dt><dd>ALTERNATOR_ON</dd><dt>Turn Off</dt><dd>ALTERNATOR_OFF</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Alternator Toggle</td><td></td><td>
Toggle Alternator -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Master</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; </td>
<td><dl><dt>Master</dt><dd>TOGGLE_MASTER_ALTERNATOR</dd><dt>1</dt><dd>TOGGLE_ALTERNATOR1</dd><dt>2</dt><dd>TOGGLE_ALTERNATOR2</dd><dt>3</dt><dd>TOGGLE_ALTERNATOR3</dd><dt>4</dt><dd>TOGGLE_ALTERNATOR4</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Avionics Master Switch</td><td></td><td>
Avionics  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Master Toggle</li><li style='padding: 0 5px; font-weight: normal'>Master 1 Off</li><li style='padding: 0 5px; font-weight: normal'>Master 1 On</li><li style='padding: 0 5px; font-weight: normal'>Master 2 Off</li><li style='padding: 0 5px; font-weight: normal'>Master 2 On</li></ul> &nbsp; </td>
<td><dl><dt>Master Toggle</dt><dd>TOGGLE_AVIONICS_MASTER</dd><dt>Master 1 Off</dt><dd>AVIONICS_MASTER_1_OFF</dd><dt>Master 1 On</dt><dd>AVIONICS_MASTER_1_ON</dd><dt>Master 2 Off</dt><dd>AVIONICS_MASTER_2_OFF</dd><dt>Master 2 On</dt><dd>AVIONICS_MASTER_2_ON</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>External Power</td><td>External Power Control.</td><td>
External Power  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>Off</li><li style='padding: 0 5px; font-weight: normal'>On</li></ul> &nbsp;  at index  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;99<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Toggle</dt><dd>TOGGLE_EXTERNAL_POWER</dd><dt>Off</dt><dd>SET_EXTERNAL_POWER</dd><dt>On</dt><dd>SET_EXTERNAL_POWER</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Landing Lights Switch/Direction</td><td></td><td>
Landing Lights  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>On</li><li style='padding: 0 5px; font-weight: normal'>Off</li><li style='padding: 0 5px; font-weight: normal'>Left</li><li style='padding: 0 5px; font-weight: normal'>Right</li><li style='padding: 0 5px; font-weight: normal'>Up</li><li style='padding: 0 5px; font-weight: normal'>Down</li><li style='padding: 0 5px; font-weight: normal'>Home</li></ul> &nbsp;  at circuit index  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;99<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Toggle</dt><dd>LANDING_LIGHTS_TOGGLE</dd><dt>On</dt><dd>LANDING_LIGHTS_ON</dd><dt>Off</dt><dd>LANDING_LIGHTS_OFF</dd><dt>Left</dt><dd>LANDING_LIGHT_LEFT</dd><dt>Right</dt><dd>LANDING_LIGHT_RIGHT</dd><dt>Up</dt><dd>LANDING_LIGHT_UP</dd><dt>Down</dt><dd>LANDING_LIGHT_DOWN</dd><dt>Home</dt><dd>LANDING_LIGHT_HOME</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Light Dimming</td><td></td><td>
Set Light Potentiometer  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>0</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li><li style='padding: 0 5px; font-weight: normal'>5</li><li style='padding: 0 5px; font-weight: normal'>6</li><li style='padding: 0 5px; font-weight: normal'>7</li><li style='padding: 0 5px; font-weight: normal'>8</li><li style='padding: 0 5px; font-weight: normal'>9</li><li style='padding: 0 5px; font-weight: normal'>10</li><li style='padding: 0 5px; font-weight: normal'>11</li><li style='padding: 0 5px; font-weight: normal'>12</li><li style='padding: 0 5px; font-weight: normal'>13</li><li style='padding: 0 5px; font-weight: normal'>14</li><li style='padding: 0 5px; font-weight: normal'>15</li><li style='padding: 0 5px; font-weight: normal'>16</li><li style='padding: 0 5px; font-weight: normal'>17</li><li style='padding: 0 5px; font-weight: normal'>18</li><li style='padding: 0 5px; font-weight: normal'>19</li><li style='padding: 0 5px; font-weight: normal'>20</li><li style='padding: 0 5px; font-weight: normal'>21</li><li style='padding: 0 5px; font-weight: normal'>22</li><li style='padding: 0 5px; font-weight: normal'>23</li><li style='padding: 0 5px; font-weight: normal'>24</li><li style='padding: 0 5px; font-weight: normal'>25</li><li style='padding: 0 5px; font-weight: normal'>26</li><li style='padding: 0 5px; font-weight: normal'>27</li><li style='padding: 0 5px; font-weight: normal'>28</li><li style='padding: 0 5px; font-weight: normal'>29</li><li style='padding: 0 5px; font-weight: normal'>30</li></ul> &nbsp;  to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;100<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dt>0</dt><dd>LIGHT_POTENTIOMETER_SET</dd><dt>1</dt><dd>LIGHT_POTENTIOMETER_1_SET</dd><dt>2</dt><dd>LIGHT_POTENTIOMETER_2_SET</dd><dt>3</dt><dd>LIGHT_POTENTIOMETER_3_SET</dd><dt>4</dt><dd>LIGHT_POTENTIOMETER_4_SET</dd><dt>5</dt><dd>LIGHT_POTENTIOMETER_5_SET</dd><dt>6</dt><dd>LIGHT_POTENTIOMETER_6_SET</dd><dt>7</dt><dd>LIGHT_POTENTIOMETER_7_SET</dd><dt>8</dt><dd>LIGHT_POTENTIOMETER_8_SET</dd><dt>9</dt><dd>LIGHT_POTENTIOMETER_9_SET</dd><dt>10</dt><dd>LIGHT_POTENTIOMETER_10_SET</dd><dt>11</dt><dd>LIGHT_POTENTIOMETER_11_SET</dd><dt>12</dt><dd>LIGHT_POTENTIOMETER_12_SET</dd><dt>13</dt><dd>LIGHT_POTENTIOMETER_13_SET</dd><dt>14</dt><dd>LIGHT_POTENTIOMETER_14_SET</dd><dt>15</dt><dd>LIGHT_POTENTIOMETER_15_SET</dd><dt>16</dt><dd>LIGHT_POTENTIOMETER_16_SET</dd><dt>17</dt><dd>LIGHT_POTENTIOMETER_17_SET</dd><dt>18</dt><dd>LIGHT_POTENTIOMETER_18_SET</dd><dt>19</dt><dd>LIGHT_POTENTIOMETER_19_SET</dd><dt>20</dt><dd>LIGHT_POTENTIOMETER_20_SET</dd><dt>21</dt><dd>LIGHT_POTENTIOMETER_21_SET</dd><dt>22</dt><dd>LIGHT_POTENTIOMETER_22_SET</dd><dt>23</dt><dd>LIGHT_POTENTIOMETER_23_SET</dd><dt>24</dt><dd>LIGHT_POTENTIOMETER_24_SET</dd><dt>25</dt><dd>LIGHT_POTENTIOMETER_25_SET</dd><dt>26</dt><dd>LIGHT_POTENTIOMETER_26_SET</dd><dt>27</dt><dd>LIGHT_POTENTIOMETER_27_SET</dd><dt>28</dt><dd>LIGHT_POTENTIOMETER_28_SET</dd><dt>29</dt><dd>LIGHT_POTENTIOMETER_29_SET</dd><dt>30</dt><dd>LIGHT_POTENTIOMETER_30_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Light Switch Control</td><td>Light Switch Controls. NOTE: The 'All' and 'Circuit' types can only be Toggled.</td><td>
Switch  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>Beacon</li><li style='padding: 0 5px; font-weight: normal'>Cabin</li><li style='padding: 0 5px; font-weight: normal'>Glareshield</li><li style='padding: 0 5px; font-weight: normal'>Landing</li><li style='padding: 0 5px; font-weight: normal'>Logo</li><li style='padding: 0 5px; font-weight: normal'>Nav</li><li style='padding: 0 5px; font-weight: normal'>Panel</li><li style='padding: 0 5px; font-weight: normal'>Pedestal</li><li style='padding: 0 5px; font-weight: normal'>Recognition</li><li style='padding: 0 5px; font-weight: normal'>Strobe</li><li style='padding: 0 5px; font-weight: normal'>Taxi</li><li style='padding: 0 5px; font-weight: normal'>Wing</li><li style='padding: 0 5px; font-weight: normal'>Circuit</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>On</li><li style='padding: 0 5px; font-weight: normal'>Off</li></ul> &nbsp;  at circuit index  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;99<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>All + Toggle</dt><dd>ALL_LIGHTS_TOGGLE</dd><dt>Beacon + Toggle</dt><dd>TOGGLE_BEACON_LIGHTS</dd><dt>Cabin + Toggle</dt><dd>TOGGLE_CABIN_LIGHTS</dd><dt>Glareshield + Toggle</dt><dd>GLARESHIELD_LIGHTS_TOGGLE</dd><dt>Landing + Toggle</dt><dd>LANDING_LIGHTS_TOGGLE</dd><dt>Logo + Toggle</dt><dd>TOGGLE_LOGO_LIGHTS</dd><dt>Nav + Toggle</dt><dd>TOGGLE_NAV_LIGHTS</dd><dt>Panel + Toggle</dt><dd>PANEL_LIGHTS_TOGGLE</dd><dt>Pedestal + Toggle</dt><dd>PEDESTRAL_LIGHTS_TOGGLE</dd><dt>Recognition + Toggle</dt><dd>TOGGLE_RECOGNITION_LIGHTS</dd><dt>Strobe + Toggle</dt><dd>STROBES_TOGGLE</dd><dt>Taxi + Toggle</dt><dd>TOGGLE_TAXI_LIGHTS</dd><dt>Wing + Toggle</dt><dd>TOGGLE_WING_LIGHTS</dd><dt>Circuit + Toggle</dt><dd>ELECTRICAL_CIRCUIT_TOGGLE</dd><dt>Beacon + On</dt><dd>BEACON_LIGHTS_ON</dd><dt>Cabin + On</dt><dd>CABIN_LIGHTS_ON</dd><dt>Glareshield + On</dt><dd>GLARESHIELD_LIGHTS_ON</dd><dt>Landing + On</dt><dd>LANDING_LIGHTS_ON</dd><dt>Logo + On</dt><dd>LOGO_LIGHTS_SET</dd><dt>Nav + On</dt><dd>NAV_LIGHTS_ON</dd><dt>Panel + On</dt><dd>PANEL_LIGHTS_ON</dd><dt>Pedestal + On</dt><dd>PEDESTRAL_LIGHTS_ON</dd><dt>Recognition + On</dt><dd>RECOGNITION_LIGHTS_SET</dd><dt>Strobe + On</dt><dd>STROBES_ON</dd><dt>Taxi + On</dt><dd>TAXI_LIGHTS_ON</dd><dt>Wing + On</dt><dd>WING_LIGHTS_ON</dd><dt>Beacon + Off</dt><dd>BEACON_LIGHTS_OFF</dd><dt>Cabin + Off</dt><dd>CABIN_LIGHTS_OFF</dd><dt>Glareshield + Off</dt><dd>GLARESHIELD_LIGHTS_OFF</dd><dt>Landing + Off</dt><dd>LANDING_LIGHTS_OFF</dd><dt>Logo + Off</dt><dd>LOGO_LIGHTS_SET</dd><dt>Nav + Off</dt><dd>NAV_LIGHTS_OFF</dd><dt>Panel + Off</dt><dd>PANEL_LIGHTS_OFF</dd><dt>Pedestal + Off</dt><dd>PEDESTRAL_LIGHTS_OFF</dd><dt>Recognition + Off</dt><dd>RECOGNITION_LIGHTS_SET</dd><dt>Strobe + Off</dt><dd>STROBES_OFF</dd><dt>Taxi + Off</dt><dd>TAXI_LIGHTS_OFF</dd><dt>Wing + Off</dt><dd>WING_LIGHTS_OFF</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Master Battery</td><td></td><td>
Toggle Master Battery</td>
<td><dl><dd>TOGGLE_MASTER_BATTERY</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Master Battery & Alternator</td><td></td><td>
Toggle Master Battery & Alternator</td>
<td><dl><dd>TOGGLE_MASTER_BATTERY_ALTERNATOR</dd></dl></td>
<td align='center'></td></tr>
</table>


<a id='electrical-connectors'></a>

#### Connectors
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th></tr>
<tr valign='top'><td>Light Dimming</td><td></td><td>
Set Light Potentiometer  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>0</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li><li style='padding: 0 5px; font-weight: normal'>5</li><li style='padding: 0 5px; font-weight: normal'>6</li><li style='padding: 0 5px; font-weight: normal'>7</li><li style='padding: 0 5px; font-weight: normal'>8</li><li style='padding: 0 5px; font-weight: normal'>9</li><li style='padding: 0 5px; font-weight: normal'>10</li><li style='padding: 0 5px; font-weight: normal'>11</li><li style='padding: 0 5px; font-weight: normal'>12</li><li style='padding: 0 5px; font-weight: normal'>13</li><li style='padding: 0 5px; font-weight: normal'>14</li><li style='padding: 0 5px; font-weight: normal'>15</li><li style='padding: 0 5px; font-weight: normal'>16</li><li style='padding: 0 5px; font-weight: normal'>17</li><li style='padding: 0 5px; font-weight: normal'>18</li><li style='padding: 0 5px; font-weight: normal'>19</li><li style='padding: 0 5px; font-weight: normal'>20</li><li style='padding: 0 5px; font-weight: normal'>21</li><li style='padding: 0 5px; font-weight: normal'>22</li><li style='padding: 0 5px; font-weight: normal'>23</li><li style='padding: 0 5px; font-weight: normal'>24</li><li style='padding: 0 5px; font-weight: normal'>25</li><li style='padding: 0 5px; font-weight: normal'>26</li><li style='padding: 0 5px; font-weight: normal'>27</li><li style='padding: 0 5px; font-weight: normal'>28</li><li style='padding: 0 5px; font-weight: normal'>29</li><li style='padding: 0 5px; font-weight: normal'>30</li></ul> &nbsp; in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;100<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;100<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>0</dt><dd>LIGHT_POTENTIOMETER_SET</dd><dt>1</dt><dd>LIGHT_POTENTIOMETER_1_SET</dd><dt>2</dt><dd>LIGHT_POTENTIOMETER_2_SET</dd><dt>3</dt><dd>LIGHT_POTENTIOMETER_3_SET</dd><dt>4</dt><dd>LIGHT_POTENTIOMETER_4_SET</dd><dt>5</dt><dd>LIGHT_POTENTIOMETER_5_SET</dd><dt>6</dt><dd>LIGHT_POTENTIOMETER_6_SET</dd><dt>7</dt><dd>LIGHT_POTENTIOMETER_7_SET</dd><dt>8</dt><dd>LIGHT_POTENTIOMETER_8_SET</dd><dt>9</dt><dd>LIGHT_POTENTIOMETER_9_SET</dd><dt>10</dt><dd>LIGHT_POTENTIOMETER_10_SET</dd><dt>11</dt><dd>LIGHT_POTENTIOMETER_11_SET</dd><dt>12</dt><dd>LIGHT_POTENTIOMETER_12_SET</dd><dt>13</dt><dd>LIGHT_POTENTIOMETER_13_SET</dd><dt>14</dt><dd>LIGHT_POTENTIOMETER_14_SET</dd><dt>15</dt><dd>LIGHT_POTENTIOMETER_15_SET</dd><dt>16</dt><dd>LIGHT_POTENTIOMETER_16_SET</dd><dt>17</dt><dd>LIGHT_POTENTIOMETER_17_SET</dd><dt>18</dt><dd>LIGHT_POTENTIOMETER_18_SET</dd><dt>19</dt><dd>LIGHT_POTENTIOMETER_19_SET</dd><dt>20</dt><dd>LIGHT_POTENTIOMETER_20_SET</dd><dt>21</dt><dd>LIGHT_POTENTIOMETER_21_SET</dd><dt>22</dt><dd>LIGHT_POTENTIOMETER_22_SET</dd><dt>23</dt><dd>LIGHT_POTENTIOMETER_23_SET</dd><dt>24</dt><dd>LIGHT_POTENTIOMETER_24_SET</dd><dt>25</dt><dd>LIGHT_POTENTIOMETER_25_SET</dd><dt>26</dt><dd>LIGHT_POTENTIOMETER_26_SET</dd><dt>27</dt><dd>LIGHT_POTENTIOMETER_27_SET</dd><dt>28</dt><dd>LIGHT_POTENTIOMETER_28_SET</dd><dt>29</dt><dd>LIGHT_POTENTIOMETER_29_SET</dd><dt>30</dt><dd>LIGHT_POTENTIOMETER_30_SET</dd></dl></td>
</table>


<a id='electrical-states'></a>

#### States
 **Base Id:** MSFSTouchPortalPlugin.Electrical.State.

| Id | SimVar Name | Description | Unit | Format | DefaultValue |
| --- | --- | --- | --- | --- | --- |
| AvionicsMasterSwitch | AVIONICS MASTER SWITCH | Avionics Master Switch | Bool |  |  |
| LightBeaconOn | LIGHT BEACON | Light Beacon Switch Status | Bool |  |  |
| LightBrakeOn | LIGHT BRAKE ON | Light Brake Switch or Light Status | Bool |  |  |
| LightCabinOn | LIGHT CABIN | Light Cabin Switch Status | Bool |  |  |
| LightHeadOn | LIGHT HEAD ON | Light Head Switch or Light Status | Bool |  |  |
| LightLandingOn | LIGHT LANDING | Light Landing Switch Status | Bool |  |  |
| LightLogoOn | LIGHT LOGO | Light Logo Switch Status | Bool |  |  |
| LightNavOn | LIGHT NAV | Light Nav Switch Status | Bool |  |  |
| LightPanelOn | LIGHT PANEL | Light Panel Switch Status | Bool |  |  |
| LightRecognitionOn | LIGHT RECOGNITION | Light Recognition Switch Status | Bool |  |  |
| LightStrobeOn | LIGHT STROBE | Light Strobe Switch Status | Bool |  |  |
| LightTaxiOn | LIGHT TAXI | Light Taxi Switch Status | Bool |  |  |
| LightWingOn | LIGHT WING | Light Wing Switch Status | Bool |  |  |
| MasterAlternator | GENERAL ENG MASTER ALTERNATOR:1 | Master Alternator Status | Bool |  |  |
| MasterBattery | ELECTRICAL MASTER BATTERY | Master Battery Status | Bool |  |  |


</details>

---

### Engine
<details><summary><sub>Click to expand</sub></summary>

[Actions](#engine-actions) | [Connectors](#engine-connectors) | [States](#engine-states)

<a id='engine-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>Afterburner Toggle</td><td></td><td>
Toggle Afterburner(s):  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; </td>
<td><dl><dt>All</dt><dd>TOGGLE_AFTERBURNER</dd><dt>1</dt><dd>TOGGLE_AFTERBURNER1</dd><dt>2</dt><dd>TOGGLE_AFTERBURNER1</dd><dt>3</dt><dd>TOGGLE_AFTERBURNER1</dd><dt>4</dt><dd>TOGGLE_AFTERBURNER1</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Condition Lever Adjust</td><td></td><td>
Condition Lever  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Increment</li><li style='padding: 0 5px; font-weight: normal'>Decrement</li></ul> &nbsp; </td>
<td><dl><dt>All + Increment</dt><dd>CONDITION_LEVER_INC</dd><dt>1 + Increment</dt><dd>CONDITION_LEVER_1_INC</dd><dt>2 + Increment</dt><dd>CONDITION_LEVER_2_INC</dd><dt>3 + Increment</dt><dd>CONDITION_LEVER_3_INC</dd><dt>4 + Increment</dt><dd>CONDITION_LEVER_4_INC</dd><dt>All + Decrement</dt><dd>CONDITION_LEVER_DEC</dd><dt>1 + Decrement</dt><dd>CONDITION_LEVER_1_DEC</dd><dt>2 + Decrement</dt><dd>CONDITION_LEVER_2_DEC</dd><dt>3 + Decrement</dt><dd>CONDITION_LEVER_3_DEC</dd><dt>4 + Decrement</dt><dd>CONDITION_LEVER_4_DEC</dd><dt>All + Set to High Idle</dt><dd>CONDITION_LEVER_HIGH_IDLE</dd><dt>1 + Set to High Idle</dt><dd>CONDITION_LEVER_1_HIGH_IDLE</dd><dt>2 + Set to High Idle</dt><dd>CONDITION_LEVER_2_HIGH_IDLE</dd><dt>3 + Set to High Idle</dt><dd>CONDITION_LEVER_3_HIGH_IDLE</dd><dt>4 + Set to High Idle</dt><dd>CONDITION_LEVER_4_HIGH_IDLE</dd><dt>All + Set to Low Idle</dt><dd>CONDITION_LEVER_LOW_IDLE</dd><dt>1 + Set to Low Idle</dt><dd>CONDITION_LEVER_1_LOW_IDLE</dd><dt>2 + Set to Low Idle</dt><dd>CONDITION_LEVER_2_LOW_IDLE</dd><dt>3 + Set to Low Idle</dt><dd>CONDITION_LEVER_3_LOW_IDLE</dd><dt>4 + Set to Low Idle</dt><dd>CONDITION_LEVER_4_LOW_IDLE</dd><dt>All + Cutoff</dt><dd>CONDITION_LEVER_CUT_OFF</dd><dt>1 + Cutoff</dt><dd>CONDITION_LEVER_1_CUT_OFF</dd><dt>2 + Cutoff</dt><dd>CONDITION_LEVER_2_CUT_OFF</dd><dt>3 + Cutoff</dt><dd>CONDITION_LEVER_3_CUT_OFF</dd><dt>4 + Cutoff</dt><dd>CONDITION_LEVER_4_CUT_OFF</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Condition Lever Set</td><td></td><td>
Set Condition Lever  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Position</li><li style='padding: 0 5px; font-weight: normal'>Axis</li></ul> &nbsp;  to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  (Position: 0 - 2, Axis: 0 - 100)</td>
<td><dl><dt>All + Position</dt><dd>CONDITION_LEVER_SET</dd><dt>1 + Position</dt><dd>CONDITION_LEVER_1_SET</dd><dt>2 + Position</dt><dd>CONDITION_LEVER_2_SET</dd><dt>3 + Position</dt><dd>CONDITION_LEVER_3_SET</dd><dt>4 + Position</dt><dd>CONDITION_LEVER_4_SET</dd><dt>All + Axis</dt><dd>AXIS_CONDITION_LEVER_SET</dd><dt>1 + Axis</dt><dd>AXIS_CONDITION_LEVER_1_SET</dd><dt>2 + Axis</dt><dd>AXIS_CONDITION_LEVER_2_SET</dd><dt>3 + Axis</dt><dd>AXIS_CONDITION_LEVER_3_SET</dd><dt>4 + Axis</dt><dd>AXIS_CONDITION_LEVER_4_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Engine Auto Start/Shutdown</td><td>Start/Shutdown Engine</td><td>
Engine -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Start</li><li style='padding: 0 5px; font-weight: normal'>Shutdown</li></ul> &nbsp; </td>
<td><dl><dt>Start</dt><dd>ENGINE_AUTO_START</dd><dt>Shutdown</dt><dd>ENGINE_AUTO_SHUTDOWN</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Engine Master Set</td><td></td><td>
Set Engine  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  Master Switch to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;1<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  (0/1)</td>
<td><dl><dt>All</dt><dd>ENGINE_MASTER_SET</dd><dt>1</dt><dd>ENGINE_MASTER_1_SET</dd><dt>2</dt><dd>ENGINE_MASTER_2_SET</dd><dt>3</dt><dd>ENGINE_MASTER_3_SET</dd><dt>4</dt><dd>ENGINE_MASTER_4_SET</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Engine Master Toggle</td><td></td><td>
Toggle Engine Master Switch  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; </td>
<td><dl><dt>All</dt><dd>ENGINE_MASTER_TOGGLE</dd><dt>1</dt><dd>ENGINE_MASTER_1_TOGGLE</dd><dt>2</dt><dd>ENGINE_MASTER_2_TOGGLE</dd><dt>3</dt><dd>ENGINE_MASTER_3_TOGGLE</dd><dt>4</dt><dd>ENGINE_MASTER_4_TOGGLE</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Magnetos Switch - All</td><td></td><td>
All Magnetos -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Start</li><li style='padding: 0 5px; font-weight: normal'>Off</li><li style='padding: 0 5px; font-weight: normal'>Right</li><li style='padding: 0 5px; font-weight: normal'>Left</li><li style='padding: 0 5px; font-weight: normal'>Both</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Select (for +/-)</li></ul> &nbsp; </td>
<td><dl><dt>Start</dt><dd>MAGNETO_START</dd><dt>Off</dt><dd>MAGNETO_OFF</dd><dt>Right</dt><dd>MAGNETO_RIGHT</dd><dt>Left</dt><dd>MAGNETO_LEFT</dd><dt>Both</dt><dd>MAGNETO_BOTH</dd><dt>Decrease</dt><dd>MAGNETO_DECR</dd><dt>Increase</dt><dd>MAGNETO_INCR</dd><dt>Select (for +/-)</dt><dd>MAGNETO</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Magnetos Switch - Individual</td><td></td><td>
Magneto  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Start</li><li style='padding: 0 5px; font-weight: normal'>Off</li><li style='padding: 0 5px; font-weight: normal'>Right</li><li style='padding: 0 5px; font-weight: normal'>Left</li><li style='padding: 0 5px; font-weight: normal'>Both</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Increase</li></ul> &nbsp; </td>
<td><dl><dt>1 + Start</dt><dd>MAGNETO1_START</dd><dt>1 + Off</dt><dd>MAGNETO1_OFF</dd><dt>1 + Right</dt><dd>MAGNETO1_RIGHT</dd><dt>1 + Left</dt><dd>MAGNETO1_LEFT</dd><dt>1 + Both</dt><dd>MAGNETO1_BOTH</dd><dt>1 + Decrease</dt><dd>MAGNETO1_DECR</dd><dt>1 + Increase</dt><dd>MAGNETO1_INCR</dd><dt>2 + Start</dt><dd>MAGNETO2_START</dd><dt>2 + Off</dt><dd>MAGNETO2_OFF</dd><dt>2 + Right</dt><dd>MAGNETO2_RIGHT</dd><dt>2 + Left</dt><dd>MAGNETO2_LEFT</dd><dt>2 + Both</dt><dd>MAGNETO2_BOTH</dd><dt>2 + Decrease</dt><dd>MAGNETO2_DECR</dd><dt>2 + Increase</dt><dd>MAGNETO2_INCR</dd><dt>3 + Start</dt><dd>MAGNETO3_START</dd><dt>3 + Off</dt><dd>MAGNETO3_OFF</dd><dt>3 + Right</dt><dd>MAGNETO3_RIGHT</dd><dt>3 + Left</dt><dd>MAGNETO3_LEFT</dd><dt>3 + Both</dt><dd>MAGNETO3_BOTH</dd><dt>3 + Decrease</dt><dd>MAGNETO3_DECR</dd><dt>3 + Increase</dt><dd>MAGNETO3_INCR</dd><dt>4 + Start</dt><dd>MAGNETO4_START</dd><dt>4 + Off</dt><dd>MAGNETO4_OFF</dd><dt>4 + Right</dt><dd>MAGNETO4_RIGHT</dd><dt>4 + Left</dt><dd>MAGNETO4_LEFT</dd><dt>4 + Both</dt><dd>MAGNETO4_BOTH</dd><dt>4 + Decrease</dt><dd>MAGNETO4_DECR</dd><dt>4 + Increase</dt><dd>MAGNETO4_INCR</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Magnetos Switch Set</td><td></td><td>
Set Magneto Switch  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  to position  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;4<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dt>1</dt><dd>MAGNETO1_SET</dd><dt>2</dt><dd>MAGNETO2_SET</dd><dt>3</dt><dd>MAGNETO3_SET</dd><dt>4</dt><dd>MAGNETO4_SET</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Master Ignition Switch</td><td>Toggle Master Ignition Switch</td><td>
Toggle Master Ignition Switch</td>
<td><dl><dd>TOGGLE_MASTER_IGNITION_SWITCH</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Mixture Adjust - All</td><td></td><td>
All Mixtures -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Rich</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Increase Small</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Decrease Small</li><li style='padding: 0 5px; font-weight: normal'>Lean</li><li style='padding: 0 5px; font-weight: normal'>Best</li></ul> &nbsp; </td>
<td><dl><dt>Rich</dt><dd>MIXTURE_RICH</dd><dt>Increase</dt><dd>MIXTURE_INCR</dd><dt>Increase Small</dt><dd>MIXTURE_INCR_SMALL</dd><dt>Decrease</dt><dd>MIXTURE_DECR</dd><dt>Decrease Small</dt><dd>MIXTURE_DECR_SMALL</dd><dt>Lean</dt><dd>MIXTURE_LEAN</dd><dt>Best</dt><dd>MIXTURE_SET_BEST</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Mixture Adjust - Individual</td><td></td><td>
Mixture  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Rich</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Increase Small</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Decrease Small</li><li style='padding: 0 5px; font-weight: normal'>Lean</li></ul> &nbsp; </td>
<td><dl><dt>1 + Rich</dt><dd>MIXTURE1_RICH</dd><dt>1 + Increase</dt><dd>MIXTURE1_INCR</dd><dt>1 + Increase Small</dt><dd>MIXTURE1_INCR_SMALL</dd><dt>1 + Decrease</dt><dd>MIXTURE1_DECR</dd><dt>1 + Decrease Small</dt><dd>MIXTURE1_DECR_SMALL</dd><dt>1 + Lean</dt><dd>MIXTURE1_LEAN</dd><dt>2 + Rich</dt><dd>MIXTURE2_RICH</dd><dt>2 + Increase</dt><dd>MIXTURE2_INCR</dd><dt>2 + Increase Small</dt><dd>MIXTURE2_INCR_SMALL</dd><dt>2 + Decrease</dt><dd>MIXTURE2_DECR</dd><dt>2 + Decrease Small</dt><dd>MIXTURE2_DECR_SMALL</dd><dt>2 + Lean</dt><dd>MIXTURE2_LEAN</dd><dt>3 + Rich</dt><dd>MIXTURE3_RICH</dd><dt>3 + Increase</dt><dd>MIXTURE3_INCR</dd><dt>3 + Increase Small</dt><dd>MIXTURE3_INCR_SMALL</dd><dt>3 + Decrease</dt><dd>MIXTURE3_DECR</dd><dt>3 + Decrease Small</dt><dd>MIXTURE3_DECR_SMALL</dd><dt>3 + Lean</dt><dd>MIXTURE3_LEAN</dd><dt>4 + Rich</dt><dd>MIXTURE4_RICH</dd><dt>4 + Increase</dt><dd>MIXTURE4_INCR</dd><dt>4 + Increase Small</dt><dd>MIXTURE4_INCR_SMALL</dd><dt>4 + Decrease</dt><dd>MIXTURE4_DECR</dd><dt>4 + Decrease Small</dt><dd>MIXTURE4_DECR_SMALL</dd><dt>4 + Lean</dt><dd>MIXTURE4_LEAN</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Mixture Set</td><td></td><td>
Set Mixture  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dt>All</dt><dd>MIXTURE_SET</dd><dt>1</dt><dd>MIXTURE1_SET</dd><dt>2</dt><dd>MIXTURE2_SET</dd><dt>3</dt><dd>MIXTURE3_SET</dd><dt>4</dt><dd>MIXTURE4_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Primers</td><td></td><td>
Toggle Primer(s):  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; </td>
<td><dl><dt>All</dt><dd>TOGGLE_PRIMER</dd><dt>1</dt><dd>TOGGLE_PRIMER1</dd><dt>2</dt><dd>TOGGLE_PRIMER2</dd><dt>3</dt><dd>TOGGLE_PRIMER3</dd><dt>4</dt><dd>TOGGLE_PRIMER4</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Propeller Pitch Adjust</td><td></td><td>
Pitch  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Increment</li><li style='padding: 0 5px; font-weight: normal'>Increment Small</li><li style='padding: 0 5px; font-weight: normal'>Decrement</li><li style='padding: 0 5px; font-weight: normal'>Decrement Small</li><li style='padding: 0 5px; font-weight: normal'>Min (hi pitch)</li><li style='padding: 0 5px; font-weight: normal'>Max (lo pitch)</li><li style='padding: 0 5px; font-weight: normal'>Toggle Feather Switch</li></ul> &nbsp; </td>
<td><dl><dt>All + Increment</dt><dd>PROP_PITCH_INCR</dd><dt>All + Increment Small</dt><dd>PROP_PITCH_INCR_SMALL</dd><dt>All + Decrement</dt><dd>PROP_PITCH_DECR</dd><dt>All + Decrement Small</dt><dd>PROP_PITCH_DECR_SMALL</dd><dt>All + Min (hi pitch)</dt><dd>PROP_PITCH_HI</dd><dt>All + Max (lo pitch)</dt><dd>PROP_PITCH_LO</dd><dt>All + Toggle Feather Switch</dt><dd>TOGGLE_FEATHER_SWITCHES</dd><dt>1 + Increment</dt><dd>PROP_PITCH1_INCR</dd><dt>1 + Increment Small</dt><dd>PROP_PITCH1_INCR_SMALL</dd><dt>1 + Decrement</dt><dd>PROP_PITCH1_DECR</dd><dt>1 + Decrement Small</dt><dd>PROP_PITCH1_DECR_SMALL</dd><dt>1 + Min (hi pitch)</dt><dd>PROP_PITCH1_HI</dd><dt>1 + Max (lo pitch)</dt><dd>PROP_PITCH1_LO</dd><dt>1 + Toggle Feather Switch</dt><dd>TOGGLE_FEATHER_SWITCH_1</dd><dt>2 + Increment</dt><dd>PROP_PITCH2_INCR</dd><dt>2 + Increment Small</dt><dd>PROP_PITCH2_INCR_SMALL</dd><dt>2 + Decrement</dt><dd>PROP_PITCH2_DECR</dd><dt>2 + Decrement Small</dt><dd>PROP_PITCH2_DECR_SMALL</dd><dt>2 + Min (hi pitch)</dt><dd>PROP_PITCH2_HI</dd><dt>2 + Max (lo pitch)</dt><dd>PROP_PITCH2_LO</dd><dt>2 + Toggle Feather Switch</dt><dd>TOGGLE_FEATHER_SWITCH_2</dd><dt>3 + Increment</dt><dd>PROP_PITCH3_INCR</dd><dt>3 + Increment Small</dt><dd>PROP_PITCH3_INCR_SMALL</dd><dt>3 + Decrement</dt><dd>PROP_PITCH3_DECR</dd><dt>3 + Decrement Small</dt><dd>PROP_PITCH3_DECR_SMALL</dd><dt>3 + Min (hi pitch)</dt><dd>PROP_PITCH3_HI</dd><dt>3 + Max (lo pitch)</dt><dd>PROP_PITCH3_LO</dd><dt>3 + Toggle Feather Switch</dt><dd>TOGGLE_FEATHER_SWITCH_3</dd><dt>4 + Increment</dt><dd>PROP_PITCH4_INCR</dd><dt>4 + Increment Small</dt><dd>PROP_PITCH4_INCR_SMALL</dd><dt>4 + Decrement</dt><dd>PROP_PITCH4_DECR</dd><dt>4 + Decrement Small</dt><dd>PROP_PITCH4_DECR_SMALL</dd><dt>4 + Min (hi pitch)</dt><dd>PROP_PITCH4_HI</dd><dt>4 + Max (lo pitch)</dt><dd>PROP_PITCH4_LO</dd><dt>4 + Toggle Feather Switch</dt><dd>TOGGLE_FEATHER_SWITCH_4</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Propeller Pitch Set</td><td></td><td>
Set Propeller  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  Pitch to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dt>All</dt><dd>PROP_PITCH_SET</dd><dt>1</dt><dd>PROP_PITCH1_SET</dd><dt>2</dt><dd>PROP_PITCH2_SET</dd><dt>3</dt><dd>PROP_PITCH3_SET</dd><dt>4</dt><dd>PROP_PITCH4_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Starters Set</td><td></td><td>
Starter  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Set</li><li style='padding: 0 5px; font-weight: normal'>Set Held</li></ul> &nbsp;  to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;1<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  (0/1)</td>
<td><dl><dt>All + Set</dt><dd>STARTER_SET</dd><dt>1 + Set</dt><dd>STARTER1_SET</dd><dt>2 + Set</dt><dd>STARTER2_SET</dd><dt>3 + Set</dt><dd>STARTER3_SET</dd><dt>4 + Set</dt><dd>STARTER4_SET</dd><dt>All + Set Held</dt><dd>SET_STARTER_ALL_HELD</dd><dt>1 + Set Held</dt><dd>SET_STARTER1__HELD</dd><dt>2 + Set Held</dt><dd>SET_STARTER2__HELD</dd><dt>3 + Set Held</dt><dd>SET_STARTER3__HELD</dd><dt>4 + Set Held</dt><dd>SET_STARTER4__HELD</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Starters Toggle</td><td></td><td>
Toggle Starter -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li><li style='padding: 0 5px; font-weight: normal'>Master Switch</li></ul> &nbsp; </td>
<td><dl><dt>All</dt><dd>TOGGLE_ALL_STARTERS</dd><dt>1</dt><dd>TOGGLE_STARTER1</dd><dt>2</dt><dd>TOGGLE_STARTER2</dd><dt>3</dt><dd>TOGGLE_STARTER3</dd><dt>4</dt><dd>TOGGLE_STARTER4</dd><dt>Master Switch</dt><dd>TOGGLE_MASTER_STARTER_SWITCH</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Throttle Adjust - All</td><td></td><td>
All Throttles -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Full</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Increase Small</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Decrease Small</li><li style='padding: 0 5px; font-weight: normal'>Cut</li><li style='padding: 0 5px; font-weight: normal'>10%</li><li style='padding: 0 5px; font-weight: normal'>20%</li><li style='padding: 0 5px; font-weight: normal'>30%</li><li style='padding: 0 5px; font-weight: normal'>40%</li><li style='padding: 0 5px; font-weight: normal'>50%</li><li style='padding: 0 5px; font-weight: normal'>60%</li><li style='padding: 0 5px; font-weight: normal'>70%</li><li style='padding: 0 5px; font-weight: normal'>80%</li><li style='padding: 0 5px; font-weight: normal'>90%</li></ul> &nbsp; </td>
<td><dl><dt>Full</dt><dd>THROTTLE_FULL</dd><dt>Increase</dt><dd>THROTTLE_INCR</dd><dt>Increase Small</dt><dd>THROTTLE_INCR_SMALL</dd><dt>Decrease</dt><dd>THROTTLE_DECR</dd><dt>Decrease Small</dt><dd>THROTTLE_DECR_SMALL</dd><dt>Cut</dt><dd>THROTTLE_CUT</dd><dt>10%</dt><dd>THROTTLE_10</dd><dt>20%</dt><dd>THROTTLE_20</dd><dt>30%</dt><dd>THROTTLE_30</dd><dt>40%</dt><dd>THROTTLE_40</dd><dt>50%</dt><dd>THROTTLE_50</dd><dt>60%</dt><dd>THROTTLE_60</dd><dt>70%</dt><dd>THROTTLE_70</dd><dt>80%</dt><dd>THROTTLE_80</dd><dt>90%</dt><dd>THROTTLE_90</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Throttle Adjust - Individual</td><td></td><td>
Throttle  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Full</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Increase Small</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Decrease Small</li><li style='padding: 0 5px; font-weight: normal'>Cut</li></ul> &nbsp; </td>
<td><dl><dt>1 + Full</dt><dd>THROTTLE1_FULL</dd><dt>1 + Increase</dt><dd>THROTTLE1_INCR</dd><dt>1 + Increase Small</dt><dd>THROTTLE1_INCR_SMALL</dd><dt>1 + Decrease</dt><dd>THROTTLE1_DECR</dd><dt>1 + Decrease Small</dt><dd>THROTTLE1_DECR_SMALL</dd><dt>1 + Cut</dt><dd>THROTTLE1_CUT</dd><dt>2 + Full</dt><dd>THROTTLE2_FULL</dd><dt>2 + Increase</dt><dd>THROTTLE2_INCR</dd><dt>2 + Increase Small</dt><dd>THROTTLE2_INCR_SMALL</dd><dt>2 + Decrease</dt><dd>THROTTLE2_DECR</dd><dt>2 + Decrease Small</dt><dd>THROTTLE2_DECR_SMALL</dd><dt>2 + Cut</dt><dd>THROTTLE2_CUT</dd><dt>3 + Full</dt><dd>THROTTLE3_FULL</dd><dt>3 + Increase</dt><dd>THROTTLE3_INCR</dd><dt>3 + Increase Small</dt><dd>THROTTLE3_INCR_SMALL</dd><dt>3 + Decrease</dt><dd>THROTTLE3_DECR</dd><dt>3 + Decrease Small</dt><dd>THROTTLE3_DECR_SMALL</dd><dt>3 + Cut</dt><dd>THROTTLE3_CUT</dd><dt>4 + Full</dt><dd>THROTTLE4_FULL</dd><dt>4 + Increase</dt><dd>THROTTLE4_INCR</dd><dt>4 + Increase Small</dt><dd>THROTTLE4_INCR_SMALL</dd><dt>4 + Decrease</dt><dd>THROTTLE4_DECR</dd><dt>4 + Decrease Small</dt><dd>THROTTLE4_DECR_SMALL</dd><dt>4 + Cut</dt><dd>THROTTLE4_CUT</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Throttle Set</td><td></td><td>
Set Throttle  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dt>All</dt><dd>THROTTLE_SET</dd><dt>1</dt><dd>THROTTLE1_SET</dd><dt>2</dt><dd>THROTTLE2_SET</dd><dt>3</dt><dd>THROTTLE3_SET</dd><dt>4</dt><dd>THROTTLE4_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
</table>


<a id='engine-connectors'></a>

#### Connectors
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th></tr>
<tr valign='top'><td>Condition Lever Set</td><td></td><td>
Set Condition Lever  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Position</li><li style='padding: 0 5px; font-weight: normal'>Axis</li></ul> &nbsp;  in Value Range
(Position: 0 - 2, Axis: 0 - 100): <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>All + Position</dt><dd>CONDITION_LEVER_SET</dd><dt>1 + Position</dt><dd>CONDITION_LEVER_1_SET</dd><dt>2 + Position</dt><dd>CONDITION_LEVER_2_SET</dd><dt>3 + Position</dt><dd>CONDITION_LEVER_3_SET</dd><dt>4 + Position</dt><dd>CONDITION_LEVER_4_SET</dd><dt>All + Axis</dt><dd>AXIS_CONDITION_LEVER_SET</dd><dt>1 + Axis</dt><dd>AXIS_CONDITION_LEVER_1_SET</dd><dt>2 + Axis</dt><dd>AXIS_CONDITION_LEVER_2_SET</dd><dt>3 + Axis</dt><dd>AXIS_CONDITION_LEVER_3_SET</dd><dt>4 + Axis</dt><dd>AXIS_CONDITION_LEVER_4_SET</dd></dl></td>
<tr valign='top'><td>Magnetos Switch Set</td><td></td><td>
Set Magneto Switch <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; in Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;4<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;4<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>1</dt><dd>MAGNETO1_SET</dd><dt>2</dt><dd>MAGNETO2_SET</dd><dt>3</dt><dd>MAGNETO3_SET</dd><dt>4</dt><dd>MAGNETO4_SET</dd></dl></td>
<tr valign='top'><td>Mixture Set</td><td></td><td>
Set Mixture <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>All</dt><dd>MIXTURE_SET</dd><dt>1</dt><dd>MIXTURE1_SET</dd><dt>2</dt><dd>MIXTURE2_SET</dd><dt>3</dt><dd>MIXTURE3_SET</dd><dt>4</dt><dd>MIXTURE4_SET</dd></dl></td>
<tr valign='top'><td>Propeller Pitch Set</td><td></td><td>
Set Propeller <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; Pitch in
Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>All</dt><dd>PROP_PITCH_SET</dd><dt>1</dt><dd>PROP_PITCH1_SET</dd><dt>2</dt><dd>PROP_PITCH2_SET</dd><dt>3</dt><dd>PROP_PITCH3_SET</dd><dt>4</dt><dd>PROP_PITCH4_SET</dd></dl></td>
<tr valign='top'><td>Throttle Set</td><td></td><td>
Set Throttle <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>All</dt><dd>THROTTLE_SET</dd><dt>1</dt><dd>THROTTLE1_SET</dd><dt>2</dt><dd>THROTTLE2_SET</dd><dt>3</dt><dd>THROTTLE3_SET</dd><dt>4</dt><dd>THROTTLE4_SET</dd></dl></td>
</table>


<a id='engine-states'></a>

#### States
 **Base Id:** MSFSTouchPortalPlugin.Engine.State.

| Id | SimVar Name | Description | Unit | Format | DefaultValue |
| --- | --- | --- | --- | --- | --- |
| MasterIgnitionSwitch | MASTER IGNITION SWITCH | Master Ignition Switch Status | Bool |  |  |
| MixtureEngine1 | GENERAL ENG MIXTURE LEVER POSITION:1 | Mixture - Engine 1 - Percentage | percent | 0.0# |  |
| MixtureEngine2 | GENERAL ENG MIXTURE LEVER POSITION:2 | Mixture - Engine 2 - Percentage | percent | 0.0# |  |
| MixtureEngine3 | GENERAL ENG MIXTURE LEVER POSITION:3 | Mixture - Engine 3 - Percentage | percent | 0.0# |  |
| MixtureEngine4 | GENERAL ENG MIXTURE LEVER POSITION:4 | Mixture - Engine 4 - Percentage | percent | 0.0# |  |
| Propeller1FeatherSw | PROP FEATHER SWITCH:1 | Propeller - Engine 1 - Feather Switch State (bool) | Bool |  |  |
| Propeller1Feathered | PROP FEATHERED:1 | Propeller - Engine 1 - Feathered (bool) | Bool |  |  |
| PropellerEngine1 | GENERAL ENG PROPELLER LEVER POSITION:1 | Propeller - Engine 1 - Percentage | percent | 0.0# |  |
| Propeller2FeatherSw | PROP FEATHER SWITCH:2 | Propeller - Engine 2 - Feather Switch State (bool) | Bool |  |  |
| Propeller2Feathered | PROP FEATHERED:2 | Propeller - Engine 2 - Feathered (bool) | Bool |  |  |
| PropellerEngine2 | GENERAL ENG PROPELLER LEVER POSITION:2 | Propeller - Engine 2 - Percentage | percent | 0.0# |  |
| Propeller3FeatherSw | PROP FEATHER SWITCH:3 | Propeller - Engine 3 - Feather Switch State (bool) | Bool |  |  |
| Propeller3Feathered | PROP FEATHERED:3 | Propeller - Engine 3 - Feathered (bool) | Bool |  |  |
| PropellerEngine3 | GENERAL ENG PROPELLER LEVER POSITION:3 | Propeller - Engine 3 - Percentage | percent | 0.0# |  |
| Propeller4FeatherSw | PROP FEATHER SWITCH:4 | Propeller - Engine 4 - Feather Switch State (bool) | Bool |  |  |
| Propeller4Feathered | PROP FEATHERED:4 | Propeller - Engine 4 - Feathered (bool) | Bool |  |  |
| PropellerEngine4 | GENERAL ENG PROPELLER LEVER POSITION:4 | Propeller - Engine 4 - Percentage | percent | 0.0# |  |
| RPMN1Engine1 | ENG N1 RPM:1 | RPM - Engine 1 | percent | 0.0# |  |
| RPMN1Engine2 | ENG N1 RPM:2 | RPM - Engine 2 | percent | 0.0# |  |
| RPMN1Engine3 | ENG N1 RPM:3 | RPM - Engine 3 | percent | 0.0# |  |
| RPMN1Engine4 | ENG N1 RPM:4 | RPM - Engine 4 | percent | 0.0# |  |
| RPMPropeller1 | PROP RPM:1 | RPM - Propeller 1 | rpm | 0.0# |  |
| RPMPropeller2 | PROP RPM:2 | RPM - Propeller 2 | rpm | 0.0# |  |
| RPMPropeller3 | PROP RPM:3 | RPM - Propeller 3 | rpm | 0.0# |  |
| RPMPropeller4 | PROP RPM:4 | RPM - Propeller 4 | rpm | 0.0# |  |
| ThrottleEngine1 | GENERAL ENG THROTTLE LEVER POSITION:1 | Throttle - Engine 1 - Percentage | percent | 0.# |  |
| ThrottleEngine2 | GENERAL ENG THROTTLE LEVER POSITION:2 | Throttle - Engine 2 - Percentage | percent | 0.# |  |
| ThrottleEngine3 | GENERAL ENG THROTTLE LEVER POSITION:3 | Throttle - Engine 3 - Percentage | percent | 0.# |  |
| ThrottleEngine4 | GENERAL ENG THROTTLE LEVER POSITION:4 | Throttle - Engine 4 - Percentage | percent | 0.# |  |


</details>

---

### Environment
<details><summary><sub>Click to expand</sub></summary>

[Actions](#environment-actions) | [Connectors](#environment-connectors) | [States](#environment-states)

<a id='environment-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>Anti Ice System Set</td><td></td><td>
Set  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Anti Ice Switches (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Engine 1 Anti Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Engine 2 Anti Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Engine 3 Anti Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Engine 4 Anti Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Pitot Heat (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Windshield De Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>All Engines Anti Ice (0 - 16384)</li><li style='padding: 0 5px; font-weight: normal'>Engine 1 Anti Ice (0 - 16384)</li><li style='padding: 0 5px; font-weight: normal'>Engine 2 Anti Ice (0 - 16384)</li><li style='padding: 0 5px; font-weight: normal'>Engine 3 Anti Ice (0 - 16384)</li><li style='padding: 0 5px; font-weight: normal'>Engine 4 Anti Ice (0 - 16384)</li></ul> &nbsp;  to Value  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Anti Ice Switches (0/1)</dt><dd>ANTI_ICE_SET</dd><dt>Engine 1 Anti Ice (0/1)</dt><dd>ANTI_ICE_SET_ENG1</dd><dt>Engine 2 Anti Ice (0/1)</dt><dd>ANTI_ICE_SET_ENG2</dd><dt>Engine 3 Anti Ice (0/1)</dt><dd>ANTI_ICE_SET_ENG3</dd><dt>Engine 4 Anti Ice (0/1)</dt><dd>ANTI_ICE_SET_ENG4</dd><dt>Pitot Heat (0/1)</dt><dd>PITOT_HEAT_SET</dd><dt>Windshield De Ice (0/1)</dt><dd>WINDSHIELD_DEICE_SET</dd><dt>All Engines Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET</dd><dt>Engine 1 Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET_ENG1</dd><dt>Engine 2 Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET_ENG2</dd><dt>Engine 3 Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET_ENG3</dd><dt>Engine 4 Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET_ENG4</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Anti Ice System Switches</td><td>NOTE: Structural and Propeller De Ice can only be Toggled.</td><td>
 <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Anti Ice Switches</li><li style='padding: 0 5px; font-weight: normal'>Engine 1 Anti Ice</li><li style='padding: 0 5px; font-weight: normal'>Engine 2 Anti Ice</li><li style='padding: 0 5px; font-weight: normal'>Engine 3 Anti Ice</li><li style='padding: 0 5px; font-weight: normal'>Engine 4 Anti Ice</li><li style='padding: 0 5px; font-weight: normal'>Pitot Heat</li><li style='padding: 0 5px; font-weight: normal'>Structural De Ice</li><li style='padding: 0 5px; font-weight: normal'>Propeller De Ice</li><li style='padding: 0 5px; font-weight: normal'>Windshield De Ice</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>On</li><li style='padding: 0 5px; font-weight: normal'>Off</li></ul> &nbsp; </td>
<td><dl><dt>Anti Ice Switches + Toggle</dt><dd>ANTI_ICE_TOGGLE</dd><dt>Engine 1 Anti Ice + Toggle</dt><dd>ANTI_ICE_TOGGLE_ENG1</dd><dt>Engine 2 Anti Ice + Toggle</dt><dd>ANTI_ICE_TOGGLE_ENG2</dd><dt>Engine 3 Anti Ice + Toggle</dt><dd>ANTI_ICE_TOGGLE_ENG3</dd><dt>Engine 4 Anti Ice + Toggle</dt><dd>ANTI_ICE_TOGGLE_ENG4</dd><dt>Pitot Heat + Toggle</dt><dd>PITOT_HEAT_TOGGLE</dd><dt>Structural De Ice + Toggle</dt><dd>TOGGLE_STRUCTURAL_DEICE</dd><dt>Propeller De Ice + Toggle</dt><dd>TOGGLE_PROPELLER_DEICE</dd><dt>Anti Ice Switches + On</dt><dd>ANTI_ICE_ON</dd><dt>Engine 1 Anti Ice + On</dt><dd>ANTI_ICE_SET_ENG1</dd><dt>Engine 2 Anti Ice + On</dt><dd>ANTI_ICE_SET_ENG2</dd><dt>Engine 3 Anti Ice + On</dt><dd>ANTI_ICE_SET_ENG3</dd><dt>Engine 4 Anti Ice + On</dt><dd>ANTI_ICE_SET_ENG4</dd><dt>Pitot Heat + On</dt><dd>PITOT_HEAT_ON</dd><dt>Anti Ice Switches + Off</dt><dd>ANTI_ICE_OFF</dd><dt>Engine 1 Anti Ice + Off</dt><dd>ANTI_ICE_SET_ENG1</dd><dt>Engine 2 Anti Ice + Off</dt><dd>ANTI_ICE_SET_ENG2</dd><dt>Engine 3 Anti Ice + Off</dt><dd>ANTI_ICE_SET_ENG3</dd><dt>Engine 4 Anti Ice + Off</dt><dd>ANTI_ICE_SET_ENG4</dd><dt>Pitot Heat + Off</dt><dd>PITOT_HEAT_OFF</dd><dt>Windshield De Ice + Toggle</dt><dd>WINDSHIELD_DEICE_TOGGLE</dd><dt>Windshield De Ice + On</dt><dd>WINDSHIELD_DEICE_ON</dd><dt>Windshield De Ice + Off</dt><dd>WINDSHIELD_DEICE_OFF</dd></dl></td>
<td align='center'></td></tr>
</table>


<a id='environment-connectors'></a>

#### Connectors
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th></tr>
<tr valign='top'><td>Anti Ice System Set</td><td></td><td>
Set  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Anti Ice Switches (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Engine 1 Anti Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Engine 2 Anti Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Engine 3 Anti Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Engine 4 Anti Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Pitot Heat (0/1)</li><li style='padding: 0 5px; font-weight: normal'>Windshield De Ice (0/1)</li><li style='padding: 0 5px; font-weight: normal'>All Engines Anti Ice (0 - 16384)</li><li style='padding: 0 5px; font-weight: normal'>Engine 1 Anti Ice (0 - 16384)</li><li style='padding: 0 5px; font-weight: normal'>Engine 2 Anti Ice (0 - 16384)</li><li style='padding: 0 5px; font-weight: normal'>Engine 3 Anti Ice (0 - 16384)</li><li style='padding: 0 5px; font-weight: normal'>Engine 4 Anti Ice (0 - 16384)</li></ul> &nbsp; in Value
Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Anti Ice Switches (0/1)</dt><dd>ANTI_ICE_SET</dd><dt>Engine 1 Anti Ice (0/1)</dt><dd>ANTI_ICE_SET_ENG1</dd><dt>Engine 2 Anti Ice (0/1)</dt><dd>ANTI_ICE_SET_ENG2</dd><dt>Engine 3 Anti Ice (0/1)</dt><dd>ANTI_ICE_SET_ENG3</dd><dt>Engine 4 Anti Ice (0/1)</dt><dd>ANTI_ICE_SET_ENG4</dd><dt>Pitot Heat (0/1)</dt><dd>PITOT_HEAT_SET</dd><dt>Windshield De Ice (0/1)</dt><dd>WINDSHIELD_DEICE_SET</dd><dt>All Engines Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET</dd><dt>Engine 1 Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET_ENG1</dd><dt>Engine 2 Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET_ENG2</dd><dt>Engine 3 Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET_ENG3</dd><dt>Engine 4 Anti Ice (0 - 16384)</dt><dd>ANTI_ICE_GRADUAL_SET_ENG4</dd></dl></td>
</table>


<a id='environment-states'></a>

#### States
 **Base Id:** MSFSTouchPortalPlugin.Environment.State.

| Id | SimVar Name | Description | Unit | Format | DefaultValue |
| --- | --- | --- | --- | --- | --- |
| AntiIceEng1 | GENERAL ENG ANTI ICE POSITION:1 | Anti-Ice Engine 1 | Bool |  |  |
| AntiIceEng2 | GENERAL ENG ANTI ICE POSITION:2 | Anti-Ice Engine 2 | Bool |  |  |
| AntiIceEng3 | GENERAL ENG ANTI ICE POSITION:3 | Anti-Ice Engine 3 | Bool |  |  |
| AntiIceEng4 | GENERAL ENG ANTI ICE POSITION:4 | Anti-Ice Engine 4 | Bool |  |  |
| AntiIcePanelSwitch | PANEL ANTI ICE SWITCH | Panel Anti-Ice Switch | Bool |  |  |
| PitotHeat | PITOT HEAT | Pitot Heat Status | Bool |  |  |
| PitotHeatSwitch1 | PITOT HEAT SWITCH:1 | Pitot Heat Switch 1 State (0=Off; 1=On; 2=Auto) | Enum |  |  |
| PitotHeatSwitch2 | PITOT HEAT SWITCH:2 | Pitot Heat Switch 2 State (0=Off; 1=On; 2=Auto) | Enum |  |  |
| PitotHeatSwitch3 | PITOT HEAT SWITCH:3 | Pitot Heat Switch 3 State (0=Off; 1=On; 2=Auto) | Enum |  |  |
| PitotHeatSwitch4 | PITOT HEAT SWITCH:4 | Pitot Heat Switch 4 State (0=Off; 1=On; 2=Auto) | Enum |  |  |
| AntiIcePropeller1Switch | PROP DEICE SWITCH:1 | Propeller 1 Deice Switch | Bool |  |  |
| AntiIcePropeller2Switch | PROP DEICE SWITCH:2 | Propeller 2 Deice Switch | Bool |  |  |
| AntiIcePropeller3Switch | PROP DEICE SWITCH:3 | Propeller 3 Deice Switch | Bool |  |  |
| AntiIcePropeller4Switch | PROP DEICE SWITCH:4 | Propeller 4 Deice Switch | Bool |  |  |
| AntiIceStructuralSwitch | STRUCTURAL DEICE SWITCH | Structural Deice Switch | Bool |  |  |
| AntiIceWindshieldSwitch | WINDSHIELD DEICE SWITCH | Windshield Deice Switch | Bool |  |  |


</details>

---

### Flight Instruments
<details><summary><sub>Click to expand</sub></summary>

[States](#flightinstruments-states)

<a id='flightinstruments-states'></a>

#### States
 **Base Id:** MSFSTouchPortalPlugin.FlightInstruments.State.

| Id | SimVar Name | Description | Unit | Format | DefaultValue |
| --- | --- | --- | --- | --- | --- |
| AirSpeedIndicated | AIRSPEED INDICATED | Air Speed indicated (knots) | knots | 0.0# |  |
| AirSpeedMach | AIRSPEED MACH | Air Speed indicated (Mach) | mach | 0.0# |  |
| AirSpeedTrue | AIRSPEED TRUE | Air Speed true (knots) | knots | 0.0# |  |
| PlaneAltitudeAGL | PLANE ALT ABOVE GROUND | Altitude Above Ground (feet) | feet | 0.# |  |
| PlaneAltitudeIndicated | INDICATED ALTITUDE | Altitude Indicated (feet) | feet | F1 |  |
| PlaneAltitude | PLANE ALTITUDE | Altitude True (feet) | feet | 0.# |  |
| PlaneBankAngle | PLANE BANK DEGREES | Bank Angle (degrees) | degrees | F0 |  |
| FlapSpeedExceeeded | FLAP SPEED EXCEEDED | Flap Speed Exceeded Warning (0/1) | Bool |  |  |
| GroundAltitude | GROUND ALTITUDE | Ground level (feet) | feet | 0.# |  |
| GroundVelocity | GROUND VELOCITY | Ground Speed (knots) | knots | 0.0# |  |
| PlaneHeadingMagnetic | PLANE HEADING DEGREES MAGNETIC | Heading (Magnetic North) (degrees) | degrees | F0 |  |
| PlaneHeadingTrue | PLANE HEADING DEGREES TRUE | Heading (True North) (degrees) | degrees | F0 |  |
| OverspeedWarning | OVERSPEED WARNING | Overspeed Warning (0/1) | Bool |  |  |
| PlanePitchAngle | PLANE PITCH DEGREES | Pitch Angle (degrees) | degrees | F0 |  |
| StallWarning | STALL WARNING | Stall Warning (0/1) | Bool |  |  |
| VerticalSpeed | VERTICAL SPEED | Vertical Speed (f/m) | feet/minute | 0.0# |  |


</details>

---

### Flight Systems
<details><summary><sub>Click to expand</sub></summary>

[Actions](#flightsystems-actions) | [Connectors](#flightsystems-connectors) | [States](#flightsystems-states)

<a id='flightsystems-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>Aileron Trim Adjust</td><td></td><td>
Adjust Aileron Trim  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Left</li><li style='padding: 0 5px; font-weight: normal'>Right</li></ul> &nbsp; </td>
<td><dl><dt>Left</dt><dd>AILERON_TRIM_LEFT</dd><dt>Right</dt><dd>AILERON_TRIM_RIGHT</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Aileron Trim Set</td><td></td><td>
Set Aileron Trim to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-100<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;100<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> % </td>
<td><dl><dd>AILERON_TRIM_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Ailerons Adjust</td><td></td><td>
Adjust Ailerons  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Center</li><li style='padding: 0 5px; font-weight: normal'>Left</li><li style='padding: 0 5px; font-weight: normal'>Right</li></ul> &nbsp; </td>
<td><dl><dt>Center</dt><dd>CENTER_AILER_RUDDER</dd><dt>Left</dt><dd>AILERONS_LEFT</dd><dt>Right</dt><dd>AILERONS_RIGHT</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Ailerons Set</td><td> Set Ailerons</td><td>
Set Ailerons to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dd>AILERON_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Brake Axis Set</td><td></td><td>
Set Brake Axis  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Left</li><li style='padding: 0 5px; font-weight: normal'>Right</li></ul> &nbsp;  to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dt>Left</dt><dd>AXIS_LEFT_BRAKE_SET</dd><dt>Right</dt><dd>AXIS_RIGHT_BRAKE_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Brakes Activate</td><td></td><td>
Activate  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>Left</li><li style='padding: 0 5px; font-weight: normal'>Right</li></ul> &nbsp;  Brakes</td>
<td><dl><dt>All</dt><dd>BRAKES</dd><dt>Left</dt><dd>BRAKES_LEFT</dd><dt>Right</dt><dd>BRAKES_RIGHT</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Cowl Flap Levers Adjust</td><td></td><td>
Cowl Flaps Lever  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;   <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li></ul> &nbsp; </td>
<td><dl><dt>All + Increase</dt><dd>INC_COWL_FLAPS</dd><dt>All + Decrease</dt><dd>DEC_COWL_FLAPS</dd><dt>1 + Increase</dt><dd>INC_COWL_FLAPS1</dd><dt>1 + Decrease</dt><dd>DEC_COWL_FLAPS1</dd><dt>2 + Increase</dt><dd>INC_COWL_FLAPS2</dd><dt>2 + Decrease</dt><dd>DEC_COWL_FLAPS2</dd><dt>3 + Increase</dt><dd>INC_COWL_FLAPS3</dd><dt>3 + Decrease</dt><dd>DEC_COWL_FLAPS3</dd><dt>4 + Increase</dt><dd>INC_COWL_FLAPS4</dd><dt>4 + Decrease</dt><dd>DEC_COWL_FLAPS4</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Cowl Flaps Lever Set</td><td></td><td>
Set Cowl  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  Flaps Lever to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dt>1</dt><dd>COWLFLAP1_SET</dd><dt>2</dt><dd>COWLFLAP2_SET</dd><dt>3</dt><dd>COWLFLAP3_SET</dd><dt>4</dt><dd>COWLFLAP4_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Elevator Adjust</td><td></td><td>
Adjust Elevator  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Up</li><li style='padding: 0 5px; font-weight: normal'>Down</li></ul> &nbsp; </td>
<td><dl><dt>Up</dt><dd>ELEV_UP</dd><dt>Down</dt><dd>ELEV_DOWN</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Elevator Set</td><td>Set Elevator</td><td>
Set Elevator to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dd>ELEVATOR_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Elevator Trim Adjust</td><td></td><td>
Adjust Elevator Trim  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Up</li><li style='padding: 0 5px; font-weight: normal'>Down</li></ul> &nbsp; </td>
<td><dl><dt>Up</dt><dd>ELEV_TRIM_UP</dd><dt>Down</dt><dd>ELEV_TRIM_DN</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Elevator Trim Set</td><td></td><td>
Set Elevator Trim to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dd>ELEVATOR_TRIM_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Flaps Adjust</td><td></td><td>
Flaps  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Up</li><li style='padding: 0 5px; font-weight: normal'>Down</li><li style='padding: 0 5px; font-weight: normal'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; </td>
<td><dl><dt>Up</dt><dd>FLAPS_UP</dd><dt>Down</dt><dd>FLAPS_DOWN</dd><dt>Increase</dt><dd>FLAPS_INCR</dd><dt>Decrease</dt><dd>FLAPS_DECR</dd><dt>1</dt><dd>FLAPS_1</dd><dt>2</dt><dd>FLAPS_2</dd><dt>3</dt><dd>FLAPS_3</dd><dt>4</dt><dd>FLAPS_3</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Flaps Handle Set</td><td>Set Flaps Handle Position</td><td>
Set Flaps Handle to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dd>FLAPS_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Gear Manipulation</td><td></td><td>
Gear  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>Up</li><li style='padding: 0 5px; font-weight: normal'>Down</li><li style='padding: 0 5px; font-weight: normal'>Pump</li></ul> &nbsp; </td>
<td><dl><dt>Toggle</dt><dd>GEAR_TOGGLE</dd><dt>Up</dt><dd>GEAR_UP</dd><dt>Down</dt><dd>GEAR_DOWN</dd><dt>Pump</dt><dd>GEAR_PUMP</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Parking Brake Toggle</td><td></td><td>
Toggle the Parking Brake On/Off</td>
<td><dl><dd>PARKING_BRAKES</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Rudder Adjust</td><td></td><td>
Adjust Rudder  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Center</li><li style='padding: 0 5px; font-weight: normal'>Left</li><li style='padding: 0 5px; font-weight: normal'>Right</li></ul> &nbsp; </td>
<td><dl><dt>Center</dt><dd>RUDDER_CENTER</dd><dt>Left</dt><dd>RUDDER_LEFT</dd><dt>Right</dt><dd>RUDDER_RIGHT</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Rudder Set</td><td> Set Rudder</td><td>
Set Rudder to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dd>RUDDER_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Rudder Trim Adjust</td><td></td><td>
Adjust Rudder Trim  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Left</li><li style='padding: 0 5px; font-weight: normal'>Right</li></ul> &nbsp; </td>
<td><dl><dt>Left</dt><dd>RUDDER_TRIM_LEFT</dd><dt>Right</dt><dd>RUDDER_TRIM_RIGHT</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Rudder Trim Set</td><td></td><td>
Set Rudder Trim to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-100<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;100<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> % </td>
<td><dl><dd>RUDDER_TRIM_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Spoilers Action</td><td></td><td>
Spoilers  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>On</li><li style='padding: 0 5px; font-weight: normal'>Off</li></ul> &nbsp; </td>
<td><dl><dt>Toggle</dt><dd>SPOILERS_TOGGLE</dd><dt>On</dt><dd>SPOILERS_ON</dd><dt>Off</dt><dd>SPOILERS_OFF</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Spoilers Arm</td><td></td><td>
Spoilers Arm  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>On</li><li style='padding: 0 5px; font-weight: normal'>Off</li></ul> &nbsp; </td>
<td><dl><dt>Toggle</dt><dd>SPOILERS_ARM_TOGGLE</dd><dt>On</dt><dd>SPOILERS_ARM_ON</dd><dt>Off</dt><dd>SPOILERS_ARM_OFF</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Spoilers Set</td><td></td><td>
Set Spoilers handle position to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  </td>
<td><dl><dd>SPOILERS_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
</table>


<a id='flightsystems-connectors'></a>

#### Connectors
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th></tr>
<tr valign='top'><td>Aileron Trim Set</td><td></td><td>
Set Aileron Trim
in Value Range (%): <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-100<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;100<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-100<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;100<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>AILERON_TRIM_SET</dd></dl></td>
<tr valign='top'><td>Ailerons Set</td><td> Set Ailerons</td><td>
Set Ailerons
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>AILERON_SET</dd></dl></td>
<tr valign='top'><td>Brake Axis Set</td><td></td><td>
Set Brake Axis <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Left</li><li style='padding: 0 5px; font-weight: normal'>Right</li></ul> &nbsp; in Value
 Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Left</dt><dd>AXIS_LEFT_BRAKE_SET</dd><dt>Right</dt><dd>AXIS_RIGHT_BRAKE_SET</dd></dl></td>
<tr valign='top'><td>Cowl Flaps Lever Set</td><td></td><td>
Set Cowl  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  Flaps Lever
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>1</dt><dd>COWLFLAP1_SET</dd><dt>2</dt><dd>COWLFLAP2_SET</dd><dt>3</dt><dd>COWLFLAP3_SET</dd><dt>4</dt><dd>COWLFLAP4_SET</dd></dl></td>
<tr valign='top'><td>Elevator Set</td><td>Set Elevator</td><td>
Set Elevator
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>ELEVATOR_SET</dd></dl></td>
<tr valign='top'><td>Elevator Trim Set</td><td></td><td>
Set Elevator Trim
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>ELEVATOR_TRIM_SET</dd></dl></td>
<tr valign='top'><td>Flaps Handle Set</td><td>Set Flaps Handle Position</td><td>
Set Flaps Handle
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>FLAPS_SET</dd></dl></td>
<tr valign='top'><td>Rudder Set</td><td> Set Rudder</td><td>
Set Rudder
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-16384<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>RUDDER_SET</dd></dl></td>
<tr valign='top'><td>Rudder Trim Set</td><td></td><td>
Set Rudder Trim
in Value Range (%): <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-100<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;100<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>-100<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;100<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>RUDDER_TRIM_SET</dd></dl></td>
<tr valign='top'><td>Spoilers Set</td><td></td><td>
Set Spoilers Handle
Position in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;16384<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>SPOILERS_SET</dd></dl></td>
</table>


<a id='flightsystems-states'></a>

#### States
 **Base Id:** MSFSTouchPortalPlugin.FlightSystems.State.

| Id | SimVar Name | Description | Unit | Format | DefaultValue |
| --- | --- | --- | --- | --- | --- |
| AileronTrim | AILERON TRIM | Aileron Trim Angle | degrees | F2 |  |
| AileronTrimPct | AILERON TRIM PCT | Aileron Trim Percent | percent | F1 | 0 |
| CowlFlaps1Percent | RECIP ENG COWL FLAP POSITION:1 | Cowl Flaps 1 Opened Percentage | percent | F1 |  |
| CowlFlaps2Percent | RECIP ENG COWL FLAP POSITION:2 | Cowl Flaps 2 Opened Percentage | percent | F1 |  |
| CowlFlaps3Percent | RECIP ENG COWL FLAP POSITION:3 | Cowl Flaps 3 Opened Percentage | percent | F1 |  |
| CowlFlaps4Percent | RECIP ENG COWL FLAP POSITION:4 | Cowl Flaps 4 Opened Percentage | percent | F1 |  |
| ElevatorTrim | ELEVATOR TRIM POSITION | Elevator Trim Angle | degrees | F2 |  |
| ElevatorTrimPct | ELEVATOR TRIM PCT | Elevator Trim Percent | percent | F1 | 0 |
| FlapsHandlePercent | FLAPS HANDLE PERCENT | Flaps Handle Percentage | percent | F1 |  |
| ParkingBrakeIndicator | BRAKE PARKING POSITION | Parking Brake Indicator (0/1) | Bool |  |  |
| RudderTrim | RUDDER TRIM | Rudder Trim Angle | degrees | F2 |  |
| RudderTrimPct | RUDDER TRIM PCT | Rudder Trim Percent | percent | F1 | 0 |
| SpoilersArmed | SPOILERS ARMED | Spoilers Armed (0/1) | Bool |  | 0 |
| SpoilersAvailable | SPOILER AVAILABLE | Spoilers Available (0/1) | Bool |  | 0 |
| SpoilersHandlePosition | SPOILERS HANDLE POSITION | Spoilers Handle Position (0 - 16384) | position 16k |  | 0 |
| SpoilersLeftPosition | SPOILERS LEFT POSITION | Spoilers Left Position Percent | percent | F1 | 0 |
| SpoilersRightPosition | SPOILERS RIGHT POSITION | Spoilers Right Position Percent | percent | F1 | 0 |
| GearTotalExtended | GEAR TOTAL PCT EXTENDED | Total percentage of gear extended | percent | F0 |  |


</details>

---

### Fuel
<details><summary><sub>Click to expand</sub></summary>

[Actions](#fuel-actions) | [Connectors](#fuel-connectors)

<a id='fuel-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>Add Fuel</td><td>Add Fuel (1 to 65535 or zero for 25% of capacity)</td><td>
Add  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;65535<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  amount of Fuel</td>
<td><dl><dd>ADD_FUEL_QUANTITY</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Cross Feed Switch</td><td></td><td>
Cross Feed -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle</li><li style='padding: 0 5px; font-weight: normal'>Open</li><li style='padding: 0 5px; font-weight: normal'>Off</li><li style='padding: 0 5px; font-weight: normal'>Left To Right</li><li style='padding: 0 5px; font-weight: normal'>Right To Left</li></ul> &nbsp; </td>
<td><dl><dt>Toggle</dt><dd>CROSS_FEED_TOGGLE</dd><dt>Open</dt><dd>CROSS_FEED_OPEN</dd><dt>Off</dt><dd>CROSS_FEED_OFF</dd><dt>Left To Right</dt><dd>CROSS_FEED_LEFT_TO_RIGHT</dd><dt>Right To Left</dt><dd>CROSS_FEED_RIGHT_TO_LEFT</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Electric Fuel Pump Set</td><td></td><td>
Set Electric Fuel Pump  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;2<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  (0 = Off; 1 = On; 2 = Auto)</td>
<td><dl><dt>1</dt><dd>ELECT_FUEL_PUMP1_SET</dd><dt>2</dt><dd>ELECT_FUEL_PUMP2_SET</dd><dt>3</dt><dd>ELECT_FUEL_PUMP3_SET</dd><dt>4</dt><dd>ELECT_FUEL_PUMP4_SET</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Electric Fuel Pump Toggle</td><td></td><td>
Toggle Electric Fuel Pump:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; </td>
<td><dl><dt>All</dt><dd>TOGGLE_ELECT_FUEL_PUMP</dd><dt>1</dt><dd>TOGGLE_ELECT_FUEL_PUMP1</dd><dt>2</dt><dd>TOGGLE_ELECT_FUEL_PUMP2</dd><dt>3</dt><dd>TOGGLE_ELECT_FUEL_PUMP3</dd><dt>4</dt><dd>TOGGLE_ELECT_FUEL_PUMP4</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Fuel Dump / Tank Drop</td><td></td><td>
Action:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Toggle Fuel Dump</li><li style='padding: 0 5px; font-weight: normal'>Release Drop Tank 1</li><li style='padding: 0 5px; font-weight: normal'>Release Drop Tank 2</li><li style='padding: 0 5px; font-weight: normal'>Release All Drop Tanks</li></ul> &nbsp; </td>
<td><dl><dt>Toggle Fuel Dump</dt><dd>FUEL_DUMP_TOGGLE</dd><dt>Release Drop Tank 1</dt><dd>RELEASE_DROP_TANK_1</dd><dt>Release Drop Tank 2</dt><dd>RELEASE_DROP_TANK_2</dd><dt>Release All Drop Tanks</dt><dd>RELEASE_DROP_TANK_ALL</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Fuel Selectors</td><td></td><td>
Fuel Selector  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp;  -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>Off</li><li style='padding: 0 5px; font-weight: normal'>Left</li><li style='padding: 0 5px; font-weight: normal'>Right</li><li style='padding: 0 5px; font-weight: normal'>Left - Main</li><li style='padding: 0 5px; font-weight: normal'>Right - Main</li><li style='padding: 0 5px; font-weight: normal'>Left - Aux</li><li style='padding: 0 5px; font-weight: normal'>Right - Aux</li><li style='padding: 0 5px; font-weight: normal'>Center</li><li style='padding: 0 5px; font-weight: normal'>Crossfeed</li><li style='padding: 0 5px; font-weight: normal'>Isolate</li></ul> &nbsp; </td>
<td><dl><dt>1 + All</dt><dd>FUEL_SELECTOR_ALL</dd><dt>1 + Off</dt><dd>FUEL_SELECTOR_OFF</dd><dt>1 + Left</dt><dd>FUEL_SELECTOR_LEFT</dd><dt>1 + Right</dt><dd>FUEL_SELECTOR_RIGHT</dd><dt>1 + Left - Main</dt><dd>FUEL_SELECTOR_LEFT_MAIN</dd><dt>1 + Right - Main</dt><dd>FUEL_SELECTOR_RIGHT_MAIN</dd><dt>1 + Left - Aux</dt><dd>FUEL_SELECTOR_LEFT_AUX</dd><dt>1 + Right - Aux</dt><dd>FUEL_SELECTOR_RIGHT_AUX</dd><dt>1 + Center</dt><dd>FUEL_SELECTOR_CENTER</dd><dt>1 + Crossfeed</dt><dd>FUEL_SELECTOR_1_CROSSFEED</dd><dt>1 + Isolate</dt><dd>FUEL_SELECTOR_1_ISOLATE</dd><dt>2 + All</dt><dd>FUEL_SELECTOR_2_ALL</dd><dt>2 + Off</dt><dd>FUEL_SELECTOR_2_OFF</dd><dt>2 + Left</dt><dd>FUEL_SELECTOR_2_LEFT</dd><dt>2 + Right</dt><dd>FUEL_SELECTOR_2_RIGHT</dd><dt>2 + Left - Main</dt><dd>FUEL_SELECTOR_2_LEFT_MAIN</dd><dt>2 + Right - Main</dt><dd>FUEL_SELECTOR_2_RIGHT_MAIN</dd><dt>2 + Left - Aux</dt><dd>FUEL_SELECTOR_2_LEFT_AUX</dd><dt>2 + Right - Aux</dt><dd>FUEL_SELECTOR_2_RIGHT_AUX</dd><dt>2 + Center</dt><dd>FUEL_SELECTOR_2_CENTER</dd><dt>2 + Crossfeed</dt><dd>FUEL_SELECTOR_2_CROSSFEED</dd><dt>2 + Isolate</dt><dd>FUEL_SELECTOR_2_ISOLATE</dd><dt>3 + All</dt><dd>FUEL_SELECTOR_3_ALL</dd><dt>3 + Off</dt><dd>FUEL_SELECTOR_3_OFF</dd><dt>3 + Left</dt><dd>FUEL_SELECTOR_3_LEFT</dd><dt>3 + Right</dt><dd>FUEL_SELECTOR_3_RIGHT</dd><dt>3 + Left - Main</dt><dd>FUEL_SELECTOR_3_LEFT_MAIN</dd><dt>3 + Right - Main</dt><dd>FUEL_SELECTOR_3_RIGHT_MAIN</dd><dt>3 + Left - Aux</dt><dd>FUEL_SELECTOR_3_LEFT_AUX</dd><dt>3 + Right - Aux</dt><dd>FUEL_SELECTOR_3_RIGHT_AUX</dd><dt>3 + Center</dt><dd>FUEL_SELECTOR_3_CENTER</dd><dt>3 + Crossfeed</dt><dd>FUEL_SELECTOR_3_CROSSFEED</dd><dt>3 + Isolate</dt><dd>FUEL_SELECTOR_3_ISOLATE</dd><dt>4 + All</dt><dd>FUEL_SELECTOR_4_ALL</dd><dt>4 + Off</dt><dd>FUEL_SELECTOR_4_OFF</dd><dt>4 + Left</dt><dd>FUEL_SELECTOR_4_LEFT</dd><dt>4 + Right</dt><dd>FUEL_SELECTOR_4_RIGHT</dd><dt>4 + Right - Main</dt><dd>FUEL_SELECTOR_4_RIGHT_MAIN</dd><dt>4 + Left - Main</dt><dd>FUEL_SELECTOR_4_LEFT_MAIN</dd><dt>4 + Left - Aux</dt><dd>FUEL_SELECTOR_4_LEFT_AUX</dd><dt>4 + Right - Aux</dt><dd>FUEL_SELECTOR_4_RIGHT_AUX</dd><dt>4 + Center</dt><dd>FUEL_SELECTOR_4_CENTER</dd><dt>4 + Crossfeed</dt><dd>FUEL_SELECTOR_4_CROSSFEED</dd><dt>4 + Isolate</dt><dd>FUEL_SELECTOR_4_ISOLATE</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Fuel System Component</td><td></td><td>
Set  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Pump Auto</li><li style='padding: 0 5px; font-weight: normal'>Pump Off</li><li style='padding: 0 5px; font-weight: normal'>Pump On</li><li style='padding: 0 5px; font-weight: normal'>Pump Toggle</li><li style='padding: 0 5px; font-weight: normal'>Trigger Event Off</li><li style='padding: 0 5px; font-weight: normal'>Trigger Event On</li><li style='padding: 0 5px; font-weight: normal'>Trigger Event Toggle</li><li style='padding: 0 5px; font-weight: normal'>Valve Close</li><li style='padding: 0 5px; font-weight: normal'>Valve Open</li><li style='padding: 0 5px; font-weight: normal'>Valve Toggle</li></ul> &nbsp;  on Fuel System @ Index  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;99<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dt>Pump Auto</dt><dd>FUELSYSTEM_PUMP_SET</dd><dt>Pump Off</dt><dd>FUELSYSTEM_PUMP_OFF</dd><dt>Pump On</dt><dd>FUELSYSTEM_PUMP_ON</dd><dt>Pump Toggle</dt><dd>FUELSYSTEM_PUMP_TOGGLE</dd><dt>Trigger Event Off</dt><dd>FUELSYSTEM_TRIGGER_OFF</dd><dt>Trigger Event On</dt><dd>FUELSYSTEM_TRIGGER_ON</dd><dt>Trigger Event Toggle</dt><dd>FUELSYSTEM_TRIGGER_TOGGLE</dd><dt>Valve Close</dt><dd>FUELSYSTEM_VALVE_OFF</dd><dt>Valve Open</dt><dd>FUELSYSTEM_VALVE_ON</dd><dt>Valve Toggle</dt><dd>FUELSYSTEM_VALVE_TOGGLE</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Fuel Valve</td><td></td><td>
Toggle Fuel Valve:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>All</li><li style='padding: 0 5px; font-weight: normal'>1</li><li style='padding: 0 5px; font-weight: normal'>2</li><li style='padding: 0 5px; font-weight: normal'>3</li><li style='padding: 0 5px; font-weight: normal'>4</li></ul> &nbsp; </td>
<td><dl><dt>All</dt><dd>TOGGLE_FUEL_VALVE_ALL</dd><dt>1</dt><dd>TOGGLE_FUEL_VALVE_ENG1</dd><dt>2</dt><dd>TOGGLE_FUEL_VALVE_ENG2</dd><dt>3</dt><dd>TOGGLE_FUEL_VALVE_ENG3</dd><dt>4</dt><dd>TOGGLE_FUEL_VALVE_ENG4</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Refuel & Repair</td><td></td><td>
Action:  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Request Fuel (parked)</li><li style='padding: 0 5px; font-weight: normal'>Repair & Refuel (unrealistic)</li></ul> &nbsp; </td>
<td><dl><dt>Request Fuel (parked)</dt><dd>REQUEST_FUEL_KEY</dd><dt>Repair & Refuel (unrealistic)</dt><dd>REPAIR_AND_REFUEL</dd></dl></td>
<td align='center'></td></tr>
</table>


<a id='fuel-connectors'></a>

#### Connectors
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th></tr>
<tr valign='top'><td>Add Fuel</td><td>Add Fuel (1 to 65535 or zero for 25% of capacity)</td><td>
Add Fuel
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;65535<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;65535<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>ADD_FUEL_QUANTITY</dd></dl></td>
</table>


</details>

---

### Simulator System
<details><summary><sub>Click to expand</sub></summary>

[Actions](#simsystem-actions) | [Connectors](#simsystem-connectors) | [States](#simsystem-states) | [Events](#simsystem-events)

<a id='simsystem-actions'></a>

#### Actions
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th><th>On<br/>Hold</sub></div></th></tr>
<tr valign='top'><td>Adjust a Selected Value (+/-)</td><td>This action affects any value previously "selected" with some other action (such as AP settings, frequencies, etc).</td><td>
 <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li></ul> &nbsp;  Selected Value</td>
<td><dl><dt>Increase</dt><dd>PLUS</dd><dt>Decrease</dt><dd>MINUS</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Failures</td><td></td><td>
Toggle Failure -  <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Electrical</li><li style='padding: 0 5px; font-weight: normal'>Vacuum</li><li style='padding: 0 5px; font-weight: normal'>Pitot</li><li style='padding: 0 5px; font-weight: normal'>Static Port</li><li style='padding: 0 5px; font-weight: normal'>Hydraulic</li><li style='padding: 0 5px; font-weight: normal'>Total Brake</li><li style='padding: 0 5px; font-weight: normal'>Left Brake</li><li style='padding: 0 5px; font-weight: normal'>Right Brake</li><li style='padding: 0 5px; font-weight: normal'>Engine 1</li><li style='padding: 0 5px; font-weight: normal'>Engine 2</li><li style='padding: 0 5px; font-weight: normal'>Engine 3</li><li style='padding: 0 5px; font-weight: normal'>Engine 4</li></ul> &nbsp; </td>
<td><dl><dt>Electrical</dt><dd>TOGGLE_ELECTRICAL_FAILURE</dd><dt>Vacuum</dt><dd>TOGGLE_VACUUM_FAILURE</dd><dt>Pitot</dt><dd>TOGGLE_PITOT_BLOCKAGE</dd><dt>Static Port</dt><dd>TOGGLE_STATIC_PORT_BLOCKAGE</dd><dt>Hydraulic</dt><dd>TOGGLE_HYDRAULIC_FAILURE</dd><dt>Total Brake</dt><dd>TOGGLE_TOTAL_BRAKE_FAILURE</dd><dt>Left Brake</dt><dd>TOGGLE_LEFT_BRAKE_FAILURE</dd><dt>Right Brake</dt><dd>TOGGLE_RIGHT_BRAKE_FAILURE</dd><dt>Engine 1</dt><dd>TOGGLE_ENGINE1_FAILURE</dd><dt>Engine 2</dt><dd>TOGGLE_ENGINE2_FAILURE</dd><dt>Engine 3</dt><dd>TOGGLE_ENGINE3_FAILURE</dd><dt>Engine 4</dt><dd>TOGGLE_ENGINE4_FAILURE</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Pause - Full</td><td>A "full" pause stops the simulation completely, including any time passing in the simulated world. Same as "Dev Mode Pause."</td><td>
Set Full Pause to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;1.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span>  (0/1)</td>
<td><dl><dd>PAUSE_SET</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Pause - Simulator</td><td>A "simulator" pause stops some aspects of the simulation, but not time. Same as the "Menu (ESC) Pause" but w/out the actual menu.</td><td>
 <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Enable</li><li style='padding: 0 5px; font-weight: normal'>Disable</li></ul> &nbsp;  Simulator Pause</td>
<td><dl><dt>Enable</dt><dd>PAUSE_ON</dd><dt>Disable</dt><dd>PAUSE_OFF</dd></dl></td>
<td align='center'></td></tr>
<tr valign='top'><td>Simulation Rate Adjust</td><td></td><td>
 <ul type='none' style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px; display:inline-table;'><li style='padding: 0 5px; font-weight: bold'>Increase</li><li style='padding: 0 5px; font-weight: normal'>Decrease</li><li style='padding: 0 5px; font-weight: normal'>Select (for +/- adjustment)</li></ul> &nbsp;  Simulation Rate</td>
<td><dl><dt>Increase</dt><dd>SIM_RATE_INCR</dd><dt>Decrease</dt><dd>SIM_RATE_DECR</dd><dt>Select (for +/- adjustment)</dt><dd>SIM_RATE</dd></dl></td>
<td align='center'>&#9745;</td></tr>
<tr valign='top'><td>Simulation Rate Set</td><td></td><td>
Set Simulation Rate to  <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number (<ruby>0.00<rp>(</rp><rt style='font-size:75%'>min</rt><rp>)</rp> &nbsp;50000.00<rp>(</rp><rt style='font-size:75%'>max</rt><rp>)</rp></ruby>)]</span> </td>
<td><dl><dd>SIM_RATE_SET</dd></dl></td>
<td align='center'>&#9745;</td></tr>
</table>


<a id='simsystem-connectors'></a>

#### Connectors
<table>
<tr valign='bottom'><th>Name</th><th>Description</th><th>Format</th><th>Sim Event Mappings</th></tr>
<tr valign='top'><td>Simulation Rate Set</td><td></td><td>
Set Simulation Rate
in Value Range: <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> - <span style='color:SelectedItemText; background-color:SelectedItem; padding: 0 5px;'>[number]</span> </td>
<td><dl><dd>SIM_RATE_SET</dd></dl></td>
</table>


<a id='simsystem-states'></a>

#### States
 **Base Id:** MSFSTouchPortalPlugin.SimSystem.State.

| Id | SimVar Name | Description | Unit | Format | DefaultValue |
| --- | --- | --- | --- | --- | --- |
| AtcId | ATC ID | Aircraft Id used by ATC | string |  |  |
| AircraftTitle | TITLE | Aircraft Title | string |  |  |
| AtcAirline | ATC AIRLINE | Airline used by ATC | string |  |  |
| SimSystemEventData |  | Data from the most recent Simulator System Event, if any. | string |  |  |
| AtcFlightNumber | ATC FLIGHT NUMBER | Flight Number used by ATC | string |  |  |
| AtcModel | ATC MODEL | Model of aircraft used by ATC | string |  |  |
| SimSystemEvent |  | Most recent Simulator System Event name. | string |  |  |
| SimPauseState |  | Simulator Pause State Flag(s) (OFF|FULL|ACTIVE|SIM) | flags |  |  |
| SimVersion |  | Simulator Version (10/11/12) | number |  | 0 |
| SimulationRate | SIMULATION RATE | The current simulation rate | number |  |  |
| AtcType | ATC TYPE | Type of aircraft used by ATC | string |  |  |


<a id='simsystem-events'></a>

#### Events

<table>
<tr valign='bottom'><th>Name</th><th>Details</th></tr>
<tr valign='top'><td>Simulator System Event</td><td>On Simulator Event  &nbsp;<details style='display:inline;'><summary>[ select ]</summary>
<ul><li><b>Connecting</b> - Upon every connection attempt to the Simulator.</li>
<li><b>Connected</b> - Upon successful connection to the Simulator.</li>
<li><b>Disconnected</b> - Upon disconnection from the Simulator.</li>
<li><b>Connection Timed Out</b> - When a connection attempt to the Simulator times out, eg. when sim is not running.</li>
<li><b>SimConnect Error</b> - When a Simulator (SimConnect) error or warning is detected. Error details (log entry) are sent in the SimSystemEventData state value.</li>
<li><b>Plugin Error</b> - When a Plugin-specific error or warning is detected (eg. could not parse action data, load a file, etc). Error details (log entry) are sent in the SimSystemEventData state value.</li>
<li><b>Plugin Information</b> - When a notable plugin informational ("success") action is detected. Information details (log entry) are sent in the SimSystemEventData state value.</li>
<li><b>Paused</b> - When the flight is paused in any mode.</li>
<li><b>Unpaused</b> - When the flight is unpaused completely (Pause State if OFF).</li>
<li><b>Pause Toggled</b> - When any pause mode is toggled or sim is unpaused completely (i.e. the Pause State changes).</li>
<li><b>Full Pause</b> - "full" Pause (sim + traffic + etc...)</li>
<li><b>Active Pause</b> - Pause was activated using the "Active Pause" Button.</li>
<li><b>Simulator Pause</b> - Pause the player sim but traffic, multi, etc... will still run.</li>
<li><b>Full Pause (FSX Legacy)</b> - FSX Legacy Pause (not used in FS2020)</li>
<li><b>Flight Started</b> - The simulator is running. Typically the user is actively controlling the aircraft on the ground or in the air. However, in some cases additional pairs of SimStart/SimStop events are sent. For example, when a flight is reset the events that are sent are SimStop, SimStart, SimStop, SimStart.</li>
<li><b>Flight Stopped</b> - The simulator is not running. Typically the user is loading a flight, navigating the shell or in a dialog.</li>
<li><b>Flight Toggled</b> - When the flight changes between running and not.</li>
<li><b>Crashed</b> - When the user aircraft crashes.</li>
<li><b>Crash Reset</b> - When the crash cut-scene has completed.</li>
<li><b>Aircraft Loaded</b> - When the aircraft flight dynamics file is changed. These files have a .AIR extension. The filename is sent in the SimSystemEventData state value.</li>
<li><b>Flight Loaded</b> - When a flight is loaded. Note that when a flight is ended, a default flight is typically loaded, so these events will occur when flights and missions are started and finished. The filename of the flight loaded is sent in the SimSystemEventData state value.</li>
<li><b>Flight Saved</b> - When a flight is saved correctly. The filename of the flight saved is sent in the SimSystemEventData state value.</li>
<li><b>Flight Plan Activated</b> - When a new flight plan is activated. The filename of the activated flight plan is sent in the SimSystemEventData state value.</li>
<li><b>Flight Plan Deactivated</b> - When the active flight plan is de-activated.</li>
<li><b>Position Changed</b> - When the user changes the position of their aircraft through a dialog or loading a flight.</li>
<li><b>Sound Toggled</b> - When the master sound switch is changed.</li>
<li><b>View 3D Cockpit</b> - When the view changes to the 3D virtual cockpit view.</li>
<li><b>View External</b> - When the view changes to an external view.</li></ul></details></td>
</tr>
<tr valign='top'><td>Simulator Pause State Change</td><td>When the simulator's Pause State changes<p> <details style='display:inline;'><summary>Local States</summary>
<table><thead><th>State ID</th><th>State Name</th></thead>
<tr><td>MSFS.SimPauseEvent.NewState</td><td>New Pause State (numeric)</td></tr>
<tr><td>MSFS.SimPauseEvent.NewStateStr</td><td>New Pause State (string)</td></tr>
<tr><td>MSFS.SimPauseEvent.PrevState</td><td>Previous Pause State (numeric)</td></tr>
<tr><td>MSFS.SimPauseEvent.PrevStateStr</td><td>Previous Pause State (string)</td></tr></table></details></p>
<hr>
<p>Describes the Pause State of the simulator.<br>
The numeric status is a 4-bit Flag (bit-field) type which may be OR'd together when multiple pause states are active (eg. 'active' and 'sim' = <tt>12</tt> (<tt>0xC</tt>), or <tt>1100</tt> in binary) .<br>
The string version contains text representations of the bit values, possibly joined with <tt>|</tt> character when there are multiple set flags (eg. <tt>ACTIVE|SIM</tt>).<br>
Possible values, numeric and text:<br>
<li><tt>0</tt> (<tt>OFF</tt>): No Pause<br></li>

<li><tt>1</tt> (<tt>FULL</tt>): Full Pause with time (sim + traffic + etc...)  (SET_PAUSE 1 / Dev -> Options -> Pause)<br></li>

<li><tt>2</tt> (<tt>FULL_WITH_SOUND</tt>): FSX Legacy Pause (not used anymore)<br></li>

<li><tt>4</tt> (<tt>ACTIVE</tt>): Pause was activated using the "Active Pause" Button (position/attitude freeze)<br></li>

<li><tt>8</tt> (<tt>SIM</tt>): Pause the player sim but traffic, multi, etc., will still run (SET_PAUSE_ON / ESC menu pause)<br></li>

</p>
</td>
</tr>
<tr valign='top'><td>Simulator System Filename Event</td><td>When the simulator sends a system event containing a file name<p> <details style='display:inline;'><summary>Local States</summary>
<table><thead><th>State ID</th><th>State Name</th></thead>
<tr><td>MSFS.SimFilenameEvent.Type</td><td>Event Type (AircraftLoaded/FlightLoaded/FlightSaved/FlightPlanActivated)</td></tr>
<tr><td>MSFS.SimFilenameEvent.Filename</td><td>File Name</td></tr></table></details></p>
<hr>
<p>This event is emitted in response to any simulator system event which has an associated file name, such as when loading aircraft, flights, or flight plans.It has two local states which describe the event and contain the file name.<br>
Using this event is an alternative to the "Simulator System Event" where the file name is delivered as a separate state value (with possible timing issues).<br>
<li><tt>Event Type</tt> - Type of simulator system event; Can be one of: <tt>AircraftLoaded</tt>, <tt>FlightLoaded</tt>, <tt>FlightSaved</tt>, or <tt>FlightPlanActivated</tt>.<br></li>

<li><tt>File Name</tt> - The name of the file being loaded/saved/activated.</li>
</p>
</td>
</tr>
</table>


</details>

---

