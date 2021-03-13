> This is specific to the Fuses in this repository!

<!--
- **FC_CATEGORY** is the 'Add tools...' submenu name and must correspond to the Fuse's subdirectory (BlobShader, AbstractShader, MiscShader, ObjectShader). _Set this to the Fuses subdirectory name._
- **FC_SHORTCUT** true, if a shortcut (e.g. DTD for DancyTreeDoodle) should be used as OpIconString; if such a shortcut does not exist or the FC_SHORTCUT is set to false, the Shadertoy ID is used as OpIconString.
- **FC_DEVEVELOP** set to 'true' to display reload/edit buttons in inspector; is replaced with 'false' by the installer to hide these buttons for users.
- **FC_INFOBTN** show button to open the project page -1 on top, 0 hide, 1 on bottom
- **FC_PREFIX** set to "ST"; is replaced by 'BETA' for user downloads and by "" if it goes officially into the reactor
- **FC_SCPREFIX** prefix that is prepended to the OpIconString. _Maybe best to just set this to FC_SCPREFIX=FC_PREFIX_
- **FC_SUBMENU** main menu item for the 'Add tools..' menu; you may want to prepend e.g. "Fuses\\" to not have the Shadertoys on your 'Add tool...' toplevel menu. _Advise is to set it to "Shadertoys" for the development version._

Todo ...

local shadertoy_name      = "FunWithMetaballs"
local shadertoy_author    = "fwilliams"
local shadertoy_id        = "MlyXWV"
local shadertoy_license   = ""
local dctlfuse_name       = "FunWithMetaballs"
local dctlfuse_author     = "JiPi"
local dctlfuse_authorurl  = "https://www.youtube.com/channel/UCItO4q_3JgMVV2MFIPDGQGg"
local dctlfuse_infourl    = "https://github.com/nmbr73/Shadertoys"
local dctlfuse_versionNo   = 1
local dctlfuse_versionDate = "23 Feb 2021"
-->


Trying to reorganize the settings to have ...
- as many values as possible equipped with defaults so that a minimum of information must be given for the dev version<br />
- the variable names are more consistent

All `FC_` variables are overwritten by the installer. That means they only take effect in development mode.




### Must-Have Variables

#### shadertoy_name

Name of the shadertoy. Should be the original name if possible.

#### shadertoy_author

The shadertoy author's login name on shadretoy.com.

#### shadertoy_id

ID (end of the URL on Shadertoy.com) of the shadertoy.

#### shadertoy_license

License text according to the license information found in the shadertoy's source code. Set to "" if no such information was provided there (defaults to the shadertoy.com's default, that is CC BY-NC-SA 3.0).

#### dctlfuse_name

Advise is to set this to `shadertoy_name` if and only if the shadertoy name is suitable as a unique fuse identifier (such a fuse name may only contain alphanumeric characters and an underscore and must not start with a digit). Otherwise choose an appropriate fuse name here.

#### dctlfuse_author

Name of the developer who die the original port of this fuse.

### Unsused Variables

The following setting where previously defined, but are currently not used. They are kept in the code, if they had been set, to not lose the information, but they are ignored for the time beeing.

#### dctlfuse_shortcut

You can set the shortcut, but for the time being it is just ignored. We may consider to incorporate it in future again.

#### dctlfuse_versionDate

You can set the date, but for the time being it is just ignored. We may consider to incorporate it in future again. On the other hand, if it makes sense to mention the date, it could make more sense to just derive it from the commit log.



### Installer Variable

Advise to just don't use these variables. They are overwritten by the installer anyways.


#### FC_CATEGORY (should have)

Advise is to set this to the Fuse's subdirectory name.

This is the 'Add tools...' submenu name and should correspond to the Fuse's subdirectory (BlobShader, AbstractShader, MiscShader, ObjectShader). If not provided, the Fuse appears on the menu's top level (that is directly beneath the FC_SUBMENU menu item).



#### FC_SUBMENU (could have)

- FC_SUBMENU == nil   -> Submenu becomes "Shadertoys"
- FC_SUBMENU == ""    -> Submenu becomes "Fuses"
- FC_SUBMENU == "<TXT>" -> Submenu becomes "<TXT>"; you may want to set this e.g. to "Fuses\\Shadertoys"

So it defaults to "Shadertoys" and is set by the installer. Idea is to have all the Fuses beneath "Shadertoy/" for development (therefore the default), to have all Fuses copied by the installer beneath "Shadertoys_BETA/" and to have them finally in "Fuses/Shadertoys/" when they come with the Reactor.



#### FC_DEVELOP (could have)

Advise is to just don't set it. Default is `true`. Set to `true`or `nil` to have the fuse's 'Edit' and 'Reload' buttons shown.



#### FC_TILEPIC (don't use)

Advise is to set this to `nil` (or just don't declare it).



#### FC_SHORTCUT (ignored)

Was meant to be set to `true` to use a shortcut (e.g. DTD for DancyTreeDoodle) if exists (so `dctlfuse_shortcut` has been set); otherwise the shadertoy ID is used.



#### Example

```
-- /* FUSE_COFIG::BEGIN
local FC_CATEGORY  = "AbstractShader"
local FC_SHORTCUT  = false        -- use shortcut (e.g. DTD for DancyTreeDoodle) if exists; otherwise the shadertoy ID is used
local FC_DEVEVELOP = true         -- set to 'true' to display reload/edit buttons in inspector
local FC_INFOBTN   = -1           -- show button to open the project page -1 on top, 0 hide, 1 on bottom
local FC_PREFIX    = "ST"         -- use 'ST' in the repo; to be replaced by 'BETA' for user downlaods and by "" if it goes officially into the reactor
local FC_SCPREFIX  = FC_PREFIX    -- prefix for shortcuts
local FC_SUBMENU   = "Shadertoys" -- you may want to prepend e.g. "Fuses\\" to not have the Shadertoys on your 'Add tool...' toplevel menu
-- FUSE_COFIG::END */

local shadertoy_name      = "Fbm Warp"
local shadertoy_author    = "hanker"
local shadertoy_id        = "ttGyzG"
local shadertoy_license   = ""
local dctlfuse_name       = "FbmWarp"
local dctlfuse_author     = "JiPi"
local dctlfuse_authorurl  = "https://www.youtube.com/channel/UCItO4q_3JgMVV2MFIPDGQGg"
local dctlfuse_infourl    = "https://github.com/nmbr73/Shadertoys"
local dctlfuse_versionNo   = 1
local dctlfuse_versionDate = "07 Mrz 2021"
```
