# Patch 1.48

### Bug Fixes 🛠
* Fix - issue with token wall scaling
* Fix - vision cache issue
* Fix - error if null monster id
* Fix - zindex issue causing some windows like journal editor to appear behind others when openned
* Fix - issue with accented characters in item names preventing items from loading properly in the loot table; Beta Fix - issue with delete dm screen custom page button
* Fix - attempt to prevent context menu from opening on some touch devices while dragging tokens
* Fix - issue with flat damage rolls
* Fix - issue with circle walls (token and darkness)
* Fix - issue with token walls not updating when someone else moves a token
* Fix - odd scroll behaviour of sidebar items
* Fix - issue with custom statblock spells detection for `At will:` being case sensitive
* Fix - issue with using links in spell lists in custom statblocks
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
* Fix - issue with notes titles that are too long pushing close button out of window


### Other Changes

* QoL - add multiselection for tokens and scenes. Support drag out tokens, drag and drop for encounters built in avtt and limited right click menu options. The controls are the same as when in rearrange mode `CTRL` to individually select, `SHIFT` to select all items between (in same folder).
![multi select (1)](https://github.com/user-attachments/assets/baef6478-f613-4f4a-90be-5f9c6935e18a)
* Add Weather intensity by @Drenam1
* QoL - add weather preview on dropdown/slider change
![weather intensity](https://github.com/user-attachments/assets/c75f600f-d6f5-45e7-afc6-1eef5d560229)
* QoL - add roll with adv/dis option to buttons below gamelog
![advdis](https://github.com/user-attachments/assets/a016e1a8-4a97-4ede-8fe8-12f8c6765758)
* Add importer buttons to journal page for quick handout importing; Add azmoria avtt file picker drag to journal panel; 
![import journal handouts](https://github.com/user-attachments/assets/51384ad0-b4c1-4b54-9582-98f5a8e25c08)
* Add token random name generator button by @Drenam1
![rename](https://github.com/user-attachments/assets/70ba527c-4c7e-4fc6-bce2-c8453acfcd06)
* Add combat tracker option to add tokens not controlled by players to combat as hidden
* QoL - Player combat tracker setting for next turn (on deck) indicator by @Drenam1
* QoL - add a 1/4 damage button to gamelog buttons for save+resistance
* Add reroll damage 1's to roll buffs for feats like tavern brawler
* Added multiple options for Hunters Mark, Spirit Shroud, and Conjure Minor Elementals to roll buffs by @lzenner
* Add option for custom aura/light animation RPM
* Add ping scene/token to help->shortcuts list
* QoL - add option to enable alphanumeric labels for grid
* QoL - add custom pages to DM Screen
* QoL - globally save some UI settings that are likely going to be the same preference across campaigns, instead of per campaign
* QoL - Add UVTT drag in for azmoria's avtt file picker 
* QoL - Self rolls/whispers shouldn't display a pending roll with ddb dice disabled for players (pending rolls will still display when on the same DDB account)
* QoL - in the editor 'enter' should always insert a paragraph element instead of copying the element the cursor is still inside (breaking out of containers should still be possible on 'enter' keypress on an empty line))
* QoL - add hover text to icon ui main buttons
* Scene Data - frtts tenebrous stone, quarry by Mordwraith

### Performance 
* Performance - improve performance of point line of sight light drawings
* Performance - improve weather performance by @jeffsenn

## New Contributors
* @lzenner made their first contribution