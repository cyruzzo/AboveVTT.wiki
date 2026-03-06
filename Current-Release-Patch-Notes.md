# Patch 1.50 (awaiting store approval)

### Bug Fixes 🛠
* Fix - issue with dice results wait timer, causes issues with icon chain rolls and quick rolls in succession
* Fix - initialize dice faster for player view so they are less likely to get stuck not rolling if clicked too quickly
* Fix - gamelog mouse wheel scroll issue
* Fix - issue with single scene exports on importing rebuilding old folder structure if a scene was moved (only fixes new exports)
* Fix - error on multi-selected scene export
* Fix - reprocess log history outside avtt when gamelog openned
* Fix - occasional rotation visual jump in single token rotate by @jeffsenn
* Fix - issue with DM still loading dm map when disabled
* Fix - enable 'd' hotkey for players drawing
* Fix - flat value rolls that have added constants (eg rage roll buff)
* Fix - issue with rolling dice on the builder page
* Fix - error due to script load order
* Fix - issue with extra player data being sent causing messages to be too large
* Fix - issue with DM sending messages to chat
* Fix - issue with reading DM avatar with new page header
* Fix - apply 'send to (default)' menu fix for DMs viewing player sheets (ddb bug)
* Fix - note hover preview should always be fully on screen
* Fix - error on character sheet due when receiving messages
* Fix - scene note icon background color
* Fix - scene note height pushing send to gamelog button off screen


### Other Changes
* QoL - allow faster rolls for players since new system allows additional dice rolls while waiting for results
* QoL - allow dice rolls to be queued if sent/clicked during another roll
* QoL - add backup timer for new dice (players) to send results we already have if dice don't complete rolling in a short time
* QoL - add healer (2024) reroll 1's for healing to roll buffs/debuffs
* Remove dice stream option, will be revisited in the future after we decide what to do with DM view if we can't load new dice

---

# Hotfix Patch 1.49.1

* Fix - dice panel flashing when viewing the sheet outside avtt and rolling
* Fix - issue with dice rolling on characters not part of a campaign
* Fix - the mouse drop point for token placement by @jeffsenn in https://github.com/cyruzzo/AboveVTT/pull/3995
* Fix - issue where player view would display the DM map
* Fix - issue with aura/light sizes if 'units per square' in manual grid options is unset
* Fix - issue with wall drawing preview not matching size of walls based on zoom
* Fix - issue where streamed dice rolls are sending fulfilled messages, causing the math/other information to disappear in the log 
* Fix - roll default menu checkboxes for players 
* Fix - issue with manual dice rolls
* QoL - add roll to self back for player users after DDB removed it

# Patch 1.49


### Bug Fixes 🛠
* Fix - issue with add tokens not controlled by players being default on if undefined (combat settings data exists but setting not changed before)
* Fix - issue where notes/statblocks with images attached may not display rollable/other buttons we add
* Fix - issue with item links going to an error 500 page when using loot/shop tables
* Fix - several cases where journal should be duplicating the element and styles
* Fix - error on scene load when a negative radius was applied to point los
* Fix - issue with double scene load due to rounding error
* Fix - fallback code error on joining as player when fetching color from DDB fails
* Fix - token alignment on scale change of scenes autoscaled after already having tokens on them
* Fix - only draw to canvas when displaying wall
* Fix - double call to scenes on load
* Fix - issue with death saves right click menu
* Fix - tab title having AVTT when just viewing player sheet
* Fix - issue in firefox with tools menu length
* Fix - issue with flat value rolls not being sent to gamelog when using ddb dice
* Fix - Don't move or rotate restricted/locked tokens as part of a selection rotation (unless grouped) by @jeffsenn
* Fix - issue with dragging tokens that are grouped, and selection box for dm when grouped tokens are decluttered
* Fix - issue where scene will reload for hex maps when not needed (adjusting scene settings like grid, weather, light etc)
* Fix - issue where rotating a token and scrolling the screen would cause the 'look here' icon to be out of place and cause the rotation to not working as expected with mouse position by @jeffsenn
* Fix - issue with moving tokens between scenes with portals not having the correct settings
* Fix - issue of open5e monsters erroring on viewing statblock in side panel
* Fix - issue where fog wasn't hiding tokens for the DM when checking token vision=
* Fix - DM button not updating to current scene when leaving grid wizard 
* Fix - issue where closing the scene settings while loading grid wizard causes scene to get stuck loading
* Fix - issue with gamelog not appearing for players
* Fix - issue with dice not being visible
* Fix - dice messaging
* Fix - our dice buttons below gamelog
* Fix - dice button position
* Fix - icon rolls and crit range
* Fix - issue with rolls if 3d dice is disabled by DDB, we may be able to support this in the future but for 3d dice for now when using ddb dice 
* Fix - issue with quantity of dice still displaying after clicking a roll on our dice below chat
* Fix - context menu roll to DM for players and self for DM user

### Journal/Custom Statblocks
* QoL - add statblock header option to journal
* QoL - track tags should allow formatting inside them
* QoL - allow tooltip links (as long as display text is used) in ability tracker container/tags =
* QoL - Custom statblocks will detect and use static number initative if no modifier is detected. Auto detected after intiative mod: `+3 (13)`/`+3`  Static: `13`/`(13)`

### New token adjustment hotkeys/options
* QoL - Add Flip Option for Token Images hotkey `|` by @jeffsenn
* QoL - Implement key handler, `[` and `]`, for incrementally rotating selected token group  by @jeffsenn
* QoL - add hotkeys for move to top/bottom for tokens `/` for bottom and `'` for top
* Add missing hotkeys to keyboard shortcuts listing for arrow key movement/rotation

### Timers
* QoL - add `/timer Timer Title 5:00` and `/timer 5:00` to chat commands. Adds a timer to the top of gamelog for all players with title and mm:ss time
* QoL - add combat tracker turn timer option

### Other Changes
* Add support for DDB's new 3d dice toggle
* QoL - add button to toggle disabling player's scene view, DM's will still be able to preview the scenes by joining as player/spectator
* QoL - checking token vision for DM should show fog as opaque to better match player view
* QoL - adjust wall width more with zoom in to allow more precise placement
* QoL - scale token rotation grabbers with zoom level
* Performance - more vision adjustments for fewer draws and remove unnecessary canvas
* Performance - apply auto scaling to non-youtube video maps
* Performance - adjust truevision check for fewer image data lookups
* Performance - reduce memory usage by reusing the same offscreen canvas where possible
* Add Scene Data contributors to contributor list (ones I could find/remember)