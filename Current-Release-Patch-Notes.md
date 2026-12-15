# Hotfix 1.62.1

### Bug Fixes 🛠

* Fix - issue where some roll buttons are still triggering double rolls for touch devices
* Fix - issue with both roll context menus appearing when using touch devices and other context menu issues for touch 
* Fix - issue with browser context menu appearing on icon roll buttons
* Fix - issue with DDB scene import due to erroring on function import

# Patch 1.62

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
* Scene Data - add and update scene data for several pbtso scenes by jrglasgow
* Scene Data - add wel scene data by Disil
* Scene Data - crooked moon p2 scene data by WhoctorDo
* Scene Data - add aud scene data by WhoctorDo
* Github action update to read pull request title from environment by @Shengcun-Scanner
* Performance - remove redundant vision check on scene load that was slightly slowing load
* Performance - improve scene load time for scenes with many tokens (mostly for DM), reduce memory spike during initial scene load

## New Contributors
* @Shengcun-Scanner made their first contribution