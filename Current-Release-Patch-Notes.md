# Patch 1.54 (awaiting store approval)

### Bug Fixes 🛠
* Fix - issue with right click place token for specific token images when using azmoria avtt file picker, causing the limited time link to be applied to the token
* Fix - issue where popping out a note prevents it from being reopenned in the abovevtt window
* issue on reopenning a minimized note from the sidebar not displaying correctly
* Fix - issue with arrow key movement on under darkness tokens breaking further arrow key movement attempts
* Fix - slight alignment issue for underdarkness images
* Fix - issue where an error would occur for players if their pc name was only 1 character
* Fix: replace blocking alert() with non-blocking banner/error helpers by @Jumbalicious79
* Fix - issue with some note embeds causing titlebar and other elements to not be visible
* Fix - issue where double digit trackers wouldn't be auto detected beside ability names such as `Dagger 16/Day.`
* Fix - issue of hp text input not always highlighting on click and select box overlapping health inputs
* Fix - issue with embedded youtube videos not working in notes due to a youtube change
* Fix - issue with overlapping line of sight leaving lines at los edges

### Other Changes
* Campaign Export Reminder setting and previous link Scene Recovery by @jeffsenn
* QoL - Allow users to adjust sidebar width by @Valamorde
* QoL - add custom statblock CR to listing
* QoL - Add stop and  pause / play buttons to gamelog timers
* Add warning and download export button to reset link confirmation box
* Add devilsight and truesight as seperate options so you no longer need 2 tokens if a pc has 2 types of vision
* Add door/window/portal name options
* Improved sendd to gamelog whisper menu (including Image Popup feature); Spectator whispering by @jeffsenn
* Stat block cleaner look for Send to Gamelog by @jeffsenn
* QoL - add more slash command info to chat hover


# Patch 1.53 


### Bug Fixes 🛠
* Fix - grid brush position being incorrect
* Fix - add missing break in Fog.js switch cases by @Jumbalicious79
* Fix - self-closing style tag drops mixer paused CSS rule by @Jumbalicious79
* Fix - duplicate id='addTrack' on two different buttons in audio UI by @Jumbalicious79
* Fix - firefly and rain particles missing init properties used by draw functions by @Jumbalicious79
* Fix - remove unmatched ctx.restore() in _drawLightning by @Jumbalicious79
* Fix - add missing variable declarations for 7 implicit globals in Text.js by @Jumbalicious79
* Fix - issue with captured pc rolls and forced crit
* Fix - add callback and return after image URL scene push in build_scenes by @Jumbalicious79
* Fix - add return in unreachable else branch to prevent diceRoll undefined access by @Jumbalicious79
* Fix - issue with roll buff targeting
* Fix - issue if CR highlight is invalid when adding a token to an encounter
* Fix - remove debug console.log in build_journal() by @Jumbalicious79
* Fix - add missing # to select-button selector in text controller by @Jumbalicious79
* Fix - correct AoE menu Escape key selector by @Jumbalicious79
* Fix - protect text settings JSON.parse from corrupt localStorage by @Jumbalicious79
* Fix - correct jQuery .css() getter to setter for tooltip display by @Jumbalicious79
* Fix - guard prompt() result in DM Screen Add Page by @Jumbalicious79
* Fix - correct invalid "onchange" event name to "change" in text auto-resize by @Jumbalicious79
* Fix - await DDBApi.fetchCampaignInfo on campaign page by @Jumbalicious79
* Fix - guard null match result in whisper chat command by @Jumbalicious79
* Fix - add missing optional chaining for customStat in rollInit by @Jumbalicious79
* Fix - correct name() lookup for path-based token customization IDs by @Jumbalicious79
* Fix - issue where deselecting a token with selected token vision wouldn't update properly
* Fix - guard itemData access in party loot click handler by @Jumbalicious79
* Fix - token arrow key movement getting stuck/allowing movement it shouldn't
* Fix - issue with light blurring through wall on scenes that are auto scaled
* Fix - interaction with note inputs/highlighting text
* Fix - issue with different border color based on existing tokens was not working for custom statblocks on DDB or open5e monsters
* Fix - chat message history growing without bound due to broken length check by @Valamorde
* Fix - PeerManager stale connection interval not cleared on teardown by @Valamorde
* Fix - wall and player draw undo buffers growing without bound by @Valamorde
* Fix - players failing to get campaign data when joining from character sheet by @Valamorde
* Fix - only enable peer cursor/ruler on rebuild if setting is enabled
* Fix - player theme color not being picked up for things like streamed cursor or player border
* Fix - issue with theme color observer due to changes when new dice were added to player sheets
* Fix - issue where dice warning appears for players when it shouldn't
* Fix - issue with DM load time; Improve other observers to return/stop where possible
* Fix - guard redraw_drawn_light against 0-dimension OffscreenCanvas crash by @Jumbalicious79
* Fix - track.js setTags assignment and CSV import crash by @Jumbalicious79
* Fix - /timer command not working with Unicode characters (e.g. Turkish) by @Valamorde
* Fix - more explicit line of sight cache clearing for tokens, light, drawings, fog, elev (point los tools and token vision
* Fix - issue where wall updates were not recalculating los for some point los tools by @Valamorde
* Fix - HP meter padding causing image/hp meter to be out of alignment during drag
* Fix - changing token size/settings should update token selection box
* Fix - use options object for redraw_light_walls in KeypressHandler by @Jumbalicious79
* Fix - issue with esc not deselecting tokens or clearing polygon drawings, esc should allow staying on same menu but act as cancel drawing
* Fix - issue with wall drawing display if scenes scale has changed
* Fix - stop scene loading in reset_canvas when scene map has 0 dimensions by @Jumbalicious79
* Fix - issue where roll buff select/input would stay focused and pressing space would toggle it
* Fix- issue with condition icon size at large scene scales
* Fix - another issue with spell list detection
* Fix - combat tracker setting to auto select/scroll to next should only select tokens you control/have vision shared with and only scroll to those visible by players
* Fix - replace blocking confirm() in map_load_error_cb with non-blocking banner by @Jumbalicious79
* Fix - update Open5e to v2 api and fix data processing for Open5e creatures (currently placed open5e creatures will need to be replaced)
* Fix - combat tracker placing tokens off center if moving from different grid sizes/scaled scenes
* Fix - issue with selected tokens box not including already selected token when holding shift to add to the selection
* Fix - change chat language button showing a letter
* Fix - adjust draggable warning to not include items we don't initialize drag on
* Fix - scores on top roll buttons for players
* Fix - journal rename in right click menu and remove redundant button)
* Fix - Adjust dm screen hover title from show/hide -> open dm screen
* Fix - an issue where dragStopTimer wouldn't be cancelled sometimes resulting in an error when dropping/redragging a token 
* Fix - issue with dragging two different tokens in quick succession (<200ms) causing an error
* Fix - issue with shop table coin image size in custom statblocks
* Fix - remove unused dragbox that appears in top left (very small) when using 'select only fully inside' drag (drag up vs down)
* Fix - issue of players moving off map
* Fix - door conversion converting object walls
* Fix - death saves rolls and hit dice not rolling or not applying healing 

### Other Changes

* Wall point snapping and circular-poly walls by @jeffsenn
* QoL - make object walls, hidden icons toggles so they can be used with more tools
* QoL - Add wall tool descriptions on hover
* QoL - make font size in note editor an input instead of dropdown to allow more customizability
* QoL - scroll wheel to adjust HP and max HP in combat tracker by @Valamorde
* Add different icon for aoe origin rotate then group rotate
* Add store visual grid size setting and quick toggle to set stored size
* Add hotkeys F1->F4 to load saved locations (shift+F1 -> shift+F4)
* Add rubber band "locked" view mode to spectator
* Update character token when buff/debuff selected from dropdown by @lzenner
* Add chat popup message if /w format is incorrect
* Add more error handling to token drag
* Performance - improve vision performance by reducing drawImage calls
* Performance - improve token drag performance
* Add Valamorde to contributors list


## New Contributors
* @Valamorde made their first contribution

**Full Changelog**: https://github.com/cyruzzo/AboveVTT/compare/1.52...1.53


# Hotfix 1.52

### Bug Fixes 🛠
* Fix - context menu z-index
* Fix - issue with extra token data
* Fix - issue with audio token error if audio is mixer but token doesn't exist
* Fix - font face not accessible error
* Fix - Add retry with backoff for fetchCampaignCharacterIds by @Jumbalicious79
* Fix - default to monster stat block on token creation if custom statblock is missing on DDB tokens
* Fix - Add optional chaining for walls check in do_check_token_visibility by @Jumbalicious79
* Fix - Guard draggable enable/disable calls in Token.place() by @Jumbalicious79
* Fix - Protect startup settings parse from corrupted localStorage by @Jumbalicious79
* Fix - Correct string length validation in campaign info functions by @Jumbalicious79
* Fix - improve behavior of custom token sizes by @jeffsenn
* Fix - error return value for gridsize by @jeffsenn
* Fix - issue in firefox loading issues on the character listing page and other undefined error during load on all pages
* Fix - Swap inverted isNaN branches in AoE size parsing by @Jumbalicious79
* Fix - Add missing typeof in conditionImmunitiesHtml type check by @Jumbalicious79
* Fix - Use correct ItemType for Open5e in canDelete() by @Jumbalicious79
* Fix - some things displaying the delete option in the context menu that shouldn't
* Fix - Change assignment to comparison in TokenMenu conditions by @Jumbalicious79
* Fix - Swim Speed visibility checks wrong variable by @Jumbalicious79
* Fix - Add response.ok check to fetchMembership by @Jumbalicious79
* Fix - Replace undefined importData with sceneData in catch handler by @Jumbalicious79
* Fix - Correct property name targetFlip to tokenFlip by @Jumbalicious79
* Fix - Add missing push in multi-select Place context menu by @Jumbalicious79
* Fix - Replace undefined ddbMessage with firstPending in sendNewFulfilled by @Jumbalicious79
* Fix - Use regex instead of string literal for whitespace removal by @Jumbalicious79
* Fix - Add missing $() wrapper for temp HP selector by @Jumbalicious79
* Fix - Use data.current instead of loop variable tokenID in ct_load by @Jumbalicious79
* Fix - Assign filter result back to orderedChannels in deleteChannel by @Jumbalicious79
* Fix - Projector toggle sets ProjectorEnabled to true when activating by @Jumbalicious79
* Fix - issue with initializing video devices
* Fix - Guard audio track access in video call when mic unavailable by @Jumbalicious79
* Fix - Correct spellSave and damageType argument positions in roll() by @Jumbalicious79
* Fix - Check diceCurrentPeers instead of currentPeers in getDiceMedia by @Jumbalicious79
* Fix - Guard scrollIntoView with optional chaining in combat tracker by @Jumbalicious79
* Fix - Use correct abort controller variable in getAllUserFiles by @Jumbalicious79
* Fix - missing error variable in catch
* Fix - Replace splice-in-loop with filter in rebuild_buffs() by @Jumbalicious79
* Fix - issue with double rolls for player extras
* Fix - extras stats on 2014 monsters rolling as hit
* Fix - hasClass does not accept arrays, use .is() selector by @Jumbalicious79
* Fix - damageType undefined in formula button contextmenu handler by @Jumbalicious79
* Fix - replace all drop notation markers in dice expressions by @Jumbalicious79
* Fix - re-enable rebuild_peerManager with exponential backoff by @Jumbalicious79
* Fix - issue when font size is applied to spell lists
* Fix - wrong variable in imageHtml catch handlers by @Jumbalicious79
* Fix - condition bar height uses sizeWidth instead of sizeHeight by @Jumbalicious79
* Fix - revert unintended .key and .size changes from file picker cleanup by @Jumbalicious79
* Fix - don't connect to AVTT websocket on plain sheets
* Fix - our dice stream gamelog button shouldn't be visible if disabled
* Fix - self-comparison in color_from_pc_object() by @Jumbalicious79
* Fix - incorrect property access in ScenesHandler build_adventures() by @Jumbalicious79
* Fix - drop target in audio panel not highlighting correctly
* Fix - Add error handling to AboveApi fetch calls by @Jumbalicious79
* Fix - DDBApi.lookForErrors now throws on error paths by @Jumbalicious79
* Fix - Guard drawImage in redraw_drawings against 0-dimension canvas by @Jumbalicious79
* Fix - Add retry with exponential backoff for fetchCampaignInfo at startup by @Jumbalicious79

### Other Changes

* Improved Select Box, Selection, and Rotate Handles Visuals by @jeffsenn
* QoL - Add conditions to roll buffs/debuffs
* QoL - add an 'add token' button to monster links in notes. Can click/drag from notes created in avtt, for imported source books only click to add is supported from their iframe in app
* Move 'view note' into our draggable window with minimize capability/window containment
* Add dice stream back to allow DM/Spectator to connect to players. Players will still use DDBs stream to stream to each other
* Document "shift token add" by @jeffsenn
* Optimize: zoom, gamelog button find, url edits by @jeffsenn
* Simplify and localize splash screen handling; close also with esc key by @jeffsenn
* Move some token drag code into a function to reduce duplicate code
* Adjust token sync to reduce duplicate code
* Add new dice event listener earlier in load

### New Contributors
* @Jumbalicious79 made their first contribution


