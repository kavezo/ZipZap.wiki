# Types of objects

This section deals with the different representations of game items.

## Battle skills

### Arts
These aren't found in any list in the user's data or the server's data, but must be passed in battle and are how pieces and cards store the information about what their skill/passive/magia/connects do. More information can be found [in this doc](https://docs.google.com/document/d/1lHu_4BG5zdBvaV_9QCqQ3TsdNNL5PE6Ww_2tBC4RDzQ/edit).

These have the following keys (more complete info in the above document):
|Key|Information|Example value|
|---|---|---|
|artId|The ID of the art.|510005000|
|verbCode|What the art generally does|CONDITION_BAD|
|effectCode|More specifically what the art does|CURSE|
|targetId|Who gets the effect and how|TARGET|
|effectValue|How strong the effect is|150 // in this case, 15% of HP|
|enableTurn|How many turns the effect lasts|1|
|growPoint|How much improving the skill that casts the art (e.g. magia level, memoria ascension) will improve the effect|0|
|probability|How likely (/1000) it is that the art will be effective|1000|
|parameter|An extra parameter that some skills need|788 // for Alina's addict killer magia|

### Skills
These objects also aren't found in a list, but are in memoria and cards.

They have the following keys:
|Key|Information|Example value from Iroha's rank 5 magia|
|---|---|---|
|id|The ID of the skill. Not really used anywhere else.|10015|
|groupId|This is used for which icon to show for the skill, but may be used in unknown ways by the game.|1014|
|name|The name of the skill, displayed in battle|Strada Futuro|
|shortDescription|A description of the skill, appears in battle|Damages All Enemies [VI] / Heal (Team) / Revive|
|artId#|The ID for the #th art that evoking the skill provides|100300106 // for artId1|
|art#|The #th art that evoking the skill provides|{art object}|

## Magical girls

### Cards
A card generally represents the information of a magical girl that changes with rarity, such as the rarity itself, starting stats, and materials needed to awaken to the next stat. There are also some pieces of info that don't change with rarity in practice in the game such as disk set, element, and name, and can be abused with modding to have a magical girl change as she evolves. (Some of this information is actually duplicated from the chara, which doesn't change with rarity, and the game may not acknowledge mods to card info when it really reads that info from the chara.)

The user's cards are found in `data/user/userCardList.json`. A list of all the cards in the game are technically in `cards.json`, but it's more complex than a simple list of the cards -- the structure of `cards.json` looks like this:

```
[
  {
    charaId: ...,
    cardList: [{
      cardId: ...,
      >>card: {...}<<
    }],
    chara: ...
  },
  ...
]
```

