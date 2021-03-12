> This is specific to the Fuses in this repository!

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


New ...

**FC_SUBMENU** (optional)
- FC_SUBMENU == nil   -> Submenu becomes "Shadertoys"
- FC_SUBMENU == ""    -> Submenu becomes "Fuses"
- FC_SUBMENU == "<TXT>" -> Submenu becomes "<TXT>"; you may want to set this e.g. to "Fuses\\Shadertoys"

