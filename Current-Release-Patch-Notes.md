# Hotfix 1.54.1 (awaiting store approval)  

### Bug Fixes 🛠
* Fix - issue with tremorsense monsters being unplaceable by @Azmoria in https://github.com/cyruzzo/AboveVTT/pull/4358
* Fix - issue with light presets if not including new devilsight/truesight by @Azmoria in https://github.com/cyruzzo/AboveVTT/pull/4360
* Fix - issue with door name 'always display name' not being togglable on the first time the menu is opened if default is off by @Azmoria in https://github.com/cyruzzo/AboveVTT/pull/4361
* Fix - issue with export reminder not being togglable off by @Azmoria in https://github.com/cyruzzo/AboveVTT/pull/4362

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
