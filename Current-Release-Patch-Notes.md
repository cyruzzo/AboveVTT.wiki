# Patch 1.61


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