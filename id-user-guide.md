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

| Meaning   | Tokens                       |
|-----------|------------------------------|
| Evolve    | `evolve`                     |
| Balanced  | `balanced`, `bal`, `balance` |
| Physical  | `physical`, `phys`           |
| Healer    | `healer`                     |
| Dragon    | `dragon`, `dra`              |
| God       | `god`                        |
| Attacker  | `attacker`, `atk`            |
| Devil     | `devil`, `dv`                |
| Machine   | `machine`, `mech`            |
| Awoken    | `awokentype`, `awotype`      |
| Enhance   | `enhance`, `fodder`, `enh`   |
| Vendor    | `vendor`, `redeemable`       |

### Misc

| Meaning                     | Tokens                  |
|-----------------------------|-------------------------|
| Chibi                       | `chibi`, `mini`         |
| Story                       | `story`                 |
| Farmable                    | `farmable`              |
| Tradeable                   | `tradeable`, `tradable` |
| REM                         | `rem`                   |
| MP                          | `mp`                    |
| In JP Server                | `injp`                  |
| In NA Server                | `inna`                  |
| Only in JP Server           | `jp`                    |
| Only in NA Server           | `na`                    |
| Metaseries: REGULAR         | `regular`               |
| Metaseries: Event           | `event`                 |
| Metaseries: Seasonal        | `seasonal`              |
| Metaseries: Collab          | `collab`                |
| Newest monster in series    | `new`                   |
| Grants an orb skin          | `orbskin`               |
| Animated monster            | `animated`              |
| Exchangable for vendor mats | `medal`, `shop`         |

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
| Resistance-Bind         | `unbindable`, `bindres`                   |
| Resistance-Blind        | `resb`                                    |
| Resistance-Jammers      | `resj`                                    |
| Resistance-Poison       | `resp`                                    |
| Enhanced Fire Orbs      | `oer`, `oe`                               |
| Enhanced Water Orbs     | `oeb`, `oe`                               |
| Enhanced Wood Orbs      | `oeg`, `oe`                               |
| Enhanced Light Orbs     | `oel`, `oe`                               |
| Enhanced Dark Orbs      | `oed`, `oe`                               |
| Extended Move Time      | `te`, `finger`                            |
| Recover Bind            | `bindrcv`, `bindclear`, `rowclear`        |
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
| Resistance-Bind+        | `unbindable`, `bindres`                   |
| Extended Move Time+     | `te+`, `te`, `finger+`, `finger`          |
| Resistance-Clouds       | `cloudres`, `cloud`                       |
| Resistance-Immobility   | `taperes`, `tape`                         |
| Skill Boost+            | `sb+`, `sb`                               |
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
| Cross Attack            | `crossattack`, `crossblind`               |

### Series

