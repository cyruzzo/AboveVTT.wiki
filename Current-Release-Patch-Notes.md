# Hotfix 1.55 (awaiting store approval) 

### Bug Fixes 🛠
* Fix - incorrect observer being disconnected
* Fix - make sure observers are disconnected if already exist
* Fix - issue with crit roll/perfect crit for rolls that include format of `d6` instead of `1d6`
* Fix - error when several dice rolls happen at once for players
* Fix - add delete to menu for players if tokens are deleteable by players
* Fix - ensure line of sight is checked at end of scene load for DM
* Fix - issue with darkness aoe and token walls not correctly blocking vision
* Fix - issue where drawn light would reveal tokens if not player tokens were present on the map
* Fix - door name positioning
* Fix - Ensure condition hover timeouts are cleared
* Fix - issue with dice panel not being available to dms if window is too small

### Other Changes

* QoL - remove tokens from scene that have moved through a cross scene portal
* Highlight portal that was used for other players/dm
* QoL - add button to quickly add tokens, roll and save info to quick roll when a save roll is detected
* QoL - selected aoe will add tokens inside the aoe to quick rolls when using gamelog button or token menu option
* Performance Fix - dom elements being added without being removed leading to potentially infinite empty elements
* Performance - improve light redraw performance when many tokens are on the map
* Performance - improve multiple selected token dragging
* Performance - add wall cache when redrawing vision when moving several tokens, limit rays when checking more token vision at once
* Performance - Throttle token drag, scroll drag and ruler more
* Performance - improve vision updates while dragging by looking up fewer pixels with getImage
* Performance - clamp scene scale in wizard adjust background layer to not need resize
* Performance - adjust vttwrapper so it doesn't need to be resized to reduce redraws



# Hotfix 1.54.1  

### Bug Fixes 🛠
* Fix - issue with tremorsense monsters being unplaceable
* Fix - issue with light presets if not including new devilsight/truesight
* Fix - issue with door name 'always display name' not being togglable on the first time the menu is opened if default is off
* Fix - issue with export reminder not being togglable off

# Patch 1.54

### Bug Fixes 🛠
* Fix - issue with right click place token for specific token images when using azmoria avtt file picker, causing the limited time link to be applied to the token
* Fix - issue where popping out a note prevents it from being reopenned in the abovevtt window
* Fix - issue where reopenning a minimized note from the sidebar causes it to display incorrectly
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
* QoL - add custom statblock CR to token listing
* QoL - Add stop and  pause / play buttons to gamelog timers
* Add warning and download export button to reset link confirmation box
* Add devilsight and truesight as seperate options so you no longer need 2 tokens if a pc has 2 types of vision
* Add door/window/portal name options
* Improved sendd to gamelog whisper menu (including Image Popup feature); Spectator whispering by @jeffsenn
* Stat block cleaner look for Send to Gamelog by @jeffsenn
* QoL - add more slash command info to chat hover
