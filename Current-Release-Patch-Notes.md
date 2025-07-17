# Patch 1.40 
(awaiting store approval can be downloaded manually from https://github.com/cyruzzo/AboveVTT/releases/tag/1.40 if you'd like it sooner)

## Bug Fixes 🛠
* Fix - issue where player/monster names were not added to minimized sheet titles; Fix - issue where scene previews aren't displaying on click
* Fix - issue where disabling selected token vision toggle while having a token selected doesn't reveal doors for DM
* Fix - issue with player sheet aoe button type detection for some spells due to class changes; 
* Fix - more spelling issues in token prefix dictionary
* Fix - issue with homebrew items send to gamelog not functioning
* Fix - error when image undefined for monster statblocks 
* Fix - issue with ability buttons when font size is adjusted in a custom statblock
* Fix - issue with color picker layout in some locations (eg. preset auras)
* Fix - issue with fog brush leaving small outline for dm when adding fog on top of existing fog
* Fix - issue with updating pc before pc object exists
* Fix - issue where players could drag restricted access tokens that are not grouped if selected
* Fix - issue with storing extra pc data
* Fix - issue with dice roll buttons that include text on the player sheet
* Fix - issue with combat tracker reset button
* Fix - issue with player accessible stats conflicting with other hp setting on player tokens 
* Fix - issue where 'player accessible stats' option appeared in pc token setting default options
* Fix - context menu and gamelog display issue with roll butto with text formated as 'd6' or other rolls with 0 as the modifier 
* Fix - issue with leading zeros for constants in dice formula
* Fix - issue with multiple option values
* Fix - error caused by undefined note title

## Other Changes
* Add a basic carousel option for combat tracker

![carosel-ct](https://github.com/user-attachments/assets/2bec58ff-c082-4f33-9a46-fd17c4b5038e)

* QoL - token menu adjustments to make setting up tokens faster (merge most of token adjustments/options, move some settings to main panel)

![token-context-changes](https://github.com/user-attachments/assets/8724b38f-c18d-427b-b71e-dd1ffffd0bcb)
* QoL - add button to create token note shared with players by default
* Attempt at reducing the frequency of the reconnect needed popup - should only occur if it fails to reconnect within a few seconds of disconnect.
* Performance - minor memory reduction for player view; 
* Performance - reduce files loaded on campaign page/popout gamelog to speed up loading on those pages
* Performance - improve performance when 'vision check while moving tokens' is enabled
* Scene Data - 3 scenes from where evil lies scene data by Disil

