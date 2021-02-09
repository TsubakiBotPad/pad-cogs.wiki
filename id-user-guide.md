This guide is about `^id3`!!

Jump to...

* [Differences from ^id1](#differences-from-id1)
* [Example queries](#example-queries)
* [Parts of a query](#parts-of-a-query)
* [Getting help](#getting-help)
* [Available modifiers](#available-modifiers) - this is the part you will want to keep coming back to!

## Differences from ^id1

### Breaking changes
1. You can no longer put "modifiers" attached to the name of the monster without a space. For example, you used to be able to query `ashiva` and get Awoken Shiva; this no longer works, you now need to write `a shiva` with a space. The same thing for like `ny ganesha` etc.
2. The modifier `x` doesn't exist anymore for xmas cards, it's now `xm`. That's because `x` is used for null-main-attribute cards, and we can't have any overlapping modifiers.

**New features**
1. You can now specify **multiple modifiers** like in `^id2`! For example `^id base gh yomi` works! Or `^id l equip shelling ford`
2. We have a TON of new modifiers (if you don't know what this means, see [next section](https://github.com/TsubakiBotPad/pad-cogs/wiki/%5Eid-User-guide))!
    * Types (god, attacker, etc)
    * Awakenings (7c, fua, tpa, taperes, etc)
    * A lot more series than before (dbdc, mystics, etc - though it's not complete yet, we're working on it still)
    * Rarity - based on both the actual card, and the base of the tree (via either 7* or 7*b)
3. You can now NEGATE modifiers! For example `^id bal -god mori` returns Awoken Mori (as opposed to revo, which would be returned by `^id bal mori`)
4. You can do e.g. `^id revo 130` to get revo Hades
5. The lookup is better in a lot of ways, and we've been able to remove a lot of manual configuration
6. You can put `equip`, `assist`, or `eq` at the end of a query instead of before it (all other modifiers must be at the start of a query)

## Example queries
* `^id 7*b red mystic` -> Seina
* `^id 6659 equip` -> Seina equip
* `^id dragonkiller sb equip` -> Seina equip
* `^id g great witch ii` -> Aljae
* `^id ?g sonia` -> Christmas Sonia
* `^id b equip sam iii` -> Uesugi Kenshin equip
* `^id bb 7c vdp kamen` -> Blades
* `^id -rem ilmina` -> D Ilmina
* `^id story haku` -> Story Haku
* `^id gh -chibi urd` -> Revo (not SRevo/Chibi) Gungho Urd
* `^id -vday valentine` -> Mai Valentine & Cyber Harpie Lady (you could also bring this up with `^id mai valentine` if you wanted)
* `^id l relic -dyer` -> Lisheilla ("Oh my god I can't remember her name")
* `^id dk lg pixel` -> Pixel Yang Guifei
* `^id collab -l zeus` -> ???? I bet you have never heard of this card! Go try it out!

## Parts of a query
**With the exception of `equip` and its synonyms, all modifier tokens must come BEFORE all name tokens.**

1. Modifiers (optional) - you can specify 0 or more modifiers. These can include:
    * Attributes - `r` or `rl` or `r/l` etc are supported.
    * Types - `god`, `attacker`, etc are supported
    * Awakenings - `taperes`, `tpa`, etc
    * Rarity - `7*` or `7*b` to refer to the rarity of the card or the rarity of the card's tree's base, respectively
    * Series name or nickname
    * `nonpixel` or `np`
    * Evo types - `base`, `equip`, `revo`, etc
2. The name of the monster (also optional) - if you want, you can specify only modifiers, particularly if one of the modifiers is a series name. But usually you will want to also specify a monster name too. We do some fuzzy matching. The name of a monster could also be an id number.
    * If you specify an id number along with evo type modifiers, the evo type modifiers will still apply.

## Getting help
### idhelp
If you want help with running `^id` queries, one of the best ways is to run the command `^idhelp <monster id number>` and look at the lists of tokens. The tokens are divided into three classes:
* Modifier tokens
* Name tokens
* Manual tokens

Both name tokens and manual tokens fall into the "name of the monster" category, but manual tokens are treated with higher priority. Reading these reports will make you an expert in no time at all!
### idmeaning
Wondering what a modifier token means in the `idhelp` report? Look it up with `^idmeaning`! You'll get its meaning as well as synonyms! For example, here's the report for `oe`:

![image](https://user-images.githubusercontent.com/18037011/107306879-54a31f00-6a4b-11eb-97ee-fc981fc34c93.png)

You can also look up name tokens. It will tell you what monsters have the name. Here's Haku:

![image](https://user-images.githubusercontent.com/18037011/107306974-769ca180-6a4b-11eb-894a-f3937e4dbd98.png)

### tracebackid
If a query doesn't work as expected, you can also traceback your query, with `^tracebackid`. It will show you the breakdown of how your tokens matched into name & modifier categories, and what other matches scored equally, if any. You can then investigate these other matches further with `^idhelp` if you like, for even more `^id` fun!

## Available modifiers
Please note that the rest of the article below this is automatically generated with the command `^exportmodifiers`. If you want to make any edit to it, please [open an issue](https://github.com/TsubakiBotPad/pad-cogs/issues/new) and suggest it to us so that we can edit our code! If you just edit by hand, it **will be overwritten** the next time we generate the section! (Edits to the article *above* this section are welcome!)


Jump to:

* [Types](#types)
* [Evolutions](#evolutions)
* [Misc](#misc)
* [Awakenings](#awakenings)
* [Series](#series)
* [Attributes](#attributes)





### Evolutions

| Meaning            | Tokens                                        |
|--------------------|-----------------------------------------------|
| Base               | `base`                                        |
| Evolved            | `evo`, `evolved`                              |
| Ulimate            | `uvo`, `ult`, `ultimate`, `uevo`              |
| Super Ultimate     | `uuvo`, `uult`, `uultimate`, `uuevo`, `suvo`  |
| Base Transform     | `transformbase`, `transbase`                  |
| Transform          | `transform`, `trans`, `transformed`           |
| Awoken             | `awoken`, `awo`, `a`                          |
| Mega Awoken        | `mega`, `mawoken`, `mawo`, `ma`, `megaawoken` |
| Reincarnated       | `revo`, `reincarnated`, `rv`                  |
| Super Reincarnated | `srevo`, `super`, `sr`, `superreincarnated`   |
| Pixel              | `pixel`, `p`, `dot`, `px`                     |
| Nonpixel           | `nonpixel`, `np`                              |

### Types

| Meaning   | Tokens                     |
|-----------|----------------------------|
| Evolve    | `evolve`                   |
| Balance   | `balanced`, `bal`          |
| Physical  | `physical`, `phys`         |
| Healer    | `healer`                   |
| Dragon    | `dragon`, `dra`            |
| God       | `god`                      |
| Attacker  | `attacker`, `atk`          |
| Devil     | `devil`, `dv`              |
| Machine   | `machine`, `mech`          |
| Awoken    | `awokentype`, `awotype`    |
| Enhance   | `enhance`, `fodder`, `enh` |
| Vendor    | `vendor`, `redeemable`     |

### Misc

| Meaning              | Tokens          |
|----------------------|-----------------|
| Chibi                | `chibi`, `mini` |
| Story                | `story`         |
| Farmable             | `farmable`      |
| REM                  | `rem`           |
| MP                   | `mp`            |
| In JP Server         | `injp`          |
| In NA Server         | `inna`          |
| Only in JP Server    | `jp`            |
| Only in NA Server    | `na`            |
| Metaseries: REGULAR  | `regular`       |
| Metaseries: Event    | `event`         |
| Metaseries: Seasonal | `seasonal`      |
| Metaseries: Collab   | `collab`        |

### Awakenings

| Meaning                 | Tokens                                    |
|-------------------------|-------------------------------------------|
| Enhanced HP             | `hp+`, `hp`                               |
| Enhanced Attack         | `atk+`, `atk`                             |
| Enhanced Recovery       | `rcv+`, `rcv`                             |
| Reduce Fire Damage      | `elresr`, `elres`                         |
| Reduce Water Damage     | `elresb`, `elres`                         |
| Reduce Wood Damage      | `elresg`, `elres`                         |
| Reduce Light Damage     | `elresl`, `elres`                         |
| Reduce Dark Damage      | `elresd`, `elres`                         |
| Auto-Recover            | `autoheal`                                |
| Resistance-Bind         | `unbindable`                              |
| Resistance-Blind        | `resb`                                    |
| Resistance-Jammers      | `resj`                                    |
| Resistance-Poison       | `resp`                                    |
| Enhanced Fire Orbs      | `oer`, `oe`                               |
| Enhanced Water Orbs     | `oeb`, `oe`                               |
| Enhanced Wood Orbs      | `oeg`, `oe`                               |
| Enhanced Light Orbs     | `oel`, `oe`                               |
| Enhanced Dark Orbs      | `oed`, `oe`                               |
| Extended Move Time      | `te`, `finger`                            |
| Recover Bind            | `bindrcv`                                 |
| Skill Boost             | `sb`                                      |
| Enhanced Fire Att.      | `rowr`, `row`                             |
| Enhanced Water Att.     | `rowb`, `row`                             |
| Enhanced Wood Att.      | `rowg`, `row`                             |
| Enhanced Light Att.     | `rowl`, `row`                             |
| Enhanced Dark Att.      | `rowd`, `row`                             |
| Two-Pronged Attack      | `tpa`, `pronged`                          |
| Resistance-Skill Bind   | `sbr`                                     |
| Enhanced Heal Orbs      | `htpa`, `oeh`                             |
| Multi Boost             | `multi`, `mb`                             |
| Dragon Killer           | `dragonkiller`, `dk`, `drk`, `killer`     |
| God Killer              | `godkiller`, `gk`, `gok`, `killer`        |
| Devil Killer            | `devilkiller`, `vk`, `dek`, `killer`      |
| Machine Killer          | `machinekiller`, `mk`, `mak`, `killer`    |
| Balanced Killer         | `balancedkiller`, `bk`, `bak`, `killer`   |
| Attacker Killer         | `attackerkiller`, `ak`, `aak`, `killer`   |
| Physical Killer         | `physicalkiller`, `pk`, `phk`, `killer`   |
| Healer Killer           | `healerkiller`, `hk`, `hek`, `killer`     |
| Evo Killer              | `evokiller`, `evok`, `a2killer`           |
| Awaken Killer           | `awokenkiller`, `awok`, `a2killer`        |
| Enhance Killer          | `enhancekiller`, `enhk`, `a2killer`       |
| Redeemable Killer       | `vendorkiller`, `vendork`, `a2killer`     |
| Enhanced Combos         | `7c`                                      |
| Guard Break             | `gb`                                      |
| Bonus Attack            | `fua`                                     |
| Enhanced Team HP        | `teamhp`, `thp`                           |
| Enhanced Team Recovery  | `teamrcv`, `trcv`                         |
| Damage Void Piercer     | `vdp`                                     |
| Awoken Assist           | `equip`, `assist`, `eq`                   |
| Super Bonus Attack      | `sfua`                                    |
| Skill Charge            | `rainbowhaste`, `skillcharge`, `hasteawo` |
| Resistance-Bind+        | `unbindable`                              |
| Extended Move Time+     | `te+`, `finger+`                          |
| Resistance-Clouds       | `cloudres`, `cloud`                       |
| Resistance-Immobility   | `taperes`, `tape`                         |
| Skill Boost+            | `sb+`                                     |
| 80% or more HP Enhanced | `>80`, `highhp`                           |
| 50% or less HP Enhanced | `<50`, `lowhp`                            |
| [L] Heal Matching       | `elshield`, `elh`, `hel`                  |
| [L] Increased Attack    | `el`                                      |
| Super Enhanced Combos   | `10c`                                     |
| Combo Orbs              | `co`, `corb`                              |
| Skill Voice             | `voice`                                   |
| Dungeon Bonus           | `dgbonus`, `dgboost`                      |
| Reduced HP              | `hp-`                                     |
| Reduced Attack          | `atk-`                                    |
| Reduced Recovery        | `rcv-`                                    |
| Resistance-Blind+       | `resb+`, `b+`                             |
| Resistance-Jammers+     | `resj+`, `j+`                             |
| Resistance-Poison+      | `resp+`, `p+`                             |
| Blessing of Jammers     | `jblessing`, `sfj`, `jsurge`              |
| Blessing of Poison Orbs | `pblessing`, `sfp`, `psurge`              |
| Fire Combo Enhance      | `ccr`, `cc`                               |
| Water Combo Enhance     | `ccb`, `cc`                               |
| Wood Combo Enhance      | `ccg`, `cc`                               |
| Light Combo Enhance     | `ccl`, `cc`                               |
| Dark Combo Enhance      | `ccd`, `cc`                               |

### Series

| Meaning                          | Tokens                                                                                          |
|----------------------------------|-------------------------------------------------------------------------------------------------|
| Starter Dragon                   | `starter`, `starterdra`, `starterdragon`                                                        |
| Ripper Dragon                    | `ripperdragon`, `ripperdra`, `ripper`                                                           |
| Slime                            | `slime`                                                                                         |
| Carbuncle                        | `carbuncle`                                                                                     |
| Goblin                           | `goblin`                                                                                        |
| Ogre                             | `ogre`                                                                                          |
| Knight                           | `knight`                                                                                        |
| Golem                            | `golem`                                                                                         |
| Healer Girl                      | `healergirl`                                                                                    |
| Mystic Knight                    | `mysticknight`, `revoknight`                                                                    |
| Attack Stance                    | `attackstance`                                                                                  |
| Late Bloomer Dragon              | `latebloomerdragon`                                                                             |
| Greco-Roman God                  | `grecoi`, `gr1`, `greco1`, `grecoroman1`, `grecoromani`, `greco-romangod`, `greek1`             |
| Japanese God                     | `japanesei`, `japanese1`, `japanesegod`, `japan1`, `jp1`, `japani`                              |
| Legendary Dragon                 | `legendarydragon`                                                                               |
| Evo Material                     | `evomaterial`                                                                                   |
| Metal Dragon                     | `metaldragon`                                                                                   |
| Poring                           | `poring`                                                                                        |
| Descended                        | `descended`                                                                                     |
| Devil Mob                        | `devilmob`                                                                                      |
| Sky Dragon                       | `skydragon`, `skydra`                                                                           |
| Special Gift                     | `specialgift`                                                                                   |
| Indian God                       | `indian1`, `i1`, `indiangod`, `india1`, `ind1`, `indiani`                                       |
| Chimera                          | `chimera`                                                                                       |
| Taiko no Tatsujin Collab         | `taikonotatsujincollab`, `taiko`                                                                |
| Mech Dragon                      | `mechdra`, `mechdragon`                                                                         |
| Toy Dragon                       | `toydragon`, `toydra`                                                                           |
| Pengdra                          | `pengdra`                                                                                       |
| ECO Collab                       | `eco`, `ecocollab`                                                                              |
| Special PEM                      | `pem`, `specialpem`                                                                             |
| Elemental                        | `elemental`                                                                                     |
| Odin                             | `odin`, `gfe`, `festexclusive`                                                                  |
| Norse God                        | `norsegods`, `norsegod`, `norse`                                                                |
| Rider                            | `rider`                                                                                         |
| Mythical Beast                   | `mythicalbeast`                                                                                 |
| Pink REM                         | `pinkrem`                                                                                       |
| Gunma Collab                     | `gunmacollab`, `gunma`                                                                          |
| Ancient Dragon                   | `ancientdragon`                                                                                 |
| CD Collab                        | `cdcollab`, `crystaldefender`, `cd`                                                             |
| Picture Book Exclusive           | `picturebookexclusive`, `gfe`, `festexclusive`                                                  |
| Egyptian God                     | `egypt1`, `egyptiangod`, `e1`, `egyptian1`                                                      |
| Princess Punt Collab             | `princesspuntcollab`, `princesspunt`, `pp`                                                      |
| Snow Globe Dragon                | `globe`, `snowglobe`, `sg`, `snowglobedragon`                                                   |
| Moltdra                          | `moltdra`                                                                                       |
| Samurai Dragon                   | `samuraidragon`                                                                                 |
| Ninja Mob                        | `ninjamob`, `threekingdom`, `3k`                                                                |
| Sengoku Ninja                    | `sengokuninja`                                                                                  |
| Greco-Roman God II               | `grecoromanii`, `grecoii`, `gr2`, `greco2`, `greco-romangodii`, `greek2`, `grecoroman2`         |
| Fey                              | `fey`                                                                                           |
| Capybara-san Collab              | `capybara-sancollab`, `capybara`                                                                |
| Archangel                        | `aa1`, `angel1`, `archangel`, `archangel1`                                                      |
| Archdemon                        | `demon`, `ad`, `demons`, `archdemon`                                                            |
| Metatron                         | `gfe`, `festexclusive`, `metatron`                                                              |
| Gungho Collab                    | `gunghocollab`, `gungho`, `gh`, `gung-ho`                                                       |
| Shinra Bansho Collab             | `shinrabansho`, `shinra`, `shinrabanshocollab`                                                  |
| Japanese Myth                    | `japanesemyth`                                                                                  |
| CoroCoro Monster                 | `corocoromonster`                                                                               |
| Evangelion Collab                | `evangelioncollab`, `eva`, `evangelion`                                                         |
| Clash of Clans Dungeon           | `clashofclans`, `clashofclansdungeon`, `coc`                                                    |
| Stone Dragon                     | `stonedragon`                                                                                   |
| Chinese God                      | `chinesegod`, `chinese`, `celestials`, `5e`, `china`, `celestial`, `5elements`                  |
| GROOVE COASTER Collab            | `gc`, `groovecoaster`, `groovecoastercollab`                                                    |
| Mystic Dragon                    | `mysticdragon`                                                                                  |
| Greco-Roman Myth                 | `greco-romanmyth`                                                                               |
| Awoken Material                  | `awokenmaterial`                                                                                |
| Japanese God II                  | `japanese2`, `jp2`, `japaneseii`, `japanesegodii`, `japanii`, `japan2`                          |
| Ragnarok Odyssey Ace Collab      | `roace`, `ragnarokodysseyacecollab`                                                             |
| Takaoka City Collab              | `takaoka`, `takaokacitycollab`                                                                  |
| DDQ Collab                       | `ddqcollab`, `dbq`                                                                              |
| Monster Hunter 4G Collab         | `monsterhunter4gcollab`                                                                         |
| Chaser                           | `chaser`                                                                                        |
| Sonia                            | `gfe`, `sonia`, `festexclusive`                                                                 |
| Batman Collab                    | `batmancollab`                                                                                  |
| Baskin-Robbins Collab            | `31icecream`, `baskin-robbinscollab`, `icecream`, `baskin`, `baskinrobbins`                     |
| Angry Birds Collab               | `angrybirdscollab`, `angrybirds`, `ab`                                                          |
| Puzzle & Dragons Z Collab        | `padzdra`, `padz`, `puzzle&dragonszcollab`                                                      |
| Pirate Dragon                    | `piratedragon`                                                                                  |
| Pirates                          | `pirates`                                                                                       |
| HUNTER×HUNTER Collab             | `hxh`, `hunterxhunter`, `hunter×huntercollab`                                                   |
| Misc Skill Up Monsters           | `miscskillupmonsters`                                                                           |
| Heroic God                       | `hero`, `herogods`, `heroes`, `heroicgod`                                                       |
| Fruit Dragon                     | `fruit`, `fruitdra`, `fruitdragon`                                                              |
| Hello Kitty Collab               | `hellokittycollab`, `hk`, `kitty`, `hellokitty`                                                 |
| Flower Dragon                    | `flowerdragon`                                                                                  |
| Three Kingdoms                   | `3kingdom1`, `threekingdoms`, `threekingdom1`, `3k1`                                            |
| Fest Three Kingdoms              | `festthreekingdoms`, `gfe`, `festexclusive`                                                     |
| PAD Battle Tournament Collab     | `padbattletournamentcollab`                                                                     |
| Ragnarok Online Collab           | `ragnarokonlinecollab`                                                                          |
| BEAMS Collab                     | `beamscollab`                                                                                   |
| Miscellaneous                    | `miscellaneous`                                                                                 |
| Indian God II                    | `indian2`, `i2`, `india2`, `ind2`, `indiangodii`, `indianii`                                    |
| Ex GodFest                       | `exgodfest`, `exgfe`                                                                            |
| Dragon Rider Girl                | `dragonridergirl`                                                                               |
| Dragon Ball Collab               | `dbz`, `dragonballcollab`                                                                       |
| Fairy Tale                       | `fairytale`                                                                                     |
| Saint Seiya Collab               | `seiya`, `saintseiyacollab`                                                                     |
| Bikkuriman Collab                | `bikkuriman`, `bikkurimancollab`                                                                |
| Dragon Swordman                  | `dragonswordman`                                                                                |
| PAD Island                       | `padisland`, `summer`, `beach`, `island`                                                        |
| Skill Level Up                   | `skilllevelup`                                                                                  |
| Kali                             | `kali`, `gfe`, `festexclusive`                                                                  |
| Insect Dragon                    | `insectdragon`                                                                                  |
| Magician                         | `magician`                                                                                      |
| Armor Knight                     | `armorknight`                                                                                   |
| Egyptian God II                  | `egypt2`, `egyptian2`, `egyptiangodii`, `e2`                                                    |
| Norn                             | `norn`, `gfe`, `festexclusive`                                                                  |
| Justice League                   | `justiceleague`, `dcuniverse`, `dc`, `jl`                                                       |
| Fist of the North Star           | `fist`, `fistofthenorthstar`, `fotns`                                                           |
| Redeemable                       | `redeemable`                                                                                    |
| Three Kindoms Tenka Trigger      | `threekindomstenkatrigger`                                                                      |
| Grimoire                         | `grimoire`                                                                                      |
| Bowl Dragon                      | `bowldragon`                                                                                    |
| Christmas                        | `christmas`, `xm`, `xmas`                                                                       |
| Christmas REM (2014)             | `xmas`, `christmasrem(2014)`                                                                    |
| Angel II                         | `aa2`, `angel2`, `archangel2`, `angels2`, `angelii`                                             |
| Weapons/Braves                   | `weapon`, `weapons/braves`                                                                      |
| Monster Point                    | `monsterpoint`, `mp`, `mpdra`                                                                   |
| Chibi Collection                 | `chibicollection`, `chibi`, `small`                                                             |
| Contract Dragonbound             | `gfe`, `contractdragonbound`, `festexclusive`                                                   |
| Phantom Demon                    | `gfe`, `festexclusive`, `phantomdemon`                                                          |
| Cat Dragon                       | `catdragon`                                                                                     |
| PAD Academy                      | `aca`, `acad`, `academy`, `school`, `padacademy`, `gakuen`                                      |
| Final Fantasy Collab             | `finalfantasycollab`, `ff`, `finalfantasy`                                                      |
| GungHo Collab Pal Egg            | `gungho`, `gunghocollabpalegg`, `gh`, `ghpem`                                                   |
| Ghost in the Shell Collab        | `ghostintheshellcollab`                                                                         |
| Dimension Dragon Caller          | `gfe`, `festexclusive`, `dimensiondragoncaller`                                                 |
| Duel Masters Collab              | `duelmasterscollab`, `duelmaster`                                                               |
| Cyber Dragon                     | `cyber`, `cyberdra`, `cyberdragon`                                                              |
| Cyber Beast                      | `cyber`, `cyberbeast`                                                                           |
| Latent Awoken                    | `latent`, `latentawoken`                                                                        |
| Samurai God                      | `samuraigodsi`, `sam1`, `samurai`, `sengoku1`, `samurai1`, `samuraigod`, `sami`                 |
| Marionette                       | `puppet`, `marionette`                                                                          |
| Armor Dragon                     | `armordragon`                                                                                   |
| Attack on Titan                  | `aot`, `attackontitan`                                                                          |
| Halloween                        | `h`, `hw`, `halloween`                                                                          |
| Constellation God                | `stargod1`, `constellation1`, `constellation`, `mech1`, `constellationgod`, `cons1`             |
| Ninja Hattori Collab             | `ninjahattoricollab`, `ninja-hattori`                                                           |
| Dog Dragon                       | `dogdragon`                                                                                     |
| Sunday All Stars Collab          | `allstars`, `sundayallstarscollab`, `allstar`                                                   |
| New Years                        | `newyears`, `ny`                                                                                |
| Constellation God II             | `constellationgodii`, `constellation2`, `stargod2`, `cons2`, `mech2`                            |
| Steel Star God                   | `steelstargod`, `gfe`, `festexclusive`                                                          |
| Prehistoric Dragon               | `prehistoricdragon`                                                                             |
| Crows x Worst Collab             | `crows`, `worst`, `crowsxworstcollab`                                                           |
| Fenrir                           | `fenrir`, `gfe`, `festexclusive`                                                                |
| Iron Star Dragon                 | `ironstardragon`                                                                                |
| Gemstone Princess                | `gemstone`, `gemstoneprincess`                                                                  |
| BLEACH Collab                    | `bleachcollab`, `bleach`                                                                        |
| Sherias                          | `sherias`, `gfe`, `festexclusive`                                                               |
| Mechdragon God                   | `mechdragongod`, `gfe`, `festexclusive`                                                         |
| Contract Dragon                  | `contractdragon`                                                                                |
| Legendary Hero                   | `legendaryhero`, `hero`                                                                         |
| PAD Cross Collab                 | `padcrosscollab`                                                                                |
| June Bride                       | `wedding`, `bride`, `junebride`                                                                 |
| Ace Attorney 6 Collab            | `aceattorney`, `aceattorney6collab`                                                             |
| Demon Lord                       | `gfe`, `demonlord`, `festexclusive`                                                             |
| Dimension Dragon                 | `dimensiondragon`                                                                               |
| Rurouni Kenshin Collab           | `rurounikenshincollab`, `kenshin`                                                               |
| Pepper Collab                    | `peppercollab`                                                                                  |
| Kinnikuman Collab                | `kinnikumancollab`, `kinnikuman`, `muscle`                                                      |
| PAD Radar                        | `padradar`, `radar`, `padr`                                                                     |
| Monster Exchange                 | `monsterexchange`, `exchange`                                                                   |
| Wisdom Kings                     | `wisdom`, `wisdomgod`, `wisegod`, `wisdomkings`                                                 |
| Guardian Dragon                  | `guardiandragon`                                                                                |
| GodFest Exclusive                | `gfe`, `festexclusive`, `godfestexclusive`                                                      |
| Fes Heroine                      | `fesheroine`, `heroine`                                                                         |
| Nightmare Street                 | `nightmarestreet`, `heroine`                                                                    |
| Three Kingdoms II                | `threekingdomsii`, `threekingdom2`, `3kingdom2`, `3k2`                                          |
| Japanese Storm God               | `japanesestormgod`, `gfe`, `festexclusive`                                                      |
| Wisedragon                       | `wisedragon`, `wisedra`                                                                         |
| Weapons/Braves II                | `weapons/bravesii`, `weapon`                                                                    |
| Japanese Genesis God             | `japanesegenesisgod`, `gfe`, `festexclusive`                                                    |
| Magazine All Stars Collab        | `magazineallstarscollab`, `allstars`, `allstar`, `magazine`                                     |
| Lovecraft                        | `greatoldone`, `lovecraftian`, `cthulhumythos`, `lovecraft`                                     |
| Monster Hunter Collab            | `monsterhuntercollab`, `monsterhunter`, `mh`, `monhun`                                          |
| Samurai God II                   | `sam2`, `samuraigods2`, `samurai2`, `sengoku2`, `samuraigodsii`, `samuraigodii`                 |
| Orb Dragon                       | `orbdragon`                                                                                     |
| Greco-Roman God III              | `grecoromaniii`, `grecoiii`, `greco3`, `greek3`, `gr3`, `grecoroman3`, `greco-romangodiii`      |
| Warchief Dragon                  | `warchiefdragon`                                                                                |
| Awoken Assist                    | `awokenassist`                                                                                  |
| Dragonbound & Dragoncaller       | `dragonbound&dragoncaller`, `dbdc`                                                              |
| Fullmetal Alchemist Collab       | `fullmetalalchemist`, `fullmetalalchemistcollab`, `fma`, `fullmetal`                            |
| Irish Morrigan                   | `irishmorrigan`, `gfe`, `festexclusive`                                                         |
| KOF Collab                       | `kingoffighters`, `kofcollab`, `kof`                                                            |
| Celtic God                       | `celtic`, `celticgod`                                                                           |
| Valentine's Day                  | `valentines`, `vday`, `valentine`, `valentine'sday`, `v`                                        |
| Coloring Book                    | `coloringbook`, `coloring`, `contest`                                                           |
| Yu Yu Hakusho Collab             | `yuyuhakusho`, `yyh`, `yuyuhakushocollab`                                                       |
| Mesopotamian Gods                | `mesopotamian`, `mesopotamia`, `meso`, `mesopotamiangods`, `mesogods`                           |
| Persona Collab                   | `personacollab`, `persona`                                                                      |
| Great Witch I                    | `greatwitchi`, `gfe`, `festexclusive`                                                           |
| Evolve Gem                       | `evolvegem`, `evogem`, `gem`                                                                    |
| Magic: The Gathering Collab      | `magic`, `mtg`, `magic:thegatheringcollab`, `magicthegathering`                                 |
| Companion Dragon                 | `companiondragon`                                                                               |
| Power Pros Collab                | `baseball`, `powerproscollab`, `powerpro`                                                       |
| Gungho Collab 2                  | `gungho`, `gunghocollab2`, `gh`                                                                 |
| Gintama                          | `gintama`                                                                                       |
| PAD Appreciation Exchange        | `festexclusive`, `gfe`, `sgfe`, `padappreciationexchange`                                       |
| Samurai God III                  | `sengoku3`, `samuraigodiii`, `samuraiiii`, `sam3`, `samurai3`, `samuraigodsiii`, `samuraigods3` |
| Sword Art Online                 | `swordart`, `swordartonline`, `sao`                                                             |
| Kamen Rider                      | `kamen`, `kamenrider`                                                                           |
| Yokai Watch                      | `yokaiwatch`, `yokai`                                                                           |
| Fate/stay night Heaven's Feel    | `fate/staynightheaven'sfeel`, `fate`, `fsn`                                                     |
| Street Fighter V: Arcade Edition | `sf`, `sfv`, `streetfighter`, `streetfighterv:arcadeedition`                                    |
| Special Descended                | `specialdescended`                                                                              |
| Dracoblades                      | `dracoblades`, `gfe`, `festexclusive`                                                           |
| Spring Fest Exchange             | `springfestexchange`, `gfe`, `sgfe`, `festexclusive`                                            |
| McDonalds Collab                 | `mcdonalds`, `mcd`, `mcdonaldscollab`                                                           |
| Shaman King Collab               | `shamanking`, `shaman`, `sk`, `shamankingcollab`                                                |
| Draconic Orchestra               | `do`, `orch`, `draconicorchestra`, `draconic`, `orchestra`                                      |
| Shonen Champion                  | `shonen`, `shonenchampion`                                                                      |
| Story Mode                       | `story`, `storymode`                                                                            |
| Samurai Shodown                  | `samsho`, `samuraishodown`                                                                      |
| Descended Loot                   | `descendedloot`                                                                                 |
| PAD Appreciation 2019 Exchange   | `gfe`, `sgfe`, `festexclusive`, `padappreciation2019exchange`                                   |
| Fujimi Fantasia Collab           | `slayers`, `fujimi`, `fujimifantasiacollab`                                                     |
| Shinkalion                       | `shinkalion`, `train`, `shinka`                                                                 |
| Yu-Gi-Oh! Duel Monsters Collab   | `yugioh`, `yu-gi-oh!duelmonsterscollab`, `ygo`                                                  |
| Great Witch II                   | `greatwitchii`, `gfe`, `festexclusive`                                                          |
| Deadly Sin Dragons & Key Heroes  | `sdkh`, `keys`, `sindra`, `sins`, `deadlysindragons&keyheroes`                                  |
| Design Contest Monsters          | `designcontestmonsters`                                                                         |
| Mystics & Spectres               | `spectre`, `mystics&spectres`, `mystic`, `mystics`, `spectres`, `shikigami`                     |
| Sprint Forward Exchange          | `gfe`, `sgfe`, `festexclusive`, `sprintforwardexchange`                                         |
| Tales of Artifact Dragons        | `tales`, `talesofartifactdragons`, `artifact`, `relic`, `sacredrelic`                           |
| Mickey Mouse & Friends           | `disney`, `mickeymouse&friends`, `mickey`                                                       |
| Arena Invade Equip Material      | `arenainvadeequipmaterial`                                                                      |
| Devil May Cry                    | `dmc`, `devilmaycry`                                                                            |
| My Hero Academia                 | `myheroacademia`, `mha`                                                                         |
| PAD W                            | `padw`                                                                                          |
| Kings & Queens                   | `gfe`, `kings&queens`, `festexclusive`                                                          |
| Demon Slayer                     | `kny`, `demonslayer`, `kimetsu`, `kimetsunoyaiba`, `slayer`                                     |
| Monogatari                       | `monogatari`                                                                                    |
| Ninjala                          | `ninjala`                                                                                       |
| Voltron Collab                   | `voltron`, `voltroncollab`                                                                      |
| Power Rangers                    | `powerrangers`, `ranger`, `pr`                                                                  |
| Super GodFest Exclusive          | `gfe`                                                                                           |### Attributes

| Meaning     | Tokens                                                                                                                                                              |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Fire        | `r`, `red`, `fire`                                                                                                                                                  |
| Water       | `b`, `blue`, `water`                                                                                                                                                |
| Wood        | `g`, `green`, `wood`                                                                                                                                                |
| Light       | `l`, `light`, `yellow`                                                                                                                                              |
| Dark        | `d`, `dark`, `purple`                                                                                                                                               |
| None        | `nil`, `x`, `none`, `null`, `white`                                                                                                                                 |
| Sub Fire    | `?r`, `?red`, `?fire`                                                                                                                                               |
| Sub Water   | `?b`, `?blue`, `?water`                                                                                                                                             |
| Sub Wood    | `?g`, `?green`, `?wood`                                                                                                                                             |
| Sub Light   | `?l`, `?light`, `?yellow`                                                                                                                                           |
| Sub Dark    | `?d`, `?dark`, `?purple`                                                                                                                                            |
| Sub None    | `?nil`, `?x`, `?none`, `?null`                                                                                                                                      |
| Fire/Fire   | `rr`, `r/r`, `red/red`, `red/fire`, `fire/red`, `fire/fire`                                                                                                         |
| Fire/Water  | `rb`, `r/b`, `red/blue`, `red/water`, `fire/blue`, `fire/water`                                                                                                     |
| Fire/Wood   | `rg`, `r/g`, `red/green`, `red/wood`, `fire/green`, `fire/wood`                                                                                                     |
| Fire/Light  | `rl`, `r/l`, `red/light`, `red/yellow`, `fire/light`, `fire/yellow`                                                                                                 |
| Fire/Dark   | `rd`, `r/d`, `red/dark`, `red/purple`, `fire/dark`, `fire/purple`                                                                                                   |
| Fire/None   | `rx`, `r/x`, `red/nil`, `red/none`, `red/null`, `fire/nil`, `fire/none`, `fire/null`                                                                                |
| Water/Fire  | `br`, `b/r`, `blue/red`, `blue/fire`, `water/red`, `water/fire`                                                                                                     |
| Water/Water | `bb`, `b/b`, `blue/blue`, `blue/water`, `water/blue`, `water/water`                                                                                                 |
| Water/Wood  | `bg`, `b/g`, `blue/green`, `blue/wood`, `water/green`, `water/wood`                                                                                                 |
| Water/Light | `bl`, `b/l`, `blue/light`, `blue/yellow`, `water/light`, `water/yellow`                                                                                             |
| Water/Dark  | `bd`, `b/d`, `blue/dark`, `blue/purple`, `water/dark`, `water/purple`                                                                                               |
| Water/None  | `bx`, `b/x`, `blue/nil`, `blue/none`, `blue/null`, `water/nil`, `water/none`, `water/null`                                                                          |
| Wood/Fire   | `gr`, `g/r`, `green/red`, `green/fire`, `wood/red`, `wood/fire`                                                                                                     |
| Wood/Water  | `gb`, `g/b`, `green/blue`, `green/water`, `wood/blue`, `wood/water`                                                                                                 |
| Wood/Wood   | `gg`, `g/g`, `green/green`, `green/wood`, `wood/green`, `wood/wood`                                                                                                 |
| Wood/Light  | `gl`, `g/l`, `green/light`, `green/yellow`, `wood/light`, `wood/yellow`                                                                                             |
| Wood/Dark   | `gd`, `g/d`, `green/dark`, `green/purple`, `wood/dark`, `wood/purple`                                                                                               |
| Wood/None   | `gx`, `g/x`, `green/nil`, `green/none`, `green/null`, `wood/nil`, `wood/none`, `wood/null`                                                                          |
| Light/Fire  | `lr`, `l/r`, `light/red`, `light/fire`, `yellow/red`, `yellow/fire`                                                                                                 |
| Light/Water | `lb`, `l/b`, `light/blue`, `light/water`, `yellow/blue`, `yellow/water`                                                                                             |
| Light/Wood  | `lg`, `l/g`, `light/green`, `light/wood`, `yellow/green`, `yellow/wood`                                                                                             |
| Light/Light | `ll`, `l/l`, `light/light`, `light/yellow`, `yellow/light`, `yellow/yellow`                                                                                         |
| Light/Dark  | `ld`, `l/d`, `light/dark`, `light/purple`, `yellow/dark`, `yellow/purple`                                                                                           |
| Light/None  | `lx`, `l/x`, `light/nil`, `light/none`, `light/null`, `yellow/nil`, `yellow/none`, `yellow/null`                                                                    |
| Dark/Fire   | `dr`, `d/r`, `dark/red`, `dark/fire`, `purple/red`, `purple/fire`                                                                                                   |
| Dark/Water  | `db`, `d/b`, `dark/blue`, `dark/water`, `purple/blue`, `purple/water`                                                                                               |
| Dark/Wood   | `dg`, `d/g`, `dark/green`, `dark/wood`, `purple/green`, `purple/wood`                                                                                               |
| Dark/Light  | `dl`, `d/l`, `dark/light`, `dark/yellow`, `purple/light`, `purple/yellow`                                                                                           |
| Dark/Dark   | `dd`, `d/d`, `dark/dark`, `dark/purple`, `purple/dark`, `purple/purple`                                                                                             |
| Dark/None   | `dx`, `d/x`, `dark/nil`, `dark/none`, `dark/null`, `purple/nil`, `purple/none`, `purple/null`                                                                       |
| None/Fire   | `nil/red`, `nil/fire`, `xr`, `x/r`, `none/red`, `none/fire`, `null/red`, `null/fire`, `white/red`, `white/fire`                                                     |
| None/Water  | `nil/blue`, `nil/water`, `xb`, `x/b`, `none/blue`, `none/water`, `null/blue`, `null/water`, `white/blue`, `white/water`                                             |
| None/Wood   | `nil/green`, `nil/wood`, `xg`, `x/g`, `none/green`, `none/wood`, `null/green`, `null/wood`, `white/green`, `white/wood`                                             |
| None/Light  | `nil/light`, `nil/yellow`, `xl`, `x/l`, `none/light`, `none/yellow`, `null/light`, `null/yellow`, `white/light`, `white/yellow`                                     |
| None/Dark   | `nil/dark`, `nil/purple`, `xd`, `x/d`, `none/dark`, `none/purple`, `null/dark`, `null/purple`, `white/dark`, `white/purple`                                         |
| None/None   | `nil/nil`, `nil/none`, `nil/null`, `xx`, `x/x`, `none/nil`, `none/none`, `none/null`, `null/nil`, `null/none`, `null/null`, `white/nil`, `white/none`, `white/null` |