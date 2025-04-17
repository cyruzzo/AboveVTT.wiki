# Patch 1.38 
(awaiting store approvals [Download Zip](https://github.com/cyruzzo/AboveVTT/releases/download/1.38/AboveVTT-1.38.zip) for manual install if wanted before then)

## Bug Fixes 🛠

* Fix - sheet crash when adding extras
* Fix - issue with shift+v being disabled or clicking of a token after using it not revealing doors correctly for the DM
* Fix - issue with vision sometimes preventing movement, tokens from appearing or walls not blocking vision.
* Fix - issue where in come cases arrow keys wouldn't work for movement if vision and light ranges are set to 0
* Fix - issue where in some cases players own token could be hidden from the player in fog or darkness 
* Fix - edge case players could place a token directly on a wall losing vision of it in some cases
* Fix - issue with custom stat block hp/ac/initiative detection for 2024 statblocks
* Fix - combat grouping header 'token' should not be part of any 'select group' if the tokens were grouped before being added to combat
* Fix - issue where copying a token from monsters would not pick up darkvision and individually customized images would fail to read darkvision customization
* Fix - updating a locked condition test should update the saved text without having to click it off/on again
* Fix - issue with chat roll commands just being send to chat as normal messages
* Fix - healing shouldn't be reduced by saving throws in quick roll
* Fix - quick roll should set minimum damage = 1
* Fix - issue with some more roll modifier dectection eg. /r 1d20+DEX Dex:save would error for players
* Fix - issue with getting player stats when scores on top 
* Fix - issue with getting player PB in mobile layout
* Fix - issue where menus like moving inventory items wouldn't be visible from the manage inventory pane
* Fix - mobile nav button sometimes not showing up on opening the sheet

## Roll QoL Adjustments

* QoL - Add custom rolls for 8 & 9 key by @jeffsenn
* QoL - Allow customizing other numkey roll buttons, add auto roll option.

These accept roll commands as if they started with `/r ` (see [Dice Rolling Commands](https://github.com/cyruzzo/AboveVTT/wiki/Dice-Rolling-Commands) for more info)
![image](https://github.com/user-attachments/assets/8d5a858f-5b8b-4564-afa5-98978cc435f5)

* QoL - Add pin to sheet option for roll buff/debuffs

![pinBuffs](https://github.com/user-attachments/assets/78ab779a-e132-4acb-987b-a5d78265398f)

* QoL - Add `min` to dice commands eg. `1d20min10`
* QoL - Rage buff will auto add advantage to str checks and saves
* Add trance of order, reliable talent and great weapon fighting feat to roll buffs

## Other Changes

* QoL - add more custom condition options, allow emojis/symbols to work from the emoji menu

![Emoji custom conditions](https://github.com/user-attachments/assets/65fb429a-8336-47c2-a108-69a2890ce91a)

* QoL - Adjust conditions to alternate sides so that if there are more than 6 they are evenly distributed right/left
* QoL - add copy audio playlist option
* QoL - add resistance button to quick rolls
* Adjust Reveal in Fog -> Reveal in Fog/Ignore LoS Checks and update its hover description when enabled
* Adjust Bucket Fill -> Point LoS Fill to help reduce confusing it with traditional bucket fill