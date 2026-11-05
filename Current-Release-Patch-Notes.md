# Patch 1.61
(awaiting store approval)

### Bug Fixes 🛠
* Fix - issue with add table row button in statblocks copied to my tokens
* Fix - Add 'aside' to whitelist elements for notes so some copy pasted containers from ddb aren't auto removed
* Fix - issue with custom statblocks erroring if the first line is just plain text due to sanitizing after paste
* Fix - issue where editing a character from in avtt then going back to he sheet failed to reload avtt
* Fix - issue with bad data in caused by sanitizing some notes
* Fix - undefined variables during load causing error on player end turn and token placement
* Fix - issue where long note titles could overflow hover continer
* Fix - issue with portals causing an error if two portals have the exact same location
* Fix - issue with door type token update in some cases
* Fix - custom tokens missing open statblock button in quick roll menu, adjust quick roll disabled hp text for players to be more visible
* Fix - issue with point line of sight light preventing using opaque black to remove light/add darkness
* Fix - issue with audio not connecting until changes are made to a video/audio setting
* Fix - sidebar opening when clicking some roll buttons we inject in character sheet
* Fix - issue with current scene export data for newly added tokens/drawings since loading
* Fix - issue where double clicking a portal could cause selected tokens to not be added after scene change
* Fix - issue where older scenes/folders, in campaigns with a large amount of scene data, would be omitted from an export if they didn't have a parentId
* Fix - error when fit to screen or other reset zoom is called before scene element is present
* Fix - issue with aura not being visible for tokens that have default auras set
* Fix - issue with additional information we add to errors missing from popup
* Fix - some statblock parsing syntax errors based on formatting
* Fix - duplicate buttons being created for straight 'd20' or other 'd' rolls without a prefix number
* Fix - aoe type not being picked up if not directly after the aoe button
* Fix - issue with token defaults not saving properly
* Fix - issue with quickly dropping and picking up tokens
* Fix - issue with pause resync not happening on refresh
* Fix - issue with arrow keys allowing movement when paused
* Fix - missing 3d6 for sneak attack in roll buffs
* Fix - issue with roll context menu closing on selecting items in popout monster statblocks

### Other Changes
* Add message explaining AVTT can't load on deactivated characters
* Adjust shift+click portals to also work for cross scene portals, if the logged in player view is on the scene and that views player token or shared vision with that user is moved with shift+click by the DM or another player it will move that players view as well
* QoL - add `add note` buttons to imported DDB chapter headers
* QoL - add `ctrl+shift+v` to paste a note from clipboard direct to map
* QoL - add drag/right click handles for tokens when zoomed out to a point where they are 5px or smaller in actual display size making them hard to click
* QoL - add option to sync scene token settings back to list item
* QoL - add DDB search to importable pages in journal
* QoL - reattach popout monsters so buttons work after refresh
* QoL - add hp/ac to door right click menu for dms
* QoL - allow double clicking note pins that have embedded notes to open the note in a full window
* QoL - add adv/dis hp roll options to token settings
* QoL - add peer to peer retry button to error message with details of potential issues
* Add Arcane Eloquence/Undertaker to roll buffs/debuffs
* Performance - adjust backing light layer to not use filter and use flat color
* Performance - address a rendering issue with some elements by isolating their redraws

# Patch 1.60

### Bug Fixes 🛠
* Fix - issue where DM joining as player isn't setting their user as that player user, this causes things like shared vision to display incorrectly
* Fix - if all creatures in a group are hidden via combat tracker setting it should hide the group as well
* Fix - other tokens vision flashing when moving a token with vision/light disabled while selected token vision is enabled
* Fix - issue with darkness aoe not blocking out normal vision when inside the circle
* Fix - issue where if the token was lined up with the tangent of the top of a darkness circle it would create incorrect areas of blocked vision
* Fix - issue with tiled aoe opacity not setting custom opacity
* Fix - issue where right click menu wouldn't pick up ability name from [roll] tag or slash commands
* Fix - issue where color pickers in settings windows were being read in an unexpected format
* Fix - issue with chat language select arrow being missing on firefox
* Fix - issue with blurred aura/light bleeding outer/inner with 0 range  color into other range
* Fix - outer aura range if inner is 0 should still start at token size edge
* Fix - issue with UVTT scene sizing when swapped to an image
* Fix - adjust some events so chrome stops warning about scroll blocking
* Fix - Add timeout for loading inventory/items/spells
* Fix - add timeout for DBB MB connection
* Adjust hidden+invisibile tokens to not be revealed by truesight, just invisible is still revealed.
* Fix - issue with text selecting when multi-selecting scenes
* Fix - issue where it was difficult to resize windows
* Fix - issue with notes/other columns not auto filling when selecting and item/spell
* Fix - issue with some homebrew tooltips that have ' in their names
* Fix - issue with scene browser not loading some books even if owned due to different subdomains in redirect chain
* Fix - layout issue with sidebar when closing/reopenning sidebar
* Fix - issue with combat tracker selected token border not staying aligned with layout shifts
* Fix - issue with hover text being clickable and toggling combat tracker settings
* Fix - issue with dead cross showing when base hp was 0 but temp was higher
* Fix - Issue with darkness line aoe when customized
* Fix - suggestions shouldn't only show legacy tagged items
* Fix - issue with observer not always being setup to adjust gamelog formulas/results
* Fix - player token name adjustments should not reset on refresh
* Fix - issue with example token sizing with some settings (hp display styles/border)
* Add fallback to make sure the DDB message broker listeners are connected

### Other Changes

* Add option to import mask to create walls
* QoL - allow grouping of rolls with { }, improve adv rolls with groups eg `/r {2d6, 2d6}kh1`
* QoL - add exploding dice option eg `/r 2d6!`
* QoL - add auto detect for groups and exploding dice formulas
* QoL - add suggestions to spell lists in the note editor
* QoL - add item suggestions for loot/shop tables, use `[random <rarity>]` eg.`[random]`, `[random legendary]`, `[random potion]`, `[random uncommon armor]` for random suggestions
* QoL - adds a button to quickly add new rows to tables in editor
* QoL - roll buffs for monster/custom statblocks
* QoL - elevation now uses filled style for preview so that it's easier to line up the edges
* QoL - dice context menu in popout should appear in popouts
* QoL - tooltip in popout windows should show in the popout window
* QoL - add lock/download/upload buttons to popout pc templates
* QoL - add total weight to equipment containers on pc templates
* QoL - add draggable resort, duplicate and delete icons to pc template sections
* QoL - allow title editting of blocks in pc template
* QoL - add hover tooltips to suggestions
* QoL - allow pc token renaming to allow shorter names to display
* QoL - add favorite option for scenes to right click menu
* QoL - adjust folder icon to show an open folder in scene/token/journal menus
* QoL - add dice buttons to gamelog popout
* Add token vision angle instead of having to use transparency masks for cone vision
* Add roof token style
