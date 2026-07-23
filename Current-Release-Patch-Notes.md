# Patch 1.57 (awaiting store approval)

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
* QoL - add dropdown to monsters and monster folder to include avatar and/or full size images if available for DDB monsters
* QoL - apply roll buttons to more spaces in the sidebar
* QoL - More roll buttons should appear in the pc sidebar
* Add random number affix option for tokens
* Update tooltip coloring to match tooltip colors since 2024 release
* Refactor hover tooltips/note previews to reduce code duplication
* Remove redundant backwards compatible hp/ac data from new tokens
* Performance - improve token vision while dragging, especially when holding a key such as ctrl to toggle snap to grid
* Performance - adjust token reveal/hide from line of sight to run when an animation frame is available rather then just throttled
* Performance - improve selected token vision performance for DM
* Performance - some images link the tokens panel should have better priority loading - only loading in images in view


# Patch 1.56 

### Bug Fixes 🛠
* Fix - issue with line aoe being on the scene preventing token selection
* Fix - some spell list fixes for when more html fomating is present
* Fix - issue with changing token light/vision settings wasn't updating line of sight correctly until token had been moved again
* Fix - issue in with deleting a token folder also deleting all folders with the same full path by name rather then id
* Fix - Grouping tokens would sync across scenes but ungrouping wouldn't. Grouping tokens no longer auto syncs between scenes with existing tokens
* Fix - scene zoom level being saved by title instead of id
* Fix - issue where focused inputs in a sub menu in token context menu wouldn't update when a flyout is opened/reopened by hovering the main context window
* Fix - another issue with spell lists detection for custom statblock with links or `[spell]` tags due to spaces not being read correctly
* Fix - issue where weather animation loop would run even if weather was disabled
* Fix - missing onedrive icon
* Fix - youtubes new iframe layout doesn't display playlists, change help menu to be external link
* Fix - issue with scroll wheel adjusting hp in combat tracker if the input isn't clicked into

### Other Changes
* Add portal config window to wall menu
* QoL - adjust wall snap distance based on zoom, set min/max snap distance
* QoL - add default image option to right click menu for tokens with multiple images
* QoL - allow cross scene portal ids to link portals on the same scene rather then position only
* QoL - allow scroll wheel to adjust hp on tokens
* QoL - loot/shop tables should have unique indentifier based on row+name instead of just name eg. two rows with "Spell Scroll" as the name with different spells a description can have different quantity
* QoL - add a source category filter to monster filters (will be slow for categories with few monsters until if/when DDB implements the filter)
* QoL - add dragonmarks to roll buffs for player feats
* QoL - improve ddb monster search speed
* Add brave shield notice if block canvas fingerprinting is enabled
* Performance - if token messages are stacked up when tabbing back in to a window in the background, reduce number of messages fully ran