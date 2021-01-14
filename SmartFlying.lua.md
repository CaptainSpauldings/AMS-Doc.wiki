![SmartFlying](https://github.com/CaptainSpauldings/AMS-Doc/raw/main/Images/Formation-Flying.jpg)  
Current version 0.7

## DESCRIPTION

SmartFlying is an hack to make possible formation flying using SmartCopilot. In order for it to works, **SmartCopilot** version **3.1.4-b2** is needed, because this version has been modified for this purpose.


## USAGE

Install the script in FWL's Scripts directory and make sure to have AMS in your Modules directory.
Smartflying has been tested with version 1.3 of AMS.

SmartFlying needs a configuration file ([smartcopilot.cfg](https://raw.githubusercontent.com/CaptainSpauldings/AMS-Doc/main/Scripts/SmartFlying/smartcopilot.cfg)) that has to be installed in the aircraft's root directory.

## STRUCTURE

The entire data structure that SmartFlying uses is collected in one single Lua table that contains also all the functions.

### DATA STRUCTURE

The structure is organized following the standard guidelines for AMS scripts (see >wiki page needed<):
```lua
smartfly = {					-- **General variables**
	version,				-- current version of SmartFlying.lua
	stage,					-- current development stage
	_inited,				-- if the script, thus the data, have been initialized
	enabled,				-- is SmartCopilot enabled?
	is_master, 				-- if the user is the master (1) or the slave (2)

	CONF = {				-- **Configuration values**
		SCP_MASTER,			-- SmartCopilot dataref for 'master' (generally `scp/api/ismaster`)
	},

	dref = {				-- **Referenced Datarefs**
		master_data = {...},		-- contains all the custom dataref for the master plane
		slave_data = {...}, 		-- contains all the custom dataref for the slave plane
		user_plane = {...}, 		-- contains all the dataref for the user plane
		ai_plane_local = {...},		-- contains the datarefs for the AI plane local position [issue #4]
		ai_plane = {...}, 		-- contains all the dataref for the first AI plane
		controls = {...}, 		-- contains the multiplayer control's dataref (`sim/multiplayer/controls/...`)
		plane_data_size = {...}, 	-- contains the size of some dataref arrays
	},

	C = {					-- **Constants (Lua doesn't have constants, so this is just a convention) **
	},
}
```

### FUNCTIONS

SmartFlying defines the following functions:
  * `smartfly.init()` - to initialize all the data-structures; it's executed automatically by `smartfly.loop.idle()`.
  * `smartfly.release_all()` - to release the controlled AI-Planes once the formation flying session is terminated.
  * `smartfly.loop.idle()` - the idle loop, waiting for SmartCopilot to establish a connection.
  * `smartfly.loop.update_all()` - the active loop that syncronizes all the data, once SmartCopilot has established a valid connection.

## DATAFLOW

![SmartFlying Dataflow](https://github.com/CaptainSpauldings/AMS-Doc/raw/main/Scripts/SmartFlying/SmartFlying%20Dataflow%20-%20Ver%200.5.png)
To get a larger image, right-click and open the above image in a new tab. Alternatively download the above chart in:
* SVG format - ['SmartFlying Dataflow.svg'](https://github.com/CaptainSpauldings/AMS-Doc/raw/main/Scripts/SmartFlying/SmartFlying%20Dataflow%20-%20Ver%200.5.svg)
* PDF format - ['SmartFlying Dataflow.pdf'](https://github.com/CaptainSpauldings/AMS-Doc/raw/main/Scripts/SmartFlying/SmartFlying%20Dataflow%20-%20Ver%200.5.pdf)

## KNOWN ISSUES

* ~There is an error in the handling of the local position datarefs. An issue has been open for this [[issue #4](https://github.com/CaptainSpauldings/AMS/issues/4)]~ (fixed, currently testing).
* In X-Plane the AI controlled aircraft looks sometimes quite jerky, especially if the two plans are going fast while flying close. This is an know issue and depends on X-Planes itself. Hopefully in a near future Laminar will fix it.
* There is no datatef (known) to control the propeller of the AI aircraft, thus the remote plane will always look as it has the engine running, even if it's cold and dark.
* Some plane uses custom datarefs or standard datarefs that are not present in the AI-plane set. If both the user and the remote plane uses the same aircraft model, it can happen that some parts of the AI-plane moves according to the user plane movements. This is the case, for instance, of the ailerons of the Yak-55. Either SmartFlying nor SmartCopilot can do anything to fix this problem.

## LINKS

* [AMS Scripts Repository](https://github.com/CaptainSpauldings/AMS/tree/main/scripts)
* [SmartFlying Discussion](https://github.com/orgs/CaptainSpauldings/teams/amsdevteam/discussions/2)
* [SmartFlying Lua code](https://github.com/CaptainSpauldings/AMS/blob/main/scripts/SmartFlying.lua)
* ['smartcopilot.cfg' for SmartFlying](https://raw.githubusercontent.com/CaptainSpauldings/AMS-Doc/main/Scripts/SmartFlying/smartcopilot.cfg)
* [SmartFlying Dataflow SVG file](https://raw.githubusercontent.com/CaptainSpauldings/AMS-Doc/main/Scripts/SmartFlying/SmartFlying%20Dataflow.svg)
* [SmartFlying Dataflow PDF file](https://github.com/CaptainSpauldings/AMS-Doc/raw/main/Scripts/SmartFlying/SmartFlying%20Dataflow.pdf)
* [SmartCopilot Home Page](https://sky4crew.com/smartcopilot/) (external link)