| Meaning                           | Tokens                                                                                          |
|-----------------------------------|-------------------------------------------------------------------------------------------------|
| PAD Radar                         | `padradar`, `radar`, `padr`                                                                     |
| Shaman King Collab                | `shamanking`, `shaman`, `sk`, `shamankingcollab`                                                |
| Monster Hunter 4G Collab          | `monsterhunter4gcollab`                                                                         |
| Misc Skill Up Monsters            | `miscskillupmonsters`                                                                           |
| Japanese God II                   | `japanesegodii`, `jp2`, `japaneseii`, `japanese2`, `japanii`, `japan2`                          |
| Monster Exchange                  | `exchange`, `monsterexchange`                                                                   |
| Flower Dragon                     | `flowerdragon`                                                                                  |
| DDQ Collab                        | `dbq`, `ddqcollab`                                                                              |
| Resist Latent Tamadra             | `resistlatenttamadra`                                                                           |
| Pepper Collab                     | `peppercollab`                                                                                  |
| Indian God                        | `indian1`, `indiangod`, `india1`, `i1`, `indiani`, `ind1`                                       |
| BLEACH Collab                     | `bleachcollab`, `bleach`                                                                        |
| Mythical Beast                    | `mythicalbeast`                                                                                 |
| Yokai Watch                       | `yokaiwatch`, `yokai`                                                                           |
| Kinnikuman Collab                 | `kinnikumancollab`, `muscle`, `kinnikuman`                                                      |
| KOF Collab                        | `kofcollab`, `kof`, `kingoffighters`                                                            |
| Greco-Roman God                   | `grecoi`, `greek1`, `greco1`, `gr1`, `grecoromani`, `greco-romangod`, `grecoroman1`             |
| Late Bloomer Dragon               | `latebloomerdragon`                                                                             |
| Chinese God                       | `celestial`, `china`, `celestials`, `chinese`, `chinesegod`, `5e`, `5elements`                  |
| PAD Academy                       | `padacademy`, `academy`, `school`, `gakuen`, `aca`, `acad`                                      |
| Evo Material                      | `evomaterial`                                                                                   |
| PAD Island                        | `island`, `padisland`, `beach`, `summer`                                                        |
| Descended                         | `descended`                                                                                     |
| Special Gift                      | `specialgift`                                                                                   |
| GROOVE COASTER Collab             | `groovecoaster`, `groovecoastercollab`, `gc`                                                    |
| Heroic God                        | `heroes`, `herogods`, `hero`, `heroicgod`                                                       |
| Hello Kitty Collab                | `hellokitty`, `hellokittycollab`, `hk`, `kitty`                                                 |
| Power Pros Collab                 | `baseball`, `powerproscollab`, `powerpro`                                                       |
| Three Kingdoms                    | `threekingdom1`, `threekingdoms`, `3kingdom1`, `3k1`                                            |
| Gungho Collab 2                   | `gh`, `gungho`, `gunghocollab2`                                                                 |
| Final Fantasy Collab              | `finalfantasy`, `ff`, `finalfantasycollab`                                                      |
| Duel Masters Collab               | `duelmaster`, `duelmasterscollab`                                                               |
| Metal Dragon                      | `metaldragon`                                                                                   |
| Attack Stance                     | `attackstance`                                                                                  |
| Ragnarok Odyssey Ace Collab       | `roace`, `ragnarokodysseyacecollab`                                                             |
| Saint Seiya Collab                | `saintseiyacollab`, `seiya`                                                                     |
| Contract Dragonbound              | `contractdragonbound`, `gfe`, `festexclusive`                                                   |
| Chimera                           | `chimera`                                                                                       |
| Redeemable                        | `redeemable`                                                                                    |
| Poring                            | `poring`                                                                                        |
| Magician                          | `magician`                                                                                      |
| Chaser                            | `chaser`                                                                                        |
| Mystic Knight                     | `revoknight`, `mysticknight`, `knight`                                                          |
| Dimension Dragon Caller           | `dimensiondragoncaller`, `gfe`, `festexclusive`                                                 |
| Bikkuriman Collab                 | `bikkurimancollab`, `bikkuriman`                                                                |
| Phantom Demon                     | `phantomdemon`, `gfe`, `festexclusive`                                                          |
| Puzzle & Dragons Z Collab         | `puzzle&dragonszcollab`, `padz`, `padzdra`                                                      |
| Demon Slayer                      | `demonslayer`, `slayer`, `kny`, `kimetsunoyaiba`, `kimetsu`                                     |
| June Bride                        | `bride`, `junebride`, `wedding`                                                                 |
| Baskin-Robbins Collab             | `baskin`, `31icecream`, `icecream`, `baskin-robbinscollab`, `baskinrobbins`                     |
| Norse God                         | `norse`, `norsegods`, `norsegod`                                                                |
| Clash of Clans Dungeon            | `coc`, `clashofclansdungeon`, `clashofclans`                                                    |
| Mickey Mouse & Friends            | `disney`, `mickeymouse&friends`, `mickey`                                                       |
| Kamen Rider                       | `kamenrider`, `kamen`                                                                           |
| Grimoire                          | `grimoire`                                                                                      |
| Toy Dragon                        | `toydragon`, `toydra`                                                                           |
| Fist of the North Star            | `fist`, `fistofthenorthstar`, `fotns`                                                           |
| Stone Dragon                      | `stonedragon`                                                                                   |
| Egyptian God                      | `egyptian1`, `egyptiangod`, `egypt1`, `e1`                                                      |
| Rurouni Kenshin Collab            | `rurounikenshincollab`, `kenshin`                                                               |
| Fullmetal Alchemist Collab        | `fullmetal`, `fullmetalalchemist`, `fullmetalalchemistcollab`, `fma`                            |
| HUNTER×HUNTER Collab              | `hunter×huntercollab`, `hxh`, `hunterxhunter`                                                   |
| Draconic Orchestra                | `draconicorchestra`, `orch`, `orchestra`, `draconic`, `do`                                      |
| Evolve Gem                        | `evogem`, `evolvegem`, `gem`                                                                    |
| Samurai God III                   | `samuraiiii`, `samuraigodiii`, `sengoku3`, `sam3`, `samurai3`, `samuraigodsiii`, `samuraigods3` |
| Golem                             | `golem`                                                                                         |
| PAD Battle Tournament Collab      | `padbattletournamentcollab`                                                                     |
| Cyber Dragon                      | `cyber`, `cyberdragon`, `cyberdra`                                                              |
| Starter Dragon                    | `starterdragon`, `starterdra`, `starter`                                                        |
| Arena Invade Equip Material       | `arenainvadeequipmaterial`                                                                      |
| Angel II                          | `angels2`, `angel2`, `aa2`, `archangel2`, `angelii`                                             |
| Kings & Queens                    | `kings&queens`, `gfe`, `festexclusive`                                                          |
| CD Collab                         | `cdcollab`, `cd`, `crystaldefender`                                                             |
| Sword Art Online                  | `swordart`, `swordartonline`, `sao`                                                             |
| Constellation God II              | `mech2`, `cons2`, `stargod2`, `constellationgodii`, `constellation2`                            |
| Pink REM                          | `pinkrem`                                                                                       |
| Samurai God                       | `sami`, `samuraigodsi`, `sam1`, `samurai1`, `samurai`, `sengoku1`, `samuraigod`                 |
| Shinra Bansho Collab              | `shinra`, `shinrabansho`, `shinrabanshocollab`                                                  |
| Dragon Ball Collab                | `dragonballcollab`, `dbz`                                                                       |
| Indian God II                     | `indiangodii`, `ind2`, `indianii`, `indian2`, `india2`, `i2`                                    |
| Dragon Swordman                   | `dragonswordman`                                                                                |
| Snow Globe Dragon                 | `globe`, `snowglobedragon`, `snowglobe`, `sg`                                                   |
| GungHo Collab Pal Egg             | `gh`, `gunghocollabpalegg`, `ghpem`, `gungho`                                                   |
| Chibi Collection                  | `chibicollection`, `chibi`, `small`                                                             |
| Gungho Collab                     | `gung-ho`, `ghcollab`, `gungho`, `gunghocollab`, `gh`                                           |
| Fruit Dragon                      | `fruitdragon`, `fruitdra`, `fruit`                                                              |
| PAD Cross Collab                  | `padcrosscollab`                                                                                |
| Pirates                           | `pirates`                                                                                       |
| Batman Collab                     | `batmancollab`                                                                                  |
| Three Kindoms Tenka Trigger       | `threekindomstenkatrigger`                                                                      |
| ECO Collab                        | `eco`, `ecocollab`                                                                              |
| Carbuncle                         | `carbuncle`                                                                                     |
| Halloween                         | `hw`, `halloween`, `h`                                                                          |
| Goblin                            | `goblin`                                                                                        |
| Japanese Genesis God              | `japanesegenesisgod`, `gfe`, `festexclusive`                                                    |
| Magazine All Stars Collab         | `allstar`, `magazineallstarscollab`, `allstars`, `magazine`                                     |
| Healer Girl                       | `healergirl`                                                                                    |
| Angry Birds Collab                | `ab`, `angrybirdscollab`, `angrybirds`                                                          |
| McDonalds Collab                  | `mcdonalds`, `mcd`, `mcdonaldscollab`                                                           |
| Fairy Tale                        | `fairytale`                                                                                     |
| Japanese God                      | `japanese1`, `japan1`, `japani`, `japanesei`, `jp1`, `japanesegod`                              |
| Number Dragons                    | `numberdragons`                                                                                 |
| Evangelion Collab                 | `evangelioncollab`, `eva`, `evangelion`                                                         |
| Monster Point                     | `mp`, `monsterpoint`, `mpdra`                                                                   |
| Ninja Mob                         | `threekingdom`, `3k`, `ninjamob`                                                                |
| Fes Heroine                       | `heroine`, `fesheroine`                                                                         |
| GodFest Exclusive                 | `godfestexclusive`, `gfe`, `festexclusive`                                                      |
| Constellation God                 | `constellation1`, `constellationgod`, `mech1`, `stargod1`, `cons1`, `constellation`             |
| Greco-Roman God II                | `greco2`, `grecoii`, `greek2`, `grecoroman2`, `greco-romangodii`, `gr2`, `grecoromanii`         |
| Shonen Champion                   | `shonenchampion`, `shonen`                                                                      |
| Slime                             | `slime`                                                                                         |
| Christmas                         | `christmas`, `xmas`, `xm`                                                                       |
| Star Weaving Faeries              | `starweavingfaeries`                                                                            |
| Unsorted                          | `unsorted`                                                                                      |
| Crows x Worst Collab              | `crowsxworstcollab`, `worst`, `crows`                                                           |
| Irish Morrigan                    | `gfe`, `irishmorrigan`, `festexclusive`                                                         |
| Ogre                              | `ogre`                                                                                          |
| Capybara-san Collab               | `capybara`, `capybara-sancollab`                                                                |
| Pengdra                           | `pengdra`                                                                                       |
| Steel Star God                    | `steelstargod`, `gfe`, `festexclusive`                                                          |
| Taiko no Tatsujin Collab          | `taiko`, `taikonotatsujincollab`                                                                |
| Takaoka City Collab               | `takaoka`, `takaokacitycollab`                                                                  |
| Archangel                         | `archangel`, `aa1`, `angel1`, `archangel1`                                                      |
| Dragonbound & Dragoncaller        | `dragonbound&dragoncaller`, `dbdc`                                                              |
| Special Descended                 | `specialdescended`                                                                              |
| Archdemon                         | `archdemon`, `demons`, `demon`, `ad`                                                            |
| Mystic Dragon                     | `mysticdragon`                                                                                  |
| Greco-Roman God III               | `grecoroman3`, `grecoromaniii`, `grecoiii`, `greco3`, `gr3`, `greek3`, `greco-romangodiii`      |
| Sky Dragon                        | `skydragon`, `skydra`                                                                           |
| Norn                              | `gfe`, `norn`, `festexclusive`                                                                  |
| Monster Hunter Collab             | `mh`, `monsterhunter`, `monsterhuntercollab`, `monhun`                                          |
| Wisdom Kings                      | `wisegod`, `wisdom`, `wisdomkings`, `wisdomgod`                                                 |
| Guardian Dragon                   | `guardiandragon`                                                                                |
| Story Mode                        | `story`, `storymode`                                                                            |
| Ripper Dragon                     | `ripperdra`, `ripper`, `ripperdragon`                                                           |
| Mystics & Spectres                | `spectres`, `mystic`, `mystics`, `shikigami`, `mystics&spectres`, `spectre`                     |
| Fest Three Kingdoms               | `festthreekingdoms`, `gfe`, `festexclusive`                                                     |
| Legendary Dragon                  | `legendarydragon`                                                                               |
| Demon Lord                        | `demonlord`, `gfe`, `festexclusive`                                                             |
| Three Kingdoms II                 | `3kingdom2`, `3k2`, `threekingdomsii`, `threekingdom2`                                          |
| Japanese Myth                     | `japanesemyth`                                                                                  |
| Sengoku Ninja                     | `ninja`, `sengokuninja`                                                                         |
| Cat Dragon                        | `catdragon`                                                                                     |
| Utility Latent Tamadra            | `latent`, `utilitylatenttamadra`                                                                |
| Radar 5                           | `radar5`                                                                                        |
| Ragnarok Online Collab            | `ragnarokonlinecollab`                                                                          |
| Yu Yu Hakusho Collab              | `yuyuhakusho`, `yyh`, `yuyuhakushocollab`                                                       |
| Sacred Relic Dragon Saga          | `tales`, `sacredrelicdragonsaga`, `relic`, `artifact`, `sacredrelic`                            |
| Street Fighter V: Arcade Edition  | `sf`, `streetfighter`, `streetfighterv:arcadeedition`, `sfv`                                    |
| Weapons/Braves                    | `weapon`, `weapons/braves`                                                                      |
| Bowl Dragon                       | `bowldragon`                                                                                    |
| Valentine's Day                   | `valentines`, `valentine'sday`, `v`, `valentine`, `vday`                                        |
| Justice League                    | `justiceleague`, `dc`, `dcuniverse`, `jl`                                                       |
| Dracoblades                       | `gfe`, `dracoblades`, `festexclusive`                                                           |
| Gunma Collab                      | `gunmacollab`, `gunma`                                                                          |
| Spring Fest Exchange              | `festexclusive`, `gfe`, `springfestexchange`, `sgfe`                                            |
| Rider                             | `rider`                                                                                         |
| Ancient Dragon                    | `ancientdragon`                                                                                 |
| Attack on Titan                   | `attackontitan`, `aot`                                                                          |
| Samurai Shodown                   | `samuraishodown`, `samsho`                                                                      |
| Lovecraft                         | `lovecraft`, `greatoldone`, `lovecraftian`, `cthulhumythos`                                     |
| Mechdragon God                    | `mechdragongod`, `gfe`, `festexclusive`                                                         |
| Spring Forward Exchange           | `springforwardexchange`, `gfe`, `festexclusive`, `sgfe`                                         |
| Ace Attorney 6 Collab             | `aceattorney6collab`, `aceattorney`                                                             |
| Legendary Hero                    | `hero`, `legendaryhero`                                                                         |
| Special PEM                       | `specialpem`, `pem`                                                                             |
| Fujimi Fantasia Collab            | `fujimifantasiacollab`, `slayers`, `fujimi`                                                     |
| Awoken Material                   | `awokenmaterial`                                                                                |
| Descended Loot                    | `descendedloot`                                                                                 |
| Miscellaneous                     | `miscellaneous`                                                                                 |
| Insect Dragon                     | `insectdragon`                                                                                  |
| Power Rangers                     | `pr`, `ranger`, `powerrangers`                                                                  |
| Skill Level Up                    | `skilllevelup`                                                                                  |
| Japanese Storm God                | `japanesestormgod`, `gfe`, `festexclusive`                                                      |
| Princess Punt Collab              | `pp`, `princesspunt`, `princesspuntcollab`                                                      |
| Stat Enhance Latent Tamadra       | `statenhancelatenttamadra`                                                                      |
| Killer Latent Tamadra             | `killerlatenttamadra`                                                                           |
| Elemental                         | `elemental`                                                                                     |
| New Years                         | `ny`, `newyears`                                                                                |
| Mech Dragon                       | `mechdra`, `mechdragon`                                                                         |
| Fate/stay night Heaven's Feel     | `fate/staynightheaven'sfeel`, `fsn`, `fate`                                                     |
| Marionette                        | `marionette`, `puppet`                                                                          |
| Egyptian God II                   | `e2`, `egyptian2`, `egypt2`, `egyptiangodii`                                                    |
| Greco-Roman Myth                  | `greco-romanmyth`                                                                               |
| Radar 3                           | `radar3`                                                                                        |
| Sunday All Stars Collab           | `allstar`, `allstars`, `sundayallstarscollab`                                                   |
| Gintama                           | `gintama`                                                                                       |
| Radar 2                           | `radar2`                                                                                        |
| Voltron Collab                    | `voltron`, `voltroncollab`                                                                      |
| BEAMS Collab                      | `beamscollab`                                                                                   |
| Armor Dragon                      | `armordragon`                                                                                   |
| PAD Appreciation Exchange         | `gfe`, `padappreciationexchange`, `festexclusive`, `sgfe`                                       |
| Samurai God II                    | `samurai2`, `sengoku2`, `samuraigodii`, `sam2`, `samuraigodsii`, `samuraigods2`                 |
| Knight                            | `knight`                                                                                        |
| Gemstone Princess                 | `gemstoneprincess`, `gemstone`                                                                  |
| Wisedragon                        | `wisedra`, `wisedragon`                                                                         |
| Technical Machine Boss            | `technicalmachineboss`                                                                          |
| PAD Appreciation 2019 Exchange    | `gfe`, `sgfe`, `festexclusive`, `padappreciation2019exchange`                                   |
| Devil Mob                         | `devilmob`                                                                                      |
| Weapons/Braves II                 | `weapon`, `weapons/bravesii`                                                                    |
| Great Witch I                     | `greatwitchi`, `gfe`, `festexclusive`                                                           |
| Radar 1                           | `radar1`                                                                                        |
| Warchief Dragon                   | `warchiefdragon`                                                                                |
| Dragon Rider Girl                 | `dragonridergirl`                                                                               |
| Dimension Dragon                  | `dimensiondragon`                                                                               |
| Orb Dragon                        | `orbdragon`                                                                                     |
| Armor Knight                      | `armorknight`                                                                                   |
| Celtic God                        | `celticgod`, `celtic`                                                                           |
| Deadly Sin Dragons & Key Heroes   | `sins`, `sindra`, `deadlysindragons&keyheroes`, `keys`, `sdkh`                                  |
| Ninja Hattori Collab              | `ninjahattoricollab`, `ninja-hattori`                                                           |
| Great Witch II                    | `gfe`, `greatwitchii`, `festexclusive`                                                          |
| Shinkalion                        | `train`, `shinka`, `shinkalion`                                                                 |
| Radar 4                           | `radar4`                                                                                        |
| Mesopotamian Gods                 | `meso`, `mesopotamiangods`, `mesogods`, `mesopotamia`, `mesopotamian`                           |
| Prehistoric Dragon                | `prehistoricdragon`                                                                             |
| Ghost in the Shell Collab         | `ghostintheshellcollab`                                                                         |
| Samurai Dragon                    | `samuraidragon`                                                                                 |
| Persona Collab                    | `personacollab`, `persona`                                                                      |
| Magic: The Gathering Collab       | `mtg`, `magic`, `magicthegathering`, `magic:thegatheringcollab`                                 |
| Companion Dragon                  | `companiondragon`                                                                               |
| Devil May Cry                     | `devilmaycry`, `dmc`                                                                            |
| Dog Dragon                        | `dogdragon`                                                                                     |
| Pirate Dragon                     | `piratedragon`                                                                                  |
| Marvel Collab                     | `marvelcollab`                                                                                  |
| My Hero Academia                  | `mha`, `myheroacademia`                                                                         |
| Yu-Gi-Oh! Duel Monsters Collab    | `yu-gi-oh!duelmonsterscollab`, `yugioh`, `ygo`                                                  |
| Monogatari                        | `monogatari`                                                                                    |
| Contract Dragon                   | `contractdragon`                                                                                |
| Iron Star Dragon                  | `ironstardragon`                                                                                |
| Cyber Beast                       | `cyber`, `cyberbeast`                                                                           |
| Coloring Book                     | `coloringbook`, `contest`, `coloring`                                                           |
| Ninjala                           | `ninjala`, `gh`                                                                                 |
| Picture Book Exclusive            | `picturebookexclusive`, `gfe`, `festexclusive`                                                  |
| Fey                               | `fey`                                                                                           |
| Submarine                         | `submarine`                                                                                     |
| Moltdra                           | `moltdra`                                                                                       |
| Design Contest Monsters           | `designcontestmonsters`                                                                         |
| PAD W                             | `padw`                                                                                          |
| 9th Anniversary Memorial Exchange | `9thanniversarymemorialexchange`                                                                |
| Christmas REM (2014)              | `xmas`                                                                                          |
| Ex GodFest                        | `exgfe`                                                                                         |
| Nightmare Street                  | `heroine`                                                                                       |
| Super GodFest Exclusive           | `gfe`                                                                                           |
| Odin                              | `gfe`, `festexclusive`, `odingfe`                                                               |
| Sonia                             | `soniagfe`, `gfe`, `festexclusive`                                                              |
| Metatron                          | `gfe`, `metatrongfe`, `festexclusive`                                                           |
| Kali                              | `kaligfe`, `gfe`, `festexclusive`                                                               |
| Fenrir                            | `fenrirgfe`, `gfe`, `festexclusive`                                                             |
| Sherias                           | `sheriasgfe`, `gfe`, `festexclusive`                                                            |### Attributes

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