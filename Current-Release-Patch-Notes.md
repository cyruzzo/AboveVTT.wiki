# Patch 1.39 
(awaiting store approval can be downloaded manually from https://github.com/cyruzzo/AboveVTT/releases/tag/1.39 if you'd like it sooner)

## New Features

* Add the ability to build encounters in app using 2014 or 2024 rules.
![Encounter-folder](https://github.com/user-attachments/assets/19880ccc-6313-44ef-a0b2-8feae19269f1)


## Bug Fixes 🛠

* Fix - attempt at fixing the bugged encounter issue
* Fix - issue with combat settings hover text going outside container
* Fix - player sided journal collapse/expand buttons being white icons on white background
* Fix - issue with ruler fadeout sometimes flashing the ruler while dragging a token
* Fix - issue where token notes setting sharing to something other than all players wasn't working as intended
* Fix - issue where token notes wouldn't appear on a token for players on first connection sync
* Fix - issue where text hidden setting isn't saved between text draws
* Fix - don't check vision of AoE tokens even with selected token vision enabled 
* Fix - issue where at edge of darkness aoe tokens may be visible from inside 
* Fix - when dragging groups with snap to grid on, always snap the same distance for each token.
* Fix - issue where sidebar and sheet snippets aren't being scanned for roll buttons
* Fix - issue with cantrips not being detected in the spellcasting template for custom statblocks
* Fix - issue with some stat blocks that have recharge buttons on abilities erroring on matching for button replacement
* Fix - copied 2014 token statblocks should correct identify stat rolls as checks instead of to hit
* Fix - character sheet infinite loop if a bad roll command was added to a note field
* Fix - issue where token deleted mid drag will be re-placed for others when stopping drag, causing errors on the end of the dragging player
* Fix - issue with using erase area on door types not retaining hidden icon or line width settings
* Fix - issue with custom stat block format preventing statblock from openning if missing a space between roll button and skill 
* Fix - issue with custom stat block highlight styling being visible outside the editor
* Fix - issue with statblock hp/ac bold failing if custom highlight was used
* Fix - issue where character builder sheet button would load into abovevtt even if entering edit mode from outside abovevtt
* Fix - always show token name on mobile
* Fix - issue with token menu dropdown menus on mobile
* Fix - issue with undefined roll bonus in quick roll menu
* Fix - quick rolls setting all damage minimum to 1 instead of just half/resisted damage and failing to apply or remove conditions when heal is selected
* Fix - issue where player changing their avatar image wasn't updating the token if no custom image is set
* Fix - issue where clicking a PC in the players folder wouldn't open their sheet
* Fix - issue with resistance button in quick roll menu popout
* Fix - issue with shared vision token default option not saving when adjusted
* Fix - issue where token vision/light wasn't being updated when adjusting the scene setting to disable token vision/light 
* Fix - issue where if the inner light radius is 0, outer light radius wouldn't function
* Fix - spelling error in token prefix options dictionary (old-fashined -> old-fashioned)
* Fix - issue where sometimes collapsed journal folders would not hide folders inside it
* Fix - issue where below darkness tokens could slowly move out of alignment after several movements
* Fix - Add missing format for one-shot wonders to allow scene importing
* Fix - Add error catch for failing to fetch items that dont exist on DDB


## Other Changes

* Adjust numkey subtract dice formula from ctrl/⌘ + # -> shift+# to stop breaking browser tab browsing
* QoL - Add shortcut to whisper dm '/dm'
* QoL - 5-10-5 ruler will display the shortest possible route length when measuring directly to a square (does not check if walls, objects, creatures block that route); Thanks to Wyrmwood for example code
* QoL - add ctrl(mod on mac)/shift hotkeys to multi select when selecting scenes/tokens to reorder
* QoL - add always show elevation button (shift+e hotkey)
* QoL - adjust journal margins slightly to make it easier to tell what is inside the folders 
* QoL - add right click option to note block send to gamelog buttons for whispering individual users
* QoL - Close DM tab if already open in the same browser when joining as DM, this is to prevent database saving issues and hopefully should reduce/prevent bugged encounters
* QoL - add delete confirmation to token notes and custom stat blocks
* Revert adjustments to calculate square grid distance as it breaks large creatures.
* Add Pass without a trace to roll buffs
* Add CR auto detect and highlight for custom stat blocks for use with the in app encounters
* Scene Data - doip gnomengarde adjustments
* Scene Data - update 3.1 and 3.3 (2024) from pbtso by Grimshok
* Scene Data - GoS 3.1 by Herodragon33
* Scene Data - OTTG Sunken Town by natemoonlife
* Scene data - several scenes from hgtmh1, dilct, uhlh, gotsf, gos, hbtd; By WhoctorDo and Herodragon33
* Performance - improve performance of upscaled/large 'no constraints' tokens
