# Patch 1.46
(awaiting store approval, can be downloaded [here](https://github.com/cyruzzo/AboveVTT/releases/tag/1.46))

Bug Fixes 🛠
* Fix - more issues with player token updates such as elevation and hidden
* Fix - issue with concentration check values
* Fix - issue where tokens set to 'tv mini hidden from players' it would still be visible if set to below darkness
* Fix - issue with devilsight/truesight not revealing the scene under darkness aoe
* Fix - issue with vision being shared with spectator when manually set to disabled
* Fix - issue where token row could fail to load
* Fix - adjust snow weather overlay so its more visible on snow covered maps (white on white), tighten fall leaves random colors so they stay more in fall color range
* Fix - one drive button should not appear in audio section
* adjust stat grab so initiative and quick rolls also grab from the right stats
* Fix - issue where player initiative would be changed/added to combat when rolling a creatures initiative from the extras pane
* Fix - issue where a token had to be moved to update it's vision after manually entering elevation
* Fix - issue with player token specific image customizations not being applied on drag out/placement
* Fix - issue with square grid picking up hex grid scaling causing sizing and measurement issues
* Fix - issue with grid wizard grid size slowly getting larger when swapping between grid types
* Fix - issue with loading some avtt file picker files in notes
* Fix - issue with change image modal if changing image of a token that's not selected while having another token selected
* Fix - UVTT scene preview should also show it isn't supported
* Fix - issue with DDB conflicting var name
* Fix - potential script injection point
* Fix - issue where side bar position icons are visible on character page
* Fix - issue with dice rolling from character sheet

Other Changes
* Adds integration to Azmoria's file hosting service for AVTT
* QoL - add button to note editor that opens avtt file picker or dropbox file picker to insert/embed files
* QoL - add a token option for blocking vision in a square/circle
* QoL - Apply statblock stats to token when using a custom statblock with a PC sheet by @jeffsenn
* QoL - allow players to move tokens if it's vision is shared with them and it is set to 'restrict player access'
* QoL - add highlight to selected image in change token modal to make it more clear the first image is set
* QoL - add loot table template that adds buttons to add items to party inventory
* Attempt at addressing dice occasionally not loading
* Scene Data - tftyp Sunless Citadel 1.1 and 1.2 by Lauriel'
* Scene Data - wel cloud fang keep by

## New Contributors
* GaryTheBusDriver made their first contribution


# Hotfix Patch 1.45.1
(awaiting store approval, if you would like it before then you can find it [here](https://github.com/cyruzzo/AboveVTT/releases/tag/1.45.1))

Bug Fixes 🛠

* Fix - missing name in token settings
* Fix - spectate combat tracker right margin
* Fix - issue where sidebar modal would close if mouse down was inside but mouse up was outside it
* Fix - issue where line of sight light wasn't getting the color selection
* Fix - issue where players can see 'dm only' containers if popping out journal notes
* Fix - issue where audio track could get stuck showing the loading spinner after starting to play
* Fix - issue where playen token settings would reset when receiving an update message  (including position, resulting in rubber banding when updating hp) 
* Fix - issue where player conditions aren't being removed from their token when removed from sheet
* Fix - issue where player initiative could be incorrect if player was sending a move or other update token message at the same time
* Fix - issue where concentration check DCs would be incorrect for some tokens

Other Changes

* Add option to blur regular and light drawings

<img src='https://github.com/user-attachments/assets/285a9ce7-fbd1-43fd-a0b3-da2fb1c82aef' width=45%>
<img src='https://github.com/user-attachments/assets/bbfcdf1f-bcd4-410a-91d6-a051dd4c6282' width=45%>


# Patch 1.45

Thanks to @andrewklingelhofer for their first contributions!

Bug Fixes 🛠

* Fix - issue with truesight/devilsight checks not going through windows
* Fix - issue with custom action damage type dropdown
* Fix - issue with dice stream where partial dice animation can get stuck on screen
* Fix - issue with dice stream button in gamelog not updating to disconnected on p2p error
* Fix - issue in notes with youtube site embed
* Fix - issue with iframe embeds in notes (including video button) 
* Fix - issue with fullscreen not being allowed in some embedded videos
* Fix - another error on scene swap that can occur when a token is selected
* Fix - issue with AVTT repeatedly being added to character builder page title
* Fix - issue with text comparison for custom stat blocks for some languages
* Fix - update note detection for wthc imported scenes
* Fix - issue with multiple versions of maps showing up in importer when not intended
* Fix - issue with player token concentration remind not being sent to gamelog
* Fix - issue with some checkboxes not working in the character settings sidebar (eg enable dice rolling)
* Fix - issue with cross scene portals if the scene scale changed after the portal was drawn (eg grid wizard was used)
* Fix - video token offset y was moving the opposite direction as images
* Fix - an issue where a scene wouldn't appear in the scene list if an image wasn't found for a player
* Fix - issue with image not loading on first toggle of move below darkness
* Fix - issue with tokens in subfolders not actually being deleted, recover tokens without folders to MyTokens; 
* Fix - issue with adv/dis on combat groups when auto grouping by statblock; Fix - more issues with deleting tokens from root folders/sub folders
* Fix - issue with image selection on drag out, not respect pc sync data and not randomizing image correctly otherwise
* Fix - issue with light ranges under 1 (eg. 0.5) not granting vision of the area
* Fix - undefined defaultValues causing init_zoom_buttons to crash by @andrewklingelhofer
* Fix - syntax error: remove double comma in quickToggleDefaults options by @andrewklingelhofer
* Fix - issue with cross scene custom statblocks if the token hasn't been added to the map
* Fix - issue with token image not updating on change for pcs if not custom image has been set
* Fix - issue with magnifying video from gamelog
* Fix - issue with popout gamelog not sending rolls with open window and right click menu not appearing
* Fix - issue with draggable windows going behind the gamelog for players
* Fix - some spell adjustments crashing player view
* Fix - issue with point los light sizing if inner light is 0 and adjust outer light blending
* Fix - issue with object walls and non-max light radius for drawn light
* Fix - more IndexedDB adjustments to allow for greater journal and token storage
* Fix - Folder saved collapsed state should correctly load
* Fix - issue where cursor gets stuck in crosshair mode if a dragging element stays on the screen
* Fix - issue with some thumbnails in the token listing (google drive)
* Fix - issue with unhide interface button
* Fix - other statblocks shouldn't get pc roll buffs if open in the same window
* Fix - issue with aoe buttons dropping aoe in the top left if used when openning a group statblocck
* Fix - loading overlay being removed too early
* Fix - issue where DM would show players on a scene even if they aren't
* Fix - issue with perfect crit failing on complex rolls
* Fix - issue with tokens not showing up in combat for players if being actively moved, especially players tokens
* Fix - another case of token images/data being changed when it shouldn't
* Fix - issue where wall>selected tool was create walls players can see through due to a null value
* Fix - issue where some intended token settings could be missing like 'move token under darkness' for aoe
* Fix - error that occurs when checking single token vision before walls are created
* Fix - issue with token light drawing through walls for player vision trail
* Fix - more issues with light bleeding through walls
* Fix - issue where explored data could be saved on the wrong scene
* Fix - issue where clearing explored vision as a player sometimes didn't succeed
* Fix - error on some dice commands
* Fix - issue where pc tokens in the combat tracker would have the wrong image on the scene on load
* Fix - issue where editing specific fields for custom actions causes a crash
* Fix - issue with light/vision not being visible after chrome update
* Fix - issue where tokens could be moved through walls if multiple tokens are selected
* Fix - issue with walls not being set before vision draw is attempted on load
* Fix - issue with vision/light not displaying if scene units per grid were set to less then 1 (0.1 miles or km for example)
* Fix - issue where light was drawn incorrect for explored vision
* Fix - issue where sometimes players loading into another scene can cause an error
* Fix - performance issue on some older scenes
* Fix - adjust scenes with auto notes so they still work with preconfig maps


Other Changes

* QoL - add custom actions save to roll result
* QoL - dice streams should no longer go outside the screen or over the gamelog, should resize based on if gamelog is open or closed
* QoL - add "TV Table Mini - Hidden for players" token style so the DM can have tokens representing minis that players can still see in the combat tracker/carousel
* QoL - reduce vision jitter at wall edges
* QoL - Flicker vision animation should apply static blur to darkvision
* QoL - add export csv button for audio library
* QoL - allow reorder of audio tracks in playlist (not token audio)
* QoL - have all selected token images change when using the change image sidebar from the token menu
* QoL - add a spectate button to the campaign page
* QoL - add option to hide spectator UI by default to quick toggle options
* QoL - allow more token appearance settings to be used by players if they have control of the token
* QoL - when fade is enabled fade removed tracks (like switching playlists)
* Performance - apply auto scaling to UVTT scenes to help reduce issue with larger files
* Performance - minor performance improvement to vision
* Performance - better initial loading
* Performance - a fix for slow loading times if vision check while moving tokens is enabled
* Scene Data - GoS Appendix A.5 and A.6 by HeroDragon33
* Scene Data - WEL Shifting Library by Disil
* Scene Data - HotB and WtHC by WhoctorDo
* Scene Data - GoS 4.1 by HeroDragon33