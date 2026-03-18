# Hotfix 1.51.1 (awaiting store approval)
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