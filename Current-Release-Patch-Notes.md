# Hotfix 1.52
(awaiting store approval)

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

## New Contributors
* @Jumbalicious79 made their first contribution




# Hotfix 1.51.1 
### Bug Fixes 🛠
* Fix - issue with text placement due to double scaling, and shown token names always displaying
* Fix - issue with z-index for moveable windows
* Fix - hp visuals not being hidden when token isn't visible
* Fix - token settings order so disable border is beside border color and flip is beside heading 
### Other Changes
* Adjust selected token border size/position
* Don't pop moveable frames ahead of things that should be in front of them by @jeffsenn


# Patch 1.51

### Dice Bug Fixes 🛠
* Fix - issue where using DDB dice buttons is rolling two sets of dice due to DDB changes to their click events on buttons
* Fix - issue where expanding dice results wouldn't display adjusted roll formula
* Fix - issue with icon rolls when dice are disabled outside of avtt
* Fix - issue with custom stat blocks rolls if roll action is not found
* Fix - implement retries for dice roll and clear wait time for rolls if they fail
* Fix - stop dice numbers from appearing over chat dice when clicking roll buttons on sheets
* Fix - issues with spell/damage type for roll results
* Fix - dice send to overrides from other tabs/windows
* Fix - issue with new dice settings not being respected, fixes disabled 3d dice
* Fix - issue with changing default roll to causing player page to crash after next roll due to DDB change
* Fix - issue where DM joining AVTT as a player character that isn't their own can't roll 3d dice

### Bug Fixes 🛠
* Fix - issue where highlighted scene button doesn't update when saving a scene
* Fix - issue with 100% wide images not stretching to fit notes
* Fix - issue where key press group rotate during group rotate commit could cause errors until refresh due to missing token images
* Fix - selected border on different scene scales
* Fix - issue with hide scene from player users button also hiding it from the DM user when spectating/viewing as player
* Fix - an issue with cursor getting stuck as crosshair
* Fix - issue with weather always adjusting current scene data
* Fix - issue where scene defaults are not being set when creating a new scene
* Fix - issue with color pickers in preset menus

### Other Changes
* Scene Data - GoS map A7 by Herodragon33
* Token Drag Select - improved hit targeting for rotated tokens; bottom to top drag only selects fully enclosed tokens by @jeffsenn
* Refactor grid by @jeffsenn
* QoL - allow splitting of grid for any multiple of 5
* QoL - add Point LoS Light custom presets
* Implement token image default rotation to allow setting a heading/facing direction by @jeffsenn
* Token "select all" Key + code cleanup by @jeffsenn
* Refactored Extension Loader by @jeffsenn