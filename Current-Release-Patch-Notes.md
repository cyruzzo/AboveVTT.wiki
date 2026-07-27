# Patch 1.58 (awaiting store approval)
### Bug Fixes 🛠

* Fix - issue with changing max hp in right click menu
* Fix - issue where openning the sidebar for an item that has a table in the description could cause the page to freeze
* Fix - issue where an infinite loop could occur while using the combat carousel
* Fix - issue with out of alignment warning always appearing or auto scaled scenes
* Fix - issue with event clean up for player map size check
* Fix - issue with undefined context causing error on scene load if message received during scene change
* Fix - issue with token aura flashing visible for a moment when a token is moved out of los
* Fix - issue with some damage roll buffs
* Fix - scroll being prevent when hovering some items in sidebar
* Fix - legacy badge for player sided tooltips; Beta Fix - overflowing gamelog
* Fix - issue with player side tooltips that were sent to gamelog missing sidebar, and table/roll button colors in underdark mode sheets


### Other Changes

* Add square aura and vision/light options to tokens (for those that use grid ruler and prefer the aura/vision range to match)
* Add circle AoE is square setting so aoe statblock/tooltip aoe buttons drop squares instead


# Hotfix 1.57.1

### Bug Fixes 🛠
* Fix - player sheet/view crashing when creating a custom note/name for an item

### Other Changes
* QoL - add warning and suggested fix options for player/dm maps being out of alignment
* QoL - add roll buttons to custom items sidebar

# Patch 1.57

### Bug Fixes 🛠
* Fix - add fallback for auto detecting statblock style (5.5e vs 5e)
* Fix - issue with elevation being read incorrectly near edges of polygons due to pixel blending
* Fix - error if a token message is received just before scene swap
* Fix - issue where light/vision cache was updating every time rather then only when needed
* Fix - issue where players could open stat blocks with the hotkey even when not enabled on the token
* Fix - issue where linked/return portal would be in the incorrect location on auto-scaled scenes or scenes where the scale has changed since the portal was created
* Fix - issue with example tokens displaying their parent folder names when always display names is on
* Fix - issue where secret portals were not displaying in portal config window
* Fix - issue of token being removed from combat when going through a cross scene portal
* Fix - issue with some settings like token opacity not syncing correct and/or displaying values that are not set (1 instead of actual 0)
* Fix - address some number inputs localization for languages that use `,` for decimal points
* Fix - issue with player vision range overrides displaying the wrong value
* Fix - some customized values for specific token images not displaying correctly such as vision ranges
* Fix - issue with reseting some token overrides
* Fix - issue with some statblocks not having roll buttons added to them when viewed in player extras
* Fix - issue with underdarkness no constraints tokens animating resizing every placement
* Fix - issue with location being off
* Fix - toggle snap hotkey should not be disabled when finishing a token movement if key is still held
* Fix - issue with popout gamelog not stretching to fit window
* Fix - issue with some preset scene data causing mismatched token ids causing them to be reset/undeleteable every scene load.
* Fix - issue where deseleting tokens mid rotate with hotkeys it would error and the tokens would disappear until refresh/scene load
* Fix - issue where definitely not a token/label tokens don't follow the locked mode
* Fix - issue where shared vision wasn't allowing arrow key movement of restrict access tokens
* Fix - issue with change image causing an error
* Fix - issue with specific image customization token options menu not redrawing example tokens, or displaying correct values on open
* Fix - issue with specific image x/y offset not correctly displaying in the side bar
* Fix - DDB importer back button missing, nav menu that should be hidden
* Fix - issue with some roll buffs not affecting to hit rolls correctly
* Fix - issue with multiple tracks displaying for audio tokens
* Fix - issue with tokens being selectable when not visible
* Fix - gamelog not openning in tablet/mobile view on load causing layout issues
* Fix - arrow keys being able to go through walls if on a subpixel
* Fix - issue with data images being saved to server and held in memory
* Fix - issue with token vision including highlighted portals from the portal window
* Fix - ensure statblocks are loaded before popping them out with shift+b hotkey
* Fix - some values like a single negative number not working in avtt roll settings
* Fix - flat rolls not displaying results
* Fix - tokens with vision disabled shouldn't be doing vision checks even with selected token vision is enabled, should more closely match player view when token vision is disabled
* Fix - issue with notes not being delected on players end when removed
* Fix - specific image adjustment for video
* Fix - issue with nested settings not merging correctly for customized token settings
* Fix - selected token customization not sticking on reseting individual image settings
* Fix - some images not able to force popup from send to gamelog right click menu
* Fix - map pin settings not being set
* Fix - issue with specific token images loading if the sidebar size was increased (scroll event unable to occur)

### Other Changes

* QoL - allow simple math calculations in hp inputs eg. `20-5/2`
* QoL - add export button for DM screen custom pages
* QoL - allow multi file select for scene imports from dropbox/one drive
* QoL - add animation options to preset aura/light
* QoL - dragging out specific player tokens should always use specific image set size (if set)
* QoL - drag to resize audio mixer/track library
* QoL - prevent sidebar from closing when rolling outside AVTT
* QoL - add send to gamelog buttons to imported DDB sources
* QoL - add roll buttons to imported DDB sources
* QoL - swap imported source tooltips to avtt tooltips with send to gamelog/other buttons and allow it to leave source container
* QoL - add tooltips within tooltips where possible
* QoL - add options to monsters and monster folder to include avatar and/or full size images if available for DDB monsters
* QoL - apply roll buttons to more spaces in the sidebar
* Add random number affix option for tokens
* Update tooltip coloring to match tooltip colors since 2024 release
* Refactor hover tooltips/note previews to reduce code duplication
* Remove redundant backwards compatible hp/ac data from new tokens
* Performance - improve token vision while dragging, especially when holding a key such as ctrl to toggle snap to grid
* Performance - adjust token reveal/hide from line of sight to run when an animation frame is available rather then just throttled
* Performance - improve selected token vision performance for DM
* Performance - some images, like the tokens panel should have better priority loading - only loading in images in view