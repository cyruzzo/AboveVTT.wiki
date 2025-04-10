# 1.37.1 Hotfix 

This is still awaiting store approvals so is not live yet. Can be downloaded here https://github.com/cyruzzo/AboveVTT/releases/download/1.37.1/AboveVTT-1.37.1.zip for manual install.

## Bug Fixes 🛠

* Fix - issue where players fail to load in if darkness = 0, there are no walls, and a player token is not found in TOKEN_OBJECTS
* Fix - error when vision is attempted to be checked before scene map load
* Fix - issue with finding subfolders full path, fixes issues with place tokens and other place subfolder paths are used
* Fix - issue with player tokens having their name set to the folder name until next token update/refresh
* Fix - issue with scenes that have vision disabled not displaying tokens to players


# 1.37 Patch notes


## Journal/Notes 

* QoL - for inserting tables in notes use table dialog instead of grid to allow more flexibility
* QoL - detect dropbox/google drive site embeds in journal and adjust link when possible for viewing pdf or other file types
* QoL - add journal note map pins via [pin label=display text id=id]Text to display in hover[/pin], text to display can be replaced with a note link to display an existing note
* QoL - add embed flag to [note] tags eg. [note embed] [/note] to directly add note text

## AoE

* AOE origin at single selected token by @jeffsenn
* QoL - draw aoe rulers from point of origin (on side to help measure max distance placeable for square)
* QoL - add aoe buttons to spell tooltips and monster stat blocks where possible.
* QoL - add support for aoe line width
* QoL - add options to select all tokens in aoe
* QoL - adjusting aoe size will keep origin in the same place
* QoL - Add darkness aoe blocking line of sight if no truesight/devilsight
* Reduce aoe fade in/out slightly

## Tooltips

* QoL - add slight delay on tooltip hover to allow your mouse to move over them without causing the tooltip to appear
* QoL - only look for homebrew tooltip if DDB tooltip doesn't exist; Add loading icon when hovering tooltip
* Swap inititative and spelltooltips back to API data now that it's correct

## Tokens

* QoL - allow individual defaults to be set per image for tokens
* QoL - allow duplicating tokens in 'My Tokens'
* QoL - add 'Copy to My Tokens' option for open5e
* QoL - improve open5e search and limit results to 10 like DDB;
* QoL - allow sub folders in players folder
* QoL - add an option to send quick roll menu results to gamelog

## Player Sheets

* QoL - add adv/dis and super adv/dis hotkeys to most d20 rolls on character sheets, extras and monster statblocks
* Add synaptic static to roll debuffs
* Add halfling luck to roll buffs
* QoL - add ability title roll buttons for player extras 

## Walls/Vision

* QoL - add curtains and portals as door types, right click a portal to set its teleport location
* QoL - remove some data from combat tracker messages such as alternative images to reduce message size
* Performance - improve vision performance

## Bug Fixes 🛠

* Fix - issue with copy paste tokens keybind on mac
* Fix - several issues with combat tracker not behaving as expected especially with combat groups
* Fix - adjust hover for ui buttons for touch screens so it doesn't get stuck
* Fix - rename aoe ice -> cold so that our aoe buttons pick up damage type correctly.
* Fix - issue with undefined peer token dragging causing error if stream cursor/ruler not enabled
* Fix - issue with concentration/ritual icon on spells sent to gamelog due to ddb class changes
* Fix - issue where hover text is blocking ui elements from being interacted with
* Fix - issue with sheet mobile nav being visible without sheet open
* Fix - Issue where panels aren't reinitializing after resize
* Fix - issue where ddb class changes cause the scene to be masked with the gamelog open in small windows/mobile
* Fix - another rebuild tab issue after checking item/ability info when window is small enough for mobile layout
* Fix - issue with iOS gamelog background not being visible for players
* Fix - issue where rolling initiative from the statblock previews in the sidebar would cause an error.
* Fix - some issues with custom stat block ability detection 
* Fix - adjust 2024 tooltip styling to match monster page
* Fix - ability roll buttons before recharge
* Fix - error caused by adding player tokens to a combat group with non-player tokens
* Fix - issue where extra tokens with no images would load when scroll loading in token settings
* Fix - issue where roll button wouldn't be detect if at the end of text string
* Fix - issue where rolls in journals/custom statblocks that have pasted code between roll type and mod errored on trying to read skill/save type
* Fix - custom statblock AC detection
* Fix - some more homebrew/source tooltip fixes
* Fix - source tooltip should look for next header of same type, instead of just next header
* Fix - replace aoe textures that have broken links from being taken down
* Fix - issue where At will: or Cantrips (at will): would not be detected if they were bolded/italicized
* Fix - issue where roll table row send to gamelog was removing all buttons
* Fix - abilities from monster stat blocks sent to gamelog that span across line breaks should now correctly send the full ability
* Fix - another scanning statblock for stats issue (such as AC, hp etc)
* Fix - disabling 'My Tokens' folder reorder does not redisplay the token settings buttons until search refreshes the list
* Fix - disabling token reorder not adding draggable token creation back
* Fix - issue where multiple aligners for grid wizard could appear if opening it from within the wizard already
* Fix - issue where alternative images wasnt set correctly when copying/duplicate a token
* Fix - issue where non full line breaks would cause extra roll buttons for other abilities to still roll;
* Fix - aura and light preset menus layout
* Fix - issue where hp wouldn't be detected if written after HP but Hit Points showed up elsewhere in a statblock
* Fix - issue with monsters/open5e folders being populated on redraw of token panel
* Fix - issue where null request may be sent when a token without a statblock is added to combat
* Fix - issue with doors not keeping their top/base settings when opened/adjusted via clicking/context menu
* Fix - issue with positioning of projector mode based on map offset 
* Fix - issue with peer cursor position being off center
* Fix - issue with scene duplication, pc tokens being unlinked from players and doors not retaining their light settings due to id changes
* Fix - issue with layout of message sent to gamelog from rollable table
* Fix - allow strong/em tags in send to gamelog messages
* Fix - improve detection and fix issue where ddb changed classes of sidebar
* Fix - issue with streaming cursor and dragging token without measure while dragging on leaving a clone on the map that blocks interaction
* Fix - reduce occurance of rubberbanding due to delayed sync message while dragging or right after;
* Fix - new tokens created in 'My Tokens' should not have an empty image url added automatically
* Fix - issue with edit dialong overflowing container and not scrolling
* Fix - keyboard shortcut display issue
* Fix - google chrome crashes when a variable declared with let at global context is changed after a breakpoint in the dev tools
* Fix - issue where players become undraggable once popout is openned
* Fix - issue with selected token vision on scaled scenes for DM
* Fix - issue with copying tokens with notes from one scene to another
* Fix - issue importing notes from ddb importer
* Fix - issue where monster tidbits/attributes would have the incorrect roll type (saving throws, skills etc.)
* Fix - issue with darkness aoe sizing/placement of darkness
* Fix - issue where cursor could get stuck drawing until clicking again after clicking out of context menu
* Fix - Aoe styles should always be colored regardless of size


## Scene Data

* Add lmop scene data for wave echo cave with 2024 tokens by SirWaltonOfSmeg
* Scene data - adjust how versioning works so only different data is required instead of full scene copy
* Scene data - redbrand hideout pbtso 2024 version by Grimshok; Heliana's polyhedrooze (all 3 suggested level versions) by WhoctorDo


## Other Changes

* Add wiki popout link to in app help
* Remove one drive button from UVTT files, if your on old servers you can still manually link these but they will eventually stop working
* Crebral -> Cerebral in personality trait dictionary
