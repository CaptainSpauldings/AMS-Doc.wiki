## DESCRIPTION

SmartFlying is an hack to make possible formation flying using SmartCopilot. In order for it to works, it's needed version **3.1.4-b1** which has been modified for this purpose.


## USAGE

Install the script in FWL's Scripts folder and make sure to have AMS in your Modules directory.
Smartflying has been tested with version 1.3 of AMS.


## HOW IT WORKS

The entire data structure that SmartFlying uses is collected in one single Lua table that contains also all the functions.

The structure is organized following standard guidelines of AMS scripts (see >wiki page needed<):
```lua
smartfly = {					-- **General variables**
	version,				-- current version of SmartFlying.lua
	stage,					-- current development stage
	_inited,				-- if the script, thus the data, have been initialized
	is_master, 				-- if the user is the master (1) or the slave (0)

	CONF = {				-- **Configuration values**
		SCP_MASTER,			-- SmartCopilot dataref for 'master' (generally `scp/api/ismaster`)
	},

	dref = {				-- **Referenced Datarefs**
		master_data = {...},		-- contains all the custom dataref for the master plane
		slave_data = {...}, 		-- contains all the custom dataref for the slave plane
		user_plane = {...}, 		-- contains all the dataref for the user plane
		ai_plane = {...}, 		-- contains all the dataref for the first AI plane
		controls = {...}, 		-- contains the multiplayer control's dataref (`sim/multiplayer/controls/...`)
		plane_data_size = {...}, 	-- contains the size of some datarefs array
	},

	C = {					-- **Constants (Lua doesn't have constants, so this is just a convention) **
	},
}
```