A card has the following information:
|Key|Information|Example value from 5* Iroha|
|---|---|---|
|cardId|Generally the charaId, followed by the rarity.|10015|
|charaNo|ID of the character|1001|
|miniCharaNo|The ID of the sprite to display in battle|100101|
|magiaCharaNo|The ID of the animation to play during magia|100101|
|cardName|The name of the character|Iroha Tamaki|
|rank|Rarity of the character|RANK_5|
|attributeId|The element of the character|LIGHT|
|initialType|The type of the character|HEAL|
|growthType|If any stats grow faster than others|BALANCE|
|attack|Attack stat at level 1|1569|
|defense|Defense stat at level 1|2083|
|hp|HP stat at level 1|5505|
|rateGainMpAtk|Multiplier (/1000) for how much MP you gain on attack|1000|
|rateGainMpDef|Multiplier (/1000) for how much MP you gain when someone attacks you|1200|
|magiaId|The ID of the magia skill|10015|
|cardMagia|The full magia skill|{skill object}|
|doppelMagiaId|The ID of the doppel skill (absent for characters without Doppel)|100100|
|doppelCardMagia|The full doppel skill|{skill object}|
|doppelCharaNo|ID for the animation to play during doppel|100100|
|doppel|The full doppel object|{doppel object}|
|skillId|The ID of the connect skill|10015|
|cardSkill|The full connect skill|{skill object}|
|pieceSkillList|No idea, it's an empty list for all of them|[]|
|maxPieceSkillList|No idea, it's an empty list for all of them|[]|
|commandType1|First disk (in this case, Accel)|MPUP|
|commandType2|Second disk|MPUP|
|commandType3|Third disk (in this case, horizontal Blast)|RANGE_H|
|commandType4|Fourth disk|RANGE_H|
|commandType5|Fifth disk|CHARGE|
|illustrator|Illustrator of card art|Sasagi Kohshi|
|cardCustomize|Object containing all items needed to awaken|{cardId: 10015<br>  giftId1: 142<br>  gift1: {gift object}<br>  giftNum1: 15 // 15 light orbs needed<br>  bonusCode1: ATTACK // putting this item boosts atk<br>  bonusNum1: 60 // 6% boost to attack}|
|openDate|The date after which this card is available to use|2020/06/15 00:10:00|

### userCards
These objects store the information about how the user has edited the card (e.g. the level they have raised it to), and generally it is information that is wiped when the card is awakened. Cards wrapped in userCards are what are stored in `data/user/userCardList.json`.

Keys in userCard:
|Key|Information|Example value from Iroha|
|---|---|---|
|id|A UUID that represents the card|(UUID)|
|userId|The user's ID|(UUID)|
|cardId|The card's ID|10011|
|displayCardId|The art that the user has set to display for this card|10011|
|revision|How many extra slots the card has|0|
|attack|Attack stat|1237|
|defense|Defense stat|1631|
|hp|HP stat|4325|
|level|Level|9|
|experience|Extra experience that hasn't contributed to leveling yet|45|
|magiaLevel|Magia level|1|
|enabled|Whether the card can be used. When you awaken a magical girl, the enabled key of the old card is set to false and that of the new, higher rarity card is set to true.|true|
|customized#|Whether the #th awakening material is set.|false|
|createdAt|The time the card was added|2020/09/14 19:12:49|
|card|The card|{full card object}|

### Charas
The chara (pronounced kyara [ˈkja.ɾa]) most notably contains information about slotting, but also other information that doesn't change as the card evolves. These are found in `data/user/userCharaList.json`, and in `cards.json`.

A chara has the following information:
|Key|Information|Example value from Iroha|
|---|---|---|
|id|The chara's ID|1001|
|name|Name of the character|Iroha Tamaki|
|kana|In JP, represents the reading of the name, but here it's just the same as the name|Iroha Tamaki|
|attributeId|The element of the character|LIGHT|
|attackType|No idea what this does; some characters have 1, others have 2, and yet others have 3.|3|
|initialType|The type of the character|HEAL|
|growthType|If any stats grow faster than others|BALANCE|
|enemyFlg|false|false|
|doubleUnitFlg|Whether the character is a duo unit|false|
|saleItemId|Whether you get chips (PRISMs) or crystals from selling extra copies|PRISM|
|defaultCardId|The ID of the card with the rarity that you receive the magical girl at (e.g. through gacha)|10011|
|defaultCard|The card with the rarity that you receive the magical girl at|{abbreviated card object}|
|evolutionCardId#|The ID of the card you get after # awakenings|10012 // for evolutionCardId1|
|evolutionCard#|The card you get after # awakenings|{abbreviated card object}|
|`xth`MagiaGiftId`y`|The ID of the `y`th material needed to enhance magia of a character for the `x`th time|241 // for firstMagiaGiftId1|
|`xth`MagiaGiftNum`y`|The amount of the `y`th material needed to enhance magia of a character for the `x`th time|2 // for firstMagiaGiftNum1|
|`xth`MagiaGift`y`|The `y`th material needed to enhance magia of a character for the `x`th time|{abbreviated gift object}|
|description|The description that pops up in the loading screen|Iroha came to Kamihama to investigate strange dreams she was having. Kind-hearted, she tends to worry too much about others. She's not up on the latest trends and isn't good with her phone. Usually reserved, she can be a fighter when it matters most.|
|school|The character's school|Kamihama University Affiliated School|
|designer|The designer of the character|aokiume|
|voiceActor|The voice actor of the character|Momo Asakura|
|characterMessageList|A list of messages the character says just before going into their MSS screen|[{charaNo: 1001, messageId: 6, message: Is this what people call...bonds?},...]|

### userCharas
Like userCards, userCharas wrap the information of a chara and add some additional information about how the user edited the character, such as which disk art is used, and how many extra destiny gems they have.

Keys:
|Key|Information|Example value from Iroha|
|---|---|---|
|userId|The user's ID|(UUID)|
|charaId|The chara's ID|1001|
|bondsTotalPt|Total episode points (e.g. max is 64000)|1740|
|userCardId|The ID of the userCard representing the chara that is currently in use (e.g. the highest rarity, when the card has been awoken)|(UUID)|
|lbItemNum|Number of destiny gems|1|
|visualizable|Not sure|true|
|commandVisualType|CHARA (probably used internally by app)|CHARA|
|commandVisualId|The charaId, followed by the live2dId|100100|
|live2dId|ID for which live2d model of the character to show on the homescreen|00|
|createdAt|The time the magical girl was added|2020/09/14 19:12:49|
|chara|The chara|{full chara object}|

## Items and materials

### gifts
These are materials dropped from witches and familiars, including books and orbs but not enhancement gems.

Keys:
|Key|Information|Example value from Forest Book ++|
|---|---|---|
|id|The ID of the gift|233|
|name|The name|Forest Book ++|
|attributeId|Only for books and orbs.|TIMBER|
|rank|The rarity of the item|3|

### items

These are pretty much any expendable in the game that are not gifts. Exception: CC. The CC amount is stored in the gameUser.

|Key|Information|Example value from gacha ticket x10|
|---|---|---|
|itemCode|The item ID|GACHA10_TICKET|
|name|The item name|10x Fate Weave Ticket|
|description|Description of the item|Used to draw a 10x Fate Weave|
|treasureChestColor|GOLD, SILVER, or BRONZE. Similar to rank for gifts.|GOLD|

### presents
These usually describe drops or things you get from missions.

Keys:
|Key|Information|Example value|
|---|---|---|
|presentType|GIFT, ITEM, RICHE, GEM, CARD, PIECE, MAXPIECE...I don't think there are others|ITEM|
|quantity|How much you get|5|
|[some sort of ID]|This will vary by presentType -- items will have itemId, gifts will have giftId, and so on|itemId: "PRESENTED_MONEY"|
|[object name]|This will vary by presentType, and is usually missing the name and description.|item: {item object}|
|displayName|The name to display when you get the thing|Magia Stone|

## Quests

### sections
These describe a collection of battles. In normal tower-like quest chapters (mostly just 2-5, and 10) they represent the menu you get when you click on one of the top-level items after dropping down from the chapter that displays a bunch of quests, but in branch and single raid chapters like 7-9 they usually represent one or two quests per location/branch node.

They are found in data/sectionList.json.

Keys:
|Key|Information|Example value from chapter 2, section 4|
|---|---|---|
|sectionId|Section ID|101204|
|questType|Whether this is a story, character story, challenge, or event quest|MAIN|
|genericId|The chapter ID (only occurs in main and another story sections)|12|
|genericIndex|The index of the section within the chapter|4|
|areaMapId|Not sure|11012|
|imagePath|The ID of the background to display when opening the section (string)|"21132"|
|areaDetailName|This...displays somewhere|Shinsei Ward - River Bank|
|title|Title of the section|In Search of Kaede|
|charaId|ID for the character that's displayed on the side|1001|
|charaName|Name of that character|Iroha Tamaki|
|defaultCardId|Related to that same character, but idk why it's necessary|10011|
|message|What that character says|Could that rumor have come true? We have to find Kaede right away!|
|outline|The text that displays as a summary of everything that happened up until then|Iroha made a plan with Momoko to help Rena and Kaede... ...|
|ap|The amount of AP the quests in this section will spend|6|
|difficulty|The difficulty of the quests in this section|9|
|clearRewardCode|The code of the item dropped when the section is first cleared (doesn't exist for some sections)|ITEM_PRESENTED_MONEY_5|
|clearReward|The object dropped when the section is first cleared|{present object}|
|openEnemyList|The enemies this section unlocks in the enemies archive.|[{enemy object},...]|

### questBattles
These represent actual quests. All the possible ones are found in data/questBattleList.json.

Keys:
|Key|Information|Example value from chapter 2, section 4, battle 4|
|---|---|---|
|questBattleId|The ID of the questBattle -- just the section ID with the index of the battle|1012044|
|sectionID|The section ID|101204|
|sectionIndex|The index of the battle within the section|4|
|questBattleType|HARD for challenge quests, NORMAL otherwise|NORMAL|
|bossFlag|I...think this represents whether the first thing you see is a boss|false|
|npcHelpId|The NPC support IDs (could be empty)|"102,104"|
|npcHelpNameHidden|Whether the name of all NPCs is replaced by ???|false|
|npcHelpNameQuestHidden|No idea, my guess is, whether the NPC's name is replaced by ??? in the quest|false|
|npcHelpDisplayHidden|Whether the portrait of all NPCs is replaced by a generic|false|
|npcHelpSupportHidden|Not sure...|false|
|startStory|the scenario ID to play at the beginning of the quest|101204-5|
|endStory|the scenario ID to play at the end of the quest|101204-7|
|questStory|the scenario ID to play between waves|101204-6|
|storyWaveIndex|the wave before which to play the questStory|1|
|placeId|the ID of the background|"11094"|
|bgm|the name of the bgm file|bgm01_battle01|
|bossBgm|the name of the bgm file to play on boss waves|bgm01_battle01|
|consumeType|The type of AP to spend, not sure what other values it takes but it's different for event quests|NORMAL|
|exp|how much player exp to get from this battle|36|
|cardExp|how much exp to give the magical girls fighting|90|
|baseBondsPt|how many episode points to give, before leader bonuses and such|48|
|riche|how much CC to drop every time|396|
|firstClearRewardCodes|Item dropped only on first clear|ITEM_COMPOSE_ITEM_ALL_1|
|defaultDropItemId|ID of an item that is always dropped|101|
|defaultDropItem|Item that is always dropped|{dropItemId: 101, rewardCode1: RICHE_300}|
|dropItemId`x`|ID of an item that can drop|402|
|dropItem`x`|Item that can drop|{dropItemId: 402, rewardCode1: GIFT_402_1}|
|mission`x`|There are three of these. Quest mission ID.|NOT_DEAD|
|missionMaster`x`|Description of mission|Clear without losing any Magical Girls|
|missionRewardCode|Reward obtained when all three missions are clear|ITEM_PRESENTED_MONEY_3|
|waveEnemyAttributeIdList|elements of enemies that appear|[WATER, TIMBER]|
|parameterMap|Not sure|{}|
|automationPossibleAtFirst|whether you can auto on not clear|false|