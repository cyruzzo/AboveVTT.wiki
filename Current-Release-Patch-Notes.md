# Patch 1.62 (awaiting store approvals)

### New Features 🎉

* Feat: Add Discord Webhook Integration with popup settings and per-campaign / global routing by @firelightrpg

### Bug Fixes 🛠

* Fix - issue with embedded videos/other iframes in notes
* Fix - issue with select box causing the scene to be clipped in some cases
* Fix - error on load if player map isn't set
* Fix - issue with some statblock spell trackers applying to incorrect elements/not having the correct value
* Fix - pseduo elements like hp bars and token names not being hidden when scene is hidden from players
* Fix - issue preventing import with file picker if folder or file name contained UVTT
* Fix - issue with point los light drawings not blending correctly
* Fix - issue with some tooltip links (eg. basic armor/weapons) when opening in a new page having the incorrect link
* Fix - issue with source link tooltips if they didn't include a `#` and are just full chapter links
* Fix - issue causing slow loading of manage feats
* Fix - issue when centering on a combat group would center on first non-grouped token found (often player tokens)
* Fix - issue where links inside note tooltips would open in the same tab exiting avtt
* Fix - leave file type out of rename window to prevent accidental changes
* Fix - issue with some stat block roll buttons on character sheets that used dashes instead of minus signs not creating roll buttons and roll buttons having bad contrast color with underdark mode
* Fix - issue with double rolls from touch devices
* Fix - undefined error for token input trackers

### Other Changes

* QoL - Hide boss HP meter when token is hidden by @firelightrpg
* QoL - add action title roll buttons for snippets on character sheet that roll all buttons in that snippet similar to monster statblocks
* QoL - add token name and image highlight options for custom statblocks
* QoL - when converting door types settings such as light or linked portal locations should not be removed
* QoL - adjust selected token border based on zoom rather then scene scale so it doesn't become as large but is still visible on high scale scenes
* QoL - dragging tokens, like arrow key movement, will no longer redraw the full select box to make selecting other tokens/doors/portals easier (clicking any token will bring up the select box/rotate options still and dragging aoe will still auto display it)
* QoL - add vulnerability to quick roll menu
* QoL - add ability to set images for note pins `[pin id=1 label=test img=url_here]`
* QoL - 'b' hotkey to open statblocks will also close the statblock if the same token is selected
* QoL - add object/std wall conversion option, based on object wall toggle setting
* QoL - Add option to draw lines rather then only poly for token walls (double click to finalize), allow multiple poly token wall sections
* QoL - Add action buttons to player sheet extras monster sheets
* Add elixir of boldness for artificer to roll buff/debuff list
* Add W RPG Maps uvtt creator/avtt scene image hosting to compatible tools
* To prevent issues add a message/auto disconnect with optional reconnect when two DM instances are detected as connected
* Scene Data - Add support for scene notes to DDB importable scenes
* Scene Data - and and update scene data for several pbtso scenes by jrglasgow
* Scene Data - add wel scene data by Disil
* Scene Data - crooked moon p2 scene data by WhoctorDo
* Scene Data - aud scene data by WhoctorDo
* Github action update to read pull request title from environment by @Shengcun-Scanner
* Performance - remove redundant vision check on scene load that was slightly slowing load
* Performance - improve scene load time for scenes with many tokens (mostly for DM), reduce memory spike during initial scene load

## New Contributors
* @Shengcun-Scanner made their first contribution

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