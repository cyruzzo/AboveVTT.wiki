# Patch 1.48
(awaiting store approval)

### Bug Fixes 🛠
* Fix - issue with token wall scaling
* Fix - vision cache issue
* Fix - error if null monster id
* Fix - zindex issue causing some windows like journal editor to appear behind others when openned
* Fix - issue with accented characters in item names preventing items from loading properly in the loot table; Beta Fix - issue with delete dm screen custom page button
* Fix - attempt to prevent context menu from opening on some touch devices while dragging tokens
* Fix - issue with flat damage rolls
* Fix - issue with circle walls (token and darkness); Fix - issue with token walls not updating when someone else moves a token
* Fix - odd scroll behaviour of sidebar items
* Fix - issue with custom statblock spells detection for `At will:` being case sensitive; Fix - issue with using links in spell lists in custom statblocks
* Fix - issue where point los fill tools wouldn't display correctly if loading from a different scene with smaller dimensions
* Fix - issue with grid wizard aligners not being on map if offset or grid size is too large
* Fix - issue with cached file picker urls
* Fix - issue with journal site embeds from file picker using ' in folder structure; Beta Fix - error on load of some scenes
* Fix - issue where previews would stay after hitting cancel; Beta Fix - scale position/size of weather light canvas drawings since we scale canvas now
* Fix - error dragging tokens without a statblock into encounters built in avtt; Fix - issue with copied token urls from settings panel
* Fix - issue with fallback statblocks
* Fix - issue with token size for vertical hexes
* Fix - issue with grid brush for square grid (solution by j3f)
* Fix - drag over highlight on scene panel if scrolled; 
* Fix - infinite loop if scene parentId = undefined
* Fix - error on temp canvas not existing due to slow load
* Fix - issue with some scene settings not displaying previews when expected

### Other Changes

* QoL - add custom pages to DM Screen
* QoL - add hover text to icon ui main buttons
* QoL - globally save some UI settings that are likely going to be the same preference across campaigns, instead of per campaign
* QoL - Player combat tracker setting for next turn (on deck) indicator by @Drenam1
* QoL - add roll with adv/dis option to buttons below gamelog
* QoL - add multiselection for tokens and scenes. Support drag out tokens and limited right click menu options
* QoL - Add UVTT drag in for azmoria's avtt file picker 
* QoL - Self rolls/whispers shouldn't display a pending roll with ddb dice disabled for players (pending rolls will still display when on the same DDB account)
* QoL - add a 1/4 damage button to gamelog buttons for save+resistance
* QoL - in the editor 'enter' should always insert a paragraph element instead of copying the element the cursor is still inside (breaking out of containers should still be possible on 'enter' keypress on an empty line))
* QoL - add option to enable alphanumeric labels for grid
* QoL - add weather preview on dropdown/slider change
* Add reroll damage 1's to roll buffs for feats like tavern brawler
* Added multiple options for Hunters Mark, Spirit Shroud, and Conjure Minor Elementals to roll buffs by @lzenner
* Add ping scene/token to help->shortcuts list
* Add token random name generator button by @Drenam1
* Add combat tracker option to add tokens not controlled by players to combat as hidden
* Add option for custom aura/light animation RPM
* Add importer buttons to journal page for quick handout importing; Add azmoria avtt file picker drag to journal panel; Fix - issue with notes titles that are too long pushing close button out of window
* Add Weather intensity by @Drenam1
* Scene Data - frtts tenebrous stone, quarry by Mordwraith
* Performance - improve performance of point line of sight light drawings
* Performance - improve weather performance by @jeffsenn

## New Contributors
* @lzenner made their first contribution

# Patch 1.47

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


