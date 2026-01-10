# Patch 1.47
(awaiting store approval)

### Bug Fixes 🛠
* Fix - issue where loot table would pick up the wrong item due to them having the same ID on DDB
* Fix - issue with player tokens not being able to be dragged out after hitting a + to add a token to the scene
* Fix - issue with DDB source importer due to DDB changes of library page
* Fix - another issue with access to owned/shared books for scene imports by @jeffsenn
* Fix - issue with custom light/aura masks not displaying properly
* Fix - missing back button on DDB source page
* Fix - issue where loading beholder wasn't displaying immediately on clicking a DDB source 
* Fix - issue where some chapters wouldn't load for books that include floating maps we load notes from
* Fix - issue with file picker images loading in journal
* Fix - issue where UVTT files would double load causing walls to be out of place
* Fix - issue where some chapters wouldn't load for books that include map locations for notes in floating maps
* Fix - issue where DM dice toolbar was hidden due to ddbs menu changes
* Fix - issue where menu items wouldn't be visible/scrollable to on smaller windows
* Fix - issue with menu z-index being behind windows 
* Fix - issue with unique token monster popout statblocks not loading in their own window
* Fix - issue with the `+` sign causing files to fail to load in folder names in azmoria's avtt file picker
* Fix - issue with send to gamelog right click whisper menus; Beta - add send to gamelog buttons to DM Screen Chunks; 
* Fix - issue with note table size due to DDB overwriting custom sizing; 
* Fix - move send to gamelog buttons slightly over for rollable tables so they are easier to click if table is 100% width
* Fix - alignment of lock icon in token menu
* Fix - issue with loot tables if item quantity > 10 (max allowed by DDB for some items)


#### Loot Table/Shops

* QoL - add basic shop template to notes
* QoL - add ability to add/remove coins from party inventory from loot table
* QoL - allow custom items in loot table to be added to inventory
* QoL - make quantities in loot table be input that set to 0 and sync to other players after being added to inventory. DM can reset the input
* QoL - adds an "add all" button to treasure tables and a number to take input; 
> ![shop](https://github.com/user-attachments/assets/51251525-f872-450a-b408-14287a03c6c6)

### Other Changes

* Add Dm Screen Implementation by @Drenam1
> Content displayed is basic rules + additional DMG rules if owned/shared with you, custom pages are planned for a future release
![dmscreenexample](https://github.com/user-attachments/assets/aba51de4-bb83-455a-9d0e-b137efeb3a87)
* Add polygon to token wall option shapes
> ![token wall polys](https://github.com/user-attachments/assets/ceebc981-d822-4257-b36d-c9c5a7a479a5)
* Allow DDB Character Sheet Overhaul extension to load iframes with avtt on character sheet
* Remove video selection from onedrive file picker due to changes on onedrives end preventing videos from working 
* QoL - add token size and image scale to token folder override options
* QoL - Set default for icon/mobile UI to enabled as it can be difficult to enable on some devices
* QoL - add hotkeys for opening statblocks (b), popout selected tokens stat blocks (shift+b) and hiding/unhiding tokens (h)
* Scene Data - WEL scene data by Disil and WhoctorDo;  TFTYP (forge of fury) scene data by Lauriel;
* Performance Fix - issue with vision performance and redrawing light when opening doors


