### Tooltips and Shortcuts

#### Auto tooltips

Some words will be have tooltips auto applied. They list as follows:
| Type   | Phrases/Words|
| -------- | ------- |
| Basic Actions | attack action, magic action, dash, disengage, dodge, help, hide, ready, search, utilize, opportunity attack, grapple, shove, improvise, two-weapon fighting, interact with an object, study, influence, opportunity attack(s) |
| Senses | truesight, blindsight, darkvision, tremorsense |
| Skills | athletics, acrobatics, sleight of hand, stealth, arcana, history, investigation, nature, religion, animal handling, insight, medicine, perception, survival, deception, intimidation, performance, persuasion |
| Conditions | blinded, charmed, deafened, exhaustion, frightened, grappled, incapacitated, invisible, paralyzed, petrified, poisoned, prone, restrained, stunned, unconscious |
| Rules| hit dice, temporary hit points, inspiration, half cover, three-quarters cover, total cover, difficult terrain, falling, suffocating, lightly obscured, heavily obscured, climbing swimming crawling, surprise, flying, underwater, concentration |

You can prevent auto tooltips or other abovevtt formatting by highlighting text then select formats->containers->ignore abovevtt auto formating.

#### Adding tooltips manually from the link tool

You can add tooltips for various DDB items from the link tool. Enter the URL, text to display and select DDB Tooltip link in the class dropdown<br><br>
![image](https://github.com/user-attachments/assets/d0b1bcc8-c104-4c35-bf24-4f370dcd9e8a)

#### Adding links and tooltips to other existing notes

After creating a note you can right click it and select copy note link. This will copy a shortcut you can paste into other notes or statblocks to create a tooltip/link for that note.<br><br>

![image](https://github.com/user-attachments/assets/1a78a0a4-8d61-4ac3-ada0-c8bf6ee2624f)


#### Journal Shortcuts

There are also several shortcuts that can be used in notes, statblocks and chat. Several of these may require an item/page id, for example from a monster URL `https://www.dndbeyond.com/monsters/4775801-ape` the id would be the final part `4775801-ape`. Text after a `;` is generally the display text.

| Type   | Example |
| -------- | ------- |
| Monster | [monster]`monster id`;`display text`[/monster] <br> eg. [monster]4775801-ape;Ape[/monster] will display Ape and link/tooltip to the ape statblock above |
| Spell | [spell]`spell id`;`display text`[/spell]  |
| Magic Item | [magicItem]`magic item id`;`display text`[/magicItem]  |
| Language | [language=`language name`]Text to write in the selected language[/language] <br>eg. [language=draconic]This will be only readable to those with the draconic language or the DM[/language] |
| Weapon Property | [wprop]`weapon property`[/wprop] <br>eg.[wprop]Sap[/wprop] or [wprop]Light[/wprop]  |
| Equipment | [item]`equipment id`;`display text`[/item] <br>eg. [item]406-ball-bearings;Ball Bearings[/item]  |
| Roll | Most simple rolls are auto detected but this can be used for adding complex roll buttons using chat roll commands<br> eg. [roll]/r 2d20kh1+1d6+4[/roll] |
| Tracker | create a tracker for spells, abilities or other purposes. <br>eg. [track]Rage 2[/track] will create a tracker beside the word rage with default value of 2 |
| Note | This will be created from the above when copying a note link but can also be used with notes that have unique names <br>eg. if only 1 note has the word `treasure` in it or is named `treasure list` you could use [note]treasure[/note] instead of also needing the id from copying the link |


