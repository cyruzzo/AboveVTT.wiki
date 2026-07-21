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