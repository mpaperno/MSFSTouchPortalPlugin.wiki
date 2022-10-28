<!-- # Using Custom States and Simulator Variables -->
<details open>
<summary>Table of Contents</summary>

<!--TOC-->
- [Background](#background)
- [State Configuration Files](#state-configuration-files)
- [Creating New States](#creating-new-states)
  - [WHEN To Create States](#when-to-create-states)
  - [WHERE To Create States](#where-to-create-states)
  - [Action Details](#action-details)
  - [Variations](#variations)
    - [Request a Variable From List](#request-a-variable-from-list)
    - [Request a Named Variable](#request-a-named-variable)
    - [Request a Calculated Value](#request-a-calculated-value)
- [Adding the State/Variable](#adding-the-statevariable)
- [Editing and Removing States](#editing-and-removing-states)
- [Saving and Loading States](#saving-and-loading-states)
  - [Save Variable Definitions To File](#save-variable-definitions-to-file)
  - [Load Variable Definitions From File](#load-variable-definitions-from-file)
- [Loading Custom Definitions at Startup](#loading-custom-definitions-at-startup)
- [Local ('L') Type Variables - Considerations](#local-l-type-variables---considerations)
- [Using Custom Definitions with TP Pages - Export / Import](#using-custom-definitions-with-tp-pages---export--import)
  - [Exporting Pages](#exporting-pages)
  - [Importing \& Using In Pages](#importing--using-in-pages)
- [Troubleshooting](#troubleshooting)
- [Editing Configuration Files Manually](#editing-configuration-files-manually)
- [Future Direction](#future-direction)
<!--/TOC-->
</details>

## Background

MSFS has thousands of points of data (variables) which can be accessed via various means. Most common are the
"<a href="https://docs.flightsimulator.com/html/Programming_Tools/SimVars/Simulation_Variables.htm" target="ref">Simulation Variables</a>" or Sim Vars, but with the
addition of WASM module integration, many other <a href="https://docs.flightsimulator.com/html/Additional_Information/Reverse_Polish_Notation.htm#Types" target="ref">variable types</a>
are available also, as well as values calculated using the simulator engine.

When we "request" a variable value from the simulator using this plugin, the resulting value is delivered to Touch Portal as a "State" which can then be
displayed somewhere or used as input to some function. If you have used TP before, you are probably familiar with States.
In Touch Portal, States can be defined statically in the entry.tp file of a plugin, and/or be created dynamically by the plugin at run time.

Certainly it is not reasonable (nor actually possible) for this plugin to include every variable "out of the box" as a State. There are almost 3000 Sim Vars
alone, never mind the others. Further, every point of data requested creates work and generates network traffic on/between all 4 "involved parties"
(the simulator, this plugin, Touch Portal, and the TP client device).

So, the point of this exercise is to customize which data points, variables/States, you may actually need, and how to go about getting them consistently with the
least amount of repetition and work.

## State Configuration Files

We'll get back to this topic in more detail, but what is important to know overall is that this plugin loads all variable requests/States from simple
plain-text configuration files (.INI format). It comes with a set of default States that were "baked into" the initial versions of the plugin, which
are themselves loaded from the _States.ini_ file found in the folder's installation directory (in _Configuration_ folder). But the user can also
create their own configuration file(s) and use them either in conjunction with the defaults or instead of them.

The point of this is that it becomes fairly easy to customize the set of available variables/states. It also makes it possible to distribute a set of States alongside a
TP Page for example, or even to have different setups per airplane or scenario.

The <a href="https://github.com/mpaperno/MSFSTouchPortalPlugin/blob/next/MSFSTouchPortalPlugin/Configuration/States.ini" target="ref">included States.ini file</a>
explains the meaning of each parameter in comments at the top. If you're familiar with some of the general concepts involved, that may be all you need to read to create your own configs.

Custom configuration files can be specified in the <a href="https://github.com/mpaperno/MSFSTouchPortalPlugin/blob/next/DOCUMENTATION.MD#plugin-settings" target="ref">plugin's Settings</a>,
where one can also provide the path to these files (default is in the current users's _AppData\Roaming\MSFSTouchPortalPlugin_ folder).

**Note** It is **not recommended** to edit the default States.ini file included with the plugin. It will work, but this file will get overwritten the next time the plugin
is updated.

## Creating New States

The plugin provides a number of Actions (in the _MSFS - Plugin_ category) for creating/editing/deleting/saving/loading custom variable requests. Now it should be said
up-front that the user interface available within Touch Portal for Actions is... let's say limited.  I've done the best I could with what is available,
but it certainly doesn't compare to what I would expect from a user-friendly editor UI. Especially since to actually activate anything you need to use the connected
device to push a button. That said, it _is_ possible to do all the editing from within TP.

### WHEN To Create States

This is a separate heading because it is important to understand.  **Once a new State is created (by requesting a new variable), it will persist
for the duration of the plugin's run time.**  That is, until the plugin exits for any reason (like a TP restart). All the actions below just need to be
activated once (per run time).  Or if you want to edit a variable/State you already requested.  Otherwise, it is _very inefficient_ to submit "new" requests
all the time (eg. as part of some other button's action), and there is no reason to do so.

### WHERE To Create States

This is a source of confusion for some. **All the actions described below should go on some temporary (or dedicated) button, or set of buttons, which are only going to be used for this
particular purpose.**  Think of it as a separate interface (and set of actions/buttons) just for setting up your variables/states.

In fact to help clear this up some more, I've created and published a special TP page template just for this purpose. It is a template, meaning you need to edit the buttons/actions
to actually get what you want.<br />
You can find it over on the [Assets page](Pages-Buttons-and-Graphics).<br />
<a href="assets/pages/MSFS_States_Editor.jpg"><img src="assets/pages/MSFS_States_Editor_320px.jpg" /></a>

### Action Details

Here is a screenshot of one of the Actions available for adding a Simulator Variable by name, and descriptions of the fields. The other similar actions
may have some differences but this covers the basics.

<a href="images/docs/action-request-simvar-name.png" target="img"><img src="images/docs/action-request-simvar-name.png" /></a>

- `Variable Name` - The most obvious field is the actual variable name. In the case of Sim Vars, it would be one of the ones listed in the MSFS
  documentation (link at top).
  Note that the Sim Var names never have underscores (`_`) even though some are shown that way in the documentation index (eg. `ADF_ACTIVE_FREQUENCY`).
- `Index` - This field is specific to Simulation Variables, some of which are accessed by an index number. In the shown example, there are two possible ADF
  active frequencies (maybe more?), and each can be accessed separately by specifying its index number (they start at `1`). Most variables do not use this field.
- `Category` - This is the plugin category into which to sort the resulting State. It's just a convenience to break up the long lists into something more manageable.
- `Units` - Expected <a href="https://docs.flightsimulator.com/html/Programming_Tools/SimVars/Simulation_Variable_Units.htm" target="ref">Simulation Variable Unit</a>
  type for this variable. Some types of variable do not require a unit type, but all Sim Vars do.
  Typically you would select the type shown in the "Units" column of the SimConnect variables reference, but in many cases you may also select a
  compatible type of unit and it will be converted automatically. For example an altitude could be displayed in feet or meters, or a frequency could
  be in MHz/KHz/Hz or one of the BCD-encoded formats.
- `Format` - The formatting you would like for this value. If you leave this blank, no formatting will be applied -- the value will be shown as-is from
  the simulator (this is good for strings, for example). For most numeric values it is usually useful to at least limit the number of decimal places
  that will be shown. The most basic formatting instruction is `Fn` where `n` is the number of decimal places to show. In the example above we have
  specified 3 decimal places. But the formatting capabilities are fairly extensive, and use the conventions described in the .NET Microsoft documentation.
  - Formatting specification references:
    - https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings
    - https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-numeric-format-strings
- `Default Value` - Default value when no data has been received from Simulator.
- `Settable` - This field is specific to Simulation Variables, some of which can be _set_ by the user as well as read. These are marked with a "check" in
  the "Settable" column of the reference documentation. Setting this to `On` simply makes the variable available in the
  _MSFS Plugin -> Set Variable Value From List_ Action.
- `Update Period` - Determines how often the Simulator value is checked/updated.
    - `SimFrame` simply means "as often as possible." This is usually around the visual frame rate of the sim, but can fluctuate quite a bit.
    - `Once` will return a value immediately but will not schedule automatic updates (there is also the _MSFS Plugin -> Update a Variable Value_ action for manual updates).
    - `Second` and `Millisecond` let you specify specific intervals at which to check. The actual timing is specified in the next field, _Update Interval_.
- `Update Interval` - The number of _Update Periods_ that should elapse between data updates. Default is 0, which means the data is transmitted every _Update Period_.
  - For `Second` or `Millisecond` _Update Period_ types, here is where you specify the actual timing (how many s/ms to wait between update checks).
  - This is also a good way to limit the number of `SimFrame` updates if you don't actually need the data at 60Hz or whatever the sim is running at
    (keep in mind all this data exchange taxes your computer and _will_ affect the resources available to the actual simulation).
- `Delta Epsilon` - Only report value change if it is greater than the value of this parameter.
  - This eliminates insignificant fluctuations in value from being reported, and in many cases prevents a lot of unnecessary data updates.
    For example something like airspeed is constantly changing in insignificant amounts (even before engines are started)...
    for example by something like +/- 0.00000034 knots. There is usually no good reason to keep sending such small changes between the sim and
    plugin and then to the TP client. This is especially useful when the values are being used in calculations or to trigger TP events, since again it can prevent
    a lot of unnecessary processing.

### Variations
#### Request a Variable From List
<a href="images/docs/action-request-simvar-known.png" target="img"><img src="images/docs/action-request-simvar-known.png" /></a>

This is basically like the above action, the difference being that the user is presented with a list of "known" variables to choose from. These are either
Simulator Variables, discussed before, or, if you're using the _WASimModule_ integration, one of the "Local" variables currently loaded in the simulator engine
(Local "L" variables are one of the other "variable types" mentioned at the beginning of this document, see that link for details).

- The available Sim Vars are loaded at plugin startup from another .INI file in the plugin's _Configuration_ folder, named _SimVariables.ini_.
- The list of Local variables is loaded dynamically via the WASM module integration whenever the current aircraft changes, or on demand via the
  _MSFS Plugin -> Connect & Update -> Update Local Var. List_ Action.

- `Category or Local Aircraft` - The categories roughly follow the ones in the MSSS Simulation Variables reference docs.<br />
  **Note** You may need to toggle the category/type selector between options in order for the listing of variables to properly update.
- `Request Variable` - This should update to show the category contents or local vars list.
    - Variables already being requested are marked with an asterisk (`*`). "Adding" them again will first remove the previous request and then add the new one.
    - Sim Vars marked with `:N` suffix require an `Index` value (though using `0` typically defaults to `1`).
- `Units` - This is the same as above, but note that the default unit for the selected variable is placed at the top of the list.
  (We cannot get it to be selected by default though :-/ )

All the rest of the fields are as described previously.

#### Request a Named Variable
<a href="images/docs/action-request-named-var.png" target="img"><img src="images/docs/action-request-named-var.png" /></a>

So this is very similar to the first action up above, but here, if you're using the WASM integration, you can request any of the "internal" variable types
(as well as Sim Vars if you prefer this interface).  I'm going to say you're pretty much on your own here as far as what to do with it... :-)  Some of these
variable types may or may not yield anything... you either already know how to get what you want, or you needs to experiment. Refer to the MSFS docs for reference.
But a few notes...

- Currently you cannot get string type results this way, only numeric values. This may change in the future. For now to get string results from other types
  besides Sim Vars one needs to use the _Calculated Value_ action (described next).
- As mentioned in the tiny white text on the action, to specify Sim Var index number, append it to the variable name after a colon (`:`).
- A list of `Token` variables can be
  <a href="https://docs.flightsimulator.com/html/Programming_Tools/WASM/Gauge_API/Token_Vars/Token_Variables.htm" target="ref">found here.</a>
  In many (most?) cases these seem to be same or similar to what you can get with Sim Vars, but there are also some differences.
  Note they are named with underscores. Experiment...

All the rest of the fields are as described previously.


#### Request a Calculated Value
<a href="images/docs/action-request-calculated-value.png" target="img"><img src="images/docs/action-request-calculated-value.png" /></a>

OK, last one. So here you really need to be familiar with the "RPN language" at least to some degree. The simplest code will retrieve a variable value,
but in most cases that can already be achieved more efficiently by other means (all the actions above). But you can really get creative here and use the
simulator engine as a powerful "calculator" to compute all sorts of outputs, including formatted strings.

- `Calculator Code` - What to execute. The calculation should return some kind of result (if you don't need a result, there's a separate Action for that).
  In this example (from HubHop), the calculation returns a Boolean true/false based on the position of the left trailing edge flaps. If you can already
  understand what that code does, congratulations! (In any case you may find the [RPN Tips](Reverse-Polish-Notation-Tips) page helpful.)
- `Result Type` - This is the result type to expect from the calculation.
    - `Double` - A "real" value type with high precision. Use for any value requiring decimal-level precision.
    - `Integer` - An integral value of up to 64 bits. Use for any value requiring integer-level precision, including Boolean and Enums.
    - `String` - A string result. Note that any numeric value can also be returned as a string (and for Touch Portal use everything is a string anyway),
      which by default is formatted by the simulator to a "reasonable" precision, whole integer for whole numbers, and two decimals in most other cases.
    - `Formatted` - This is a whole separate topic really. The result is a formatted string based on the
      <a href="https://docs.flightsimulator.com/html/ Additional_Information/Reverse_Polish_Notation.htm#strings" target="ref">RPN String Formatting</a>
      rules. If you can get your head around it, you can pretty much get any result you may need.
- `State Name` - This is the name for the corresponding Touch Portal State (which will show up in the selected _Plugin Category_). Unlike with variables,
  there's no "natural" name for the calculated value, so you may specify one here. The name should be unique at least within the Category it is in.

All the rest of the fields are as described previously.

## Adding the State/Variable

OK, now let's say you have one of the above actions set up and assigned to a button.
- You will need to push that button on the connected TP device to actually activate it.
- Once pushed, a new State should appear in the various Touch Portal State selectors, within the category you chose for the new State.
- If it does _not_ appear, see [Troubleshooting](#troubleshooting) section below.

<!-- [ TODO: insert screenshot ] -->

## Editing and Removing States

To edit an existing variable request, you have to re-submit the whole thing with whatever changes you want. If you change the variable name (or index,
for Sim Vars), then it will be considered a new request (and creates a new State). Otherwise any existing State with the same name gets replaced with the new one.

For removing an existing variable request there is a dedicated Action: _MSFS - Plugin -> Remove Simulator Variable_. This lets you select any existing
variable/State for removal.

## Saving and Loading States

There are 2 actions available for this in the _MSFS - Plugin_ category. As you may expect, they save and load variable requests/State definitions to and
from files, respectively. Their reason for existence of hopefully fairly obvious -- you can set up all your custom States the way you like it and then
easily save them all to a file... then simply load the file again whenever you want those variables/States again. _And_ you can load your custom
configurations automatically whenever the plugin starts.

### Save Variable Definitions To File
<a href="images/docs/action-save-vars.png" target="img"><img src="images/docs/action-save-vars.png" /></a>
- You can choose to save either only the custom variables you have added, or all the variables/States (including the
  ones from the default _States.ini_ configuration). You may choose the latter option if you are not going to use the default file at all, but still want to
  keep some of those definitions.
- You will need to type of paste in a file name here as well, or a full path to one. You could also use a dynamic variable value as part, or all, of the file name.
  The default file path is the "user configuration" folder, which as mentioned by default is in the current users's
  _AppData\Roaming\MSFSTouchPortalPlugin_ folder or can be changed in the plugin's Settings.

### Load Variable Definitions From File
<a href="images/docs/action-load-vars.png" target="img"><img src="images/docs/action-load-vars.png" /></a>
- You will need to type of paste in a file name here, or a full path to one. You could also use a dynamic variable value as part, or all, of the file name. The default file path is, again, the "user configuration" folder, which by default is in the current users's
  _AppData\Roaming\MSFSTouchPortalPlugin_ folder or can be changed in the plugin's Settings.
- Once this action is activated, the file will be loaded and the variables/States in it will be registered. Same as in the _Editing_ section above,
  any existing variables/States with the same name will be replaced. Note that you do _not_ need to be connected to the Simulator to load definition files.


## Loading Custom Definitions at Startup
<a href="images/docs/settings-config-files.png" target="img"><img src="images/docs/settings-config-files.png" /></a>

Once you have custom configuration file(s) saved, you can have it/them load automatically at startup of the plugin. This can be in addition to,
or instead of, the default configuration file. The default configuration is specified by the keyword `Default`.

In the screenshot above I have specified the default config file as well as a file named `CustomStates.ini` which is my default plugin settings folder.
- The ".ini" part is actually implied by default, so I don't need to specify it there (but it's OK to do so, or use any other file extension).
-  You can also enter a full path to a file here if you want to use one outside of the settings folder.
- Separate multiple entries with a comma. Any number of files can be specified.
- If any duplicates are found when loading configuration files, the last defined version will be effective. A warning will be logged if any duplicates are
  encountered (but can be ignored if the duplication is intentional).
- From the above point you can infer that the order of the files being loaded could be important. For example to have custom requests override any
  default ones for the same variable, they would have to be loaded after the defaults (as would be the case in the screenshot above).

## Local ('L') Type Variables - Considerations

The "L vars" are defined by aircraft developers, and as such are only loaded with the aircraft, or in some cases at times during
operation of the aircraft (in response to some user action or event).

The issue is that we can't really "request" (or set) these variables from the Simulator until they exist. So when you load your fancy
new custom variable request file at startup with L var requests in it, they are likely to fail because they don't exist yet in the
sim engine.

The plugin tries to mitigate this problem, somewhat, by automatically trying to re-submit any requests for L vars when either the
airplane model changes or a new flight is loaded. So if there are any requests which failed previously, they will be attempted again.

This is helpful but not perfect, because as mentioned, L vars can really be created at any time (in fact you can create your own with
the plugin's actions as well). So also another special Action is provided which will explicitly try to re-submit any failed L var requests
(it's one of the options in the _MSFS - Plugin -> Connect & Update_ Action).  You could trigger this action manually with a button or
integrate it into some logic flow.

Also keep in mind you could use the "Load Variables From File" action as part of some event logic flow to load variable requests as needed.
There is also an Action provided to clear out existing requests/states, either just your custom ones or all of them
(it is also one of the _Connect & Update_ Action options).


## Using Custom Definitions with TP Pages - Export / Import

Sometimes it is desirable to use specific variable requests for certain Touch Portal pages, for example when setting up a page (or set of pages)
for a specific aircraft or add-on.  This is especially true when wanting to share pages with other users but your page relies on custom variable
requests. Typically pages are shared by exporting them from Touch Portal (including any required assets like images or files),
and the recipient then imports the page including all attached assets.

### Exporting Pages

To make it convenient for users of your page(s), the best solution is to include a custom states configuration (.ini) file with your page export.
This file should contain _only_ the custom requests your page uses (assume users already have all the defaults that are included with the plugin).
There are a couple options on how to distribute these files:
1. Simply make the configuration file available separately and specify in the instructions that the user should place the .ini file into their
plugin configuration folder (`AppData\Roaming\MSFSTouchPortalPlugin`). To use it, they could load it at plugin startup (in plugin settings) or with an action on the imported page (more on this later).
2. Include it in the page's exported `.tpz` file. Touch Portal already has a feature to include required "text" files with exported pages, and we can
make use of that. We can even somewhat automate the loading of this file when the page is imported and used (more on this later).
    * The exported `.tpz` can include any extra files in a `/misc` subfolder (goes next to `icons` and `pages` folders). This is where we put our .ini file.
    * You could just add this folder/file manually to the `.tpz` file after export (eg. use _7-Zip_ or rename the `.tpz` to `.zip`, add the folder, then rename it back).
    * You could get TP to automatically export the file by referencing it in one of TP's "File I/O" actions which is then included on any button/event/flow
    of the page being exported. The action doesn't have to do anything useful (eg. "Get line from file to value"), it just needs to reference the states config file.
    The file itself could be in any directory, but will always be exported into the `misc` subfolder of the `.tpz` archive.

When the page is imported the file ends up in the user's TP config folder, in the `misc` subfolder (next to `icons`, `pages`, etc folders).
This location is a little awkward to access (since it depends on the current Windows user name), but the plugin adds a workaround for that.
More info on this below in the _Importing/Using Pages_ section.

BTW, it can also be helpful to edit the configuration file manually and give the states unique IDs (the first line of each request definition in the file)
and/or names to help clarify to the user where the definitions are coming from (when they're editing their own buttons or modifying yours). Keep in mind
the user may be importing other pages with their own custom requests and/or already have their own custom ones set up... plus all the defaults and it can quickly
get overwhelming.

### Importing & Using In Pages

Essentially we just need the custom states to be loaded at some point before trying to use them. The basic methods are already described above --
Either load the file(s) at plugin startup (using plugin's settings), or somehow via the provided plugin's "Load Variables From File" action.

However we could employ some tricks to help automate this for a user who just imported a new page. There are likely a number of creative ways to
accomplish this, but here is one that seems to work fairly well with minimal "code." It requires an "On Event" handler, either embedded in one of the page
buttons, or distributed alongside the page (or set of pages) as a global TP Event.

Here is a screenshot of an example event setup, with comments on each step (click to enlarge). This example is set up to handle export option #2 (above) where
the states file is exported/imported alongside the page in the TP `misc` folder.

<a href="images/docs/example-event-load-states-file.jpg" target="img"><img src="images/docs/example-event-load-states-file_640.jpg" /></a>

Here is a complete example button which uses the above event handler and shows the current status of the file (loaded/not loaded). It also loads
the file on demand when pressed.

<img src="assets/buttons/MSFS_Example_LoadCustomStatesFile.png"/><br />
Download: <a href="assets/buttons/MSFS_Example_LoadCustomStatesFile.tpb">MSFS_Example_LoadCustomStatesFile.tpb</a>


## Troubleshooting

The plugin logs errors and warnings to a plain-text file. 7 days worth of logs are kept by default (a new file is started for each day).
The log files are located within the plugin's installation folder, which is in Touch Portal's configuration directory:<br />
`C:\Users<User Name>\AppData\Roaming\TouchPortal\plugins\MSFSTouchPortalPlugin\logs` folder, where `<User Name>` is your Windows user name.

**If something isn't working as expected, check the log.**

Another way to quickly see latest log entries is by using the provided TP States and displaying them in a button area.

- _MSFS - Plugin -> Most recent plugin log messages_ (`MSFSTouchPortalPlugin.Plugin.State.LogMessages`) - Shows the last dozen logged messages. Give this
  one a good size "button" (eg. cell size 4x3 or so).
- _MSFS - System -> Data from most recent Simulator System Event_ (`MSFSTouchPortalPlugin.SimSystem.State.SimSystemEventData`) - Shows one line of text from the last
  significant "simulator event." In case an error or warning is logged, the log entry with the error should show here.

Lastly, you could also monitor the _MSFS - System -> Simulator System Event_ for the `Plugin Error` event. For example you could have a button light up red
when this event happens, so you can know to go check the log.


## Editing Configuration Files Manually

Just to come back around to this, the configuration files which hold all this data are plain text and easily editable. They consist of blocks, each defining
one variable/State. Within each "block" are parameters describing the various attributes that I've explained above. The names used for the parameters are variables,
not the label names shown in the actions above, but they all have the same meaning and expected values. Most of the parameters have reasonable default values,
so in many cases there are just a few lines of definition per variable/State.

All this to say that once you get "comfortable" with the system, it may be worth taking a look at the files and find that especially making small changes is much
easier than through the TP Actions "interface."

As mentioned, all the parameters and their possible values are documented at the top of
<a href="https://github.com/mpaperno/MSFSTouchPortalPlugin/blob/next/MSFSTouchPortalPlugin/Configuration/States.ini" target="ref">included States.ini file</a>
which of course also has a bunch of examples as well.


## Future Direction
I think the most flexible solution would be to have a separate desktop application for selecting/configuring/saving variable requests to custom state configuration
files. This application could also let you see the actual results while testing the requests, which is usually the most time consuming part anyway (and using TP as the interface
makes it take rather longer than necessary).

Let me know if something like that would be interesting, or not necessary (eg. editing files manually or using TP is good enough).

One partial solution which I can offer now, especially if you're already using my `WASimModule` for this plugin, is to head over to the
[WASimCommander](https://github.com/mpaperno/WASimCommander) project and [download](https://github.com/mpaperno/WASimCommander/releases)
the `WASimUI` desktop application. This will let you fully explore all the available variables, test requests with real-time results, and more.
You could then manually "transfer" what you found to TP States.

<br/><br/>
<p align="center"><a href="https://raw.githubusercontent.com/wiki/mpaperno/WASimCommander/images/gui/wasimui-dark-new-v1005.png" target="img"><img src="images/docs/wasimui-dark-new-v1005-60pct.png" style="width: 60%; height: 100%;" /></a></p>
