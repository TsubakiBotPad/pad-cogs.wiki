This guide is about `^id3`!!

Jump to...
* [Example queries](#example-queries)
* [Parts of a query](#parts-of-a-query)
* [Getting help](#getting-help)
* [Available modifiers](#available-modifiers) - this is the part you will want to keep coming back to!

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





Jump to:

* [Types](#types)
* [Evolutions](#evolutions)
* [Misc](#misc)
* [Awakenings](#awakenings)
* [Series](#series)
* [Attributes](#attributes)





### Evolutions

| Meaning            | Tokens                                                   |
|--------------------|----------------------------------------------------------|
| Base               | `base`                                                   |
| Evolved            | `evo`, `evolved`                                         |
| Ulimate            | `uvo`, `ult`, `ultimate`, `uevo`                         |
| Super Ultimate     | `uuvo`, `uult`, `uultimate`, `uuevo`, `suvo`             |
| Base Transform     | `transformbase`, `transbase`                             |
| Transform          | `transform`, `trans`, `transformed`, `xf`, `xform`, `tf` |
| Awoken             | `awoken`, `awo`, `a`                                     |
| Mega Awoken        | `mega`, `mawoken`, `mawo`, `ma`, `megaawoken`            |
| Reincarnated       | `revo`, `reincarnated`, `rv`                             |
| Super Reincarnated | `srevo`, `super`, `sr`, `superreincarnated`              |
| Pixel              | `pixel`, `p`, `dot`, `px`                                |
| Nonpixel           | `nonpixel`, `np`                                         |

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

| Meaning                                       | Tokens                   |
|-----------------------------------------------|--------------------------|
| Chibi                                         | `chibi`, `mini`          |
| Story                                         | `story`                  |
| Farmable                                      | `farmable`               |
| Tradeable                                     | `tradeable`, `tradable`  |
| In REM                                        | `rem`                    |
| In PEM                                        | `pem`                    |
| In AdPEM                                      | `adpem`, `adpem`         |
| This evo is in AdPEM                          | `invem`, `inadpem`       |
| MP                                            | `mp`                     |
| In JP Server                                  | `injp`                   |
| In NA Server                                  | `inna`                   |
| Only in JP Server                             | `jp`                     |
| Only in NA Server                             | `na`                     |
| Metaseries: REGULAR                           | `regular`                |
| Metaseries: Event                             | `event`                  |
| Metaseries: Seasonal                          | `seasonal`               |
| Metaseries: Collab                            | `collab`                 |
| Newest monster in series                      | `new`                    |
| Grants an orb skin                            | `orbskin`                |
| Animated monster                              | `animated`               |
| Exchangable for vendor mats                   | `medal`, `shop`          |
| Exchangable for black medals                  | `blackmetal`             |
| Currently exchangable in JP                   | `nowshopjp`, `shopnowjp` |
| Currently exchangable in NA                   | `nowshopna`, `shopnowna` |
| Currently exchangable in KR                   | `nowshopkr`, `shopnowkr` |
| Permanently exchangable                       | `permshop`, `shopperm`   |
| Temporarily exchangable at some point in time | `tempshop`, `shoptemp`   |
| Has an evo gem                                | `hasgem`                 |

### Awakenings

| Meaning                 | Tokens                                                      |
|-------------------------|-------------------------------------------------------------|
| Enhanced HP             | `hp+`, `hp`                                                 |
| Enhanced Attack         | `atk+`, `atk`                                               |
| Enhanced Recovery       | `rcv+`, `rcv`                                               |
| Reduce Fire Damage      | `elresr`, `elres`                                           |
| Reduce Water Damage     | `elresb`, `elres`                                           |
| Reduce Wood Damage      | `elresg`, `elres`                                           |
| Reduce Light Damage     | `elresl`, `elres`                                           |
| Reduce Dark Damage      | `elresd`, `elres`                                           |
| Auto-Recover            | `autoheal`                                                  |
| Resistance-Bind         | `unbindable`, `bindres`                                     |
| Resistance-Blind        | `resb`, `bres`                                              |
| Resistance-Jammers      | `resj`, `jres`                                              |
| Resistance-Poison       | `resp`, `pres`                                              |
| Enhanced Fire Orbs      | `oer`, `oe`                                                 |
| Enhanced Water Orbs     | `oeb`, `oe`                                                 |
| Enhanced Wood Orbs      | `oeg`, `oe`                                                 |
| Enhanced Light Orbs     | `oel`, `oe`                                                 |
| Enhanced Dark Orbs      | `oed`, `oe`                                                 |
| Extended Move Time      | `te`, `finger`                                              |
| Recover Bind            | `bindrcv`, `bindclear`, `rowclear`                          |
| Skill Boost             | `sb`                                                        |
| Enhanced Fire Att.      | `rowr`, `row`                                               |
| Enhanced Water Att.     | `rowb`, `row`                                               |
| Enhanced Wood Att.      | `rowg`, `row`                                               |
| Enhanced Light Att.     | `rowl`, `row`                                               |
| Enhanced Dark Att.      | `rowd`, `row`                                               |
| Two-Pronged Attack      | `tpa`, `pronged`                                            |
| Resistance-Skill Bind   | `sbr`                                                       |
| Enhanced Heal Orbs      | `htpa`, `oeh`                                               |
| Multi Boost             | `multi`, `mb`                                               |
| Dragon Killer           | `dragonkiller`, `dk`, `drk`, `killer`                       |
| God Killer              | `godkiller`, `gk`, `gok`, `killer`                          |
| Devil Killer            | `devilkiller`, `vk`, `dek`, `killer`                        |
| Machine Killer          | `machinekiller`, `mk`, `mak`, `killer`                      |
| Balanced Killer         | `balancedkiller`, `bk`, `bak`, `killer`                     |
| Attacker Killer         | `attackerkiller`, `ak`, `aak`, `killer`                     |
| Physical Killer         | `physicalkiller`, `pk`, `phk`, `killer`                     |
| Healer Killer           | `healerkiller`, `hk`, `hek`, `killer`                       |
| Evo Killer              | `evokiller`, `evok`, `a2killer`                             |
| Awaken Killer           | `awokenkiller`, `awok`, `a2killer`                          |
| Enhance Killer          | `enhancekiller`, `enhk`, `a2killer`                         |
| Redeemable Killer       | `vendorkiller`, `vendork`, `a2killer`                       |
| Enhanced Combos         | `7c`                                                        |
| Guard Break             | `guardbreak`, `gbr`                                         |
| Bonus Attack            | `fua`                                                       |
| Enhanced Team HP        | `teamhp`, `thp`                                             |
| Enhanced Team Recovery  | `teamrcv`, `trcv`                                           |
| Damage Void Piercer     | `vdp`, `box`                                                |
| Awoken Assist           | `equip`, `assist`, `eq`                                     |
| Super Bonus Attack      | `sfua`                                                      |
| Skill Charge            | `rainbowhaste`, `skillcharge`, `hasteawo`                   |
| Resistance-Bind+        | `unbindable`, `bindres`                                     |
| Extended Move Time+     | `te+`, `te`, `finger+`, `finger`                            |
| Resistance-Clouds       | `cloudres`, `cloud`                                         |
| Resistance-Immobility   | `taperes`, `tape`                                           |
| Skill Boost+            | `sb+`, `sb`                                                 |
| 50% or more HP Enhanced | `>80`, `highhp`                                             |
| 50% or less HP Enhanced | `<50`, `lowhp`                                              |
| [L] Heal Matching       | `elshield`, `elh`, `hel`                                    |
| [L] Increased Attack    | `el`                                                        |
| Super Enhanced Combos   | `10c`                                                       |
| Combo Orbs              | `co`, `corb`                                                |
| Skill Voice             | `voice`                                                     |
| Dungeon Bonus           | `dgbonus`, `dgboost`, `dgb`, `dungeonboost`, `dungeonbonus` |
| Reduced HP              | `hp-`                                                       |
| Reduced Attack          | `atk-`                                                      |
| Reduced Recovery        | `rcv-`                                                      |
| Resistance-Blind+       | `resb+`, `b+`                                               |
| Resistance-Jammers+     | `resj+`, `j+`                                               |
| Resistance-Poison+      | `resp+`, `p+`                                               |
| Blessing of Jammers     | `jblessing`, `sfj`, `jsurge`                                |
| Blessing of Poison Orbs | `pblessing`, `sfp`, `psurge`                                |
| Fire Combo Enhance      | `ccr`, `cc`                                                 |
| Water Combo Enhance     | `ccb`, `cc`                                                 |
| Wood Combo Enhance      | `ccg`, `cc`                                                 |
| Light Combo Enhance     | `ccl`, `cc`                                                 |
| Dark Combo Enhance      | `ccd`, `cc`                                                 |
| Cross Attack            | `crossattack`, `crossblind`                                 |
| 3-Color ATK Enhance     | `attr3`, `3attr`                                            |
| 4-Color ATK Enhance     | `attr4`, `4attr`                                            |
| 5-Color ATK Enhance     | `attr5`, `5attr`                                            |
| Blob Match Boost        | `blobboost`, `blob`, `brickboost`, `brick`                  |

### Series

| Meaning                               | Tokens                             |
|---------------------------------------|------------------------------------|
| Gungho Collab 2                       | `gunghocollab2`                    |
| Yu Yu Hakusho Collab                  | `yuyuhakushocollab`                |
| Monster Exchange                      | `monsterexchange`                  |
| Descended                             | `descended`                        |
| Egyptian God                          | `egyptiangod`                      |
| Skill Level Up                        | `skilllevelup`                     |
| PAD Radar                             | `padradar`                         |
| Stat Enhance Latent Tamadra           | `statenhancelatenttamadra`         |
| Pepper Collab                         | `peppercollab`                     |
| PAD Academy                           | `padacademy`                       |
| Killer Latent Tamadra                 | `killerlatenttamadra`              |
| Duel Masters                          | `duelmasters`                      |
| Arena Invade Equip Material           | `arenainvadeequipmaterial`         |
| Wisdom Kings                          | `wisdomkings`                      |
| Evolve Gem                            | `evolvegem`                        |
| Chinese God                           | `chinesegod`                       |
| Chibi Collection                      | `chibicollection`                  |
| Shaman King Collab                    | `shamankingcollab`                 |
| Shonen Champion                       | `shonenchampion`                   |
| Story Mode                            | `storymode`                        |
| Special Descended                     | `specialdescended`                 |
| Toy Dragon                            | `toydragon`                        |
| Monster Hunter Collab                 | `monsterhuntercollab`              |
| Sengoku Ninja                         | `sengokuninja`                     |
| Greco-Roman God II                    | `greco-romangodii`                 |
| Angel II                              | `angelii`                          |
| Samurai God                           | `samuraigod`                       |
| Misc. GodFest Exclusive               | `misc.godfestexclusive`            |
| Pengdra                               | `pengdra`                          |
| Submarine                             | `submarine`                        |
| Metal Dragon                          | `metaldragon`                      |
| Ogre                                  | `ogre`                             |
| Halloween                             | `halloween`                        |
| Hello Kitty Collab                    | `hellokittycollab`                 |
| Moltdra                               | `moltdra`                          |
| Contract Dragonbound                  | `contractdragonbound`              |
| Redeemable                            | `redeemable`                       |
| Jujutsu Kaisen                        | `jujutsukaisen`                    |
| Great Witch II                        | `greatwitchii`                     |
| Evo Material                          | `evomaterial`                      |
| Gunma Collab                          | `gunmacollab`                      |
| Dragon Quest: Adventure of Dai Collab | `dragonquest:adventureofdaicollab` |
| PAD Island                            | `padisland`                        |
| Sunday All Stars Collab               | `sundayallstarscollab`             |
| Ragnarok Odyssey Ace Collab           | `ragnarokodysseyacecollab`         |
| Illusory Artists                      | `illusoryartists`                  |
| Ancient Dragon                        | `ancientdragon`                    |
| Princess Punt Collab                  | `princesspuntcollab`               |
| Mystic Knight                         | `mysticknight`                     |
| Royals                                | `royals`                           |
| CD Collab                             | `cdcollab`                         |
| Poring                                | `poring`                           |
| Weapons/Braves II                     | `weapons/bravesii`                 |
| Descended Loot                        | `descendedloot`                    |
| Power Pros Collab                     | `powerproscollab`                  |
| Persona Collab                        | `personacollab`                    |
| Ghost in the Shell Collab             | `ghostintheshellcollab`            |
| Batman Collab                         | `batmancollab`                     |
| Rurouni Kenshin Collab                | `rurounikenshincollab`             |
| Heroine                               | `heroine`                          |
| Shinra Bansho Collab                  | `shinrabanshocollab`               |
| New Years                             | `newyears`                         |
| Misc Skill Up Monsters                | `miscskillupmonsters`              |
| Dimension Dragon Caller               | `dimensiondragoncaller`            |
| Fate/stay night Heaven's Feel         | `fate/staynightheaven'sfeel`       |
| Heroic God                            | `heroicgod`                        |
| Armor Knight                          | `armorknight`                      |
| Gintama                               | `gintama`                          |
| Monster Point                         | `monsterpoint`                     |
| Japanese Storm God                    | `japanesestormgod`                 |
| Unsorted                              | `unsorted`                         |
| Demon Slayer                          | `demonslayer`                      |
| Egyptian God II                       | `egyptiangodii`                    |
| Norn                                  | `norn`                             |
| Street Fighter V: Arcade Edition      | `streetfighterv:arcadeedition`     |
| Fairy Tale                            | `fairytale`                        |
| Attack Stance                         | `attackstance`                     |
| Greco-Roman God                       | `greco-romangod`                   |
| Valentine's Day                       | `valentine'sday`                   |
| Evangelion Collab                     | `evangelioncollab`                 |
| Justice League                        | `justiceleague`                    |
| Dracoblades                           | `dracoblades`                      |
| Saint Seiya Collab                    | `saintseiyacollab`                 |
| Deadly Sin Dragons & Key Heroes       | `deadlysindragons&keyheroes`       |
| Fullmetal Alchemist Collab            | `fullmetalalchemistcollab`         |
| Draconic Orchestra                    | `draconicorchestra`                |
| Ultraman                              | `ultraman`                         |
| Bowl Dragon                           | `bowldragon`                       |
| Attack on Titan                       | `attackontitan`                    |
| Fujimi Fantasia Collab                | `fujimifantasiacollab`             |
| One Punch Man                         | `onepunchman`                      |
| Christmas                             | `christmas`                        |
| Yokai Watch                           | `yokaiwatch`                       |
| Norse God                             | `norsegod`                         |
| Crows x Worst Collab                  | `crowsxworstcollab`                |
| Japanese God II                       | `japanesegodii`                    |
| Shinkalion                            | `shinkalion`                       |
| June Bride                            | `junebride`                        |
| Rider                                 | `rider`                            |
| Irish Morrigan                        | `irishmorrigan`                    |
| Ace Attorney 6 Collab                 | `aceattorney6collab`               |
| Awoken Material                       | `awokenmaterial`                   |
| Utility Latent Tamadra                | `utilitylatenttamadra`             |
| Special Gift                          | `specialgift`                      |
| Ragnarok Online Collab                | `ragnarokonlinecollab`             |
| PAD Cross Collab                      | `padcrosscollab`                   |
| Indian God                            | `indiangod`                        |
| Steel Star God                        | `steelstargod`                     |
| Voltron Collab                        | `voltroncollab`                    |
| Archangel                             | `archangel`                        |
| Archdemon                             | `archdemon`                        |
| Three Kingdoms                        | `threekingdoms`                    |
| My Hero Academia                      | `myheroacademia`                   |
| Indian God II                         | `indiangodii`                      |
| Dragon Swordman                       | `dragonswordman`                   |
| Bikkuriman Collab                     | `bikkurimancollab`                 |
| Final Fantasy Collab                  | `finalfantasycollab`               |
| Samurai Shodown                       | `samuraishodown`                   |
| Companion Dragon                      | `companiondragon`                  |
| Spring Forward Exchange               | `springforwardexchange`            |
| Great Witch I                         | `greatwitchi`                      |
| Monogatari                            | `monogatari`                       |
| Sword Art Online                      | `swordartonline`                   |
| Phantom Demon                         | `phantomdemon`                     |
| Golem                                 | `golem`                            |
| Mechdragon God                        | `mechdragongod`                    |
| Demon Lord                            | `demonlord`                        |
| Lovecraft                             | `lovecraft`                        |
| Japanese Genesis God                  | `japanesegenesisgod`               |
| Late Bloomer Dragon                   | `latebloomerdragon`                |
| Fest Three Kingdoms                   | `festthreekingdoms`                |
| Star-Twined Fairies                   | `star-twinedfairies`               |
| Slime                                 | `slime`                            |
| Baskin-Robbins Collab                 | `baskin-robbinscollab`             |
| Carbuncle                             | `carbuncle`                        |
| Angry Birds Collab                    | `angrybirdscollab`                 |
| Guardian Dragon                       | `guardiandragon`                   |
| Goblin                                | `goblin`                           |
| Fey                                   | `fey`                              |
| Mystics & Spectres                    | `mystics&spectres`                 |
| Number Dragons                        | `numberdragons`                    |
| Devil May Cry                         | `devilmaycry`                      |
| Flower Dragon                         | `flowerdragon`                     |
| Dragonbound & Dragoncaller            | `dragonbound&dragoncaller`         |
| Japanese Myth                         | `japanesemyth`                     |
| Fruit Dragon                          | `fruitdragon`                      |
| Takaoka City Collab                   | `takaokacitycollab`                |
| DDQ Collab                            | `ddqcollab`                        |
| Devil Mob                             | `devilmob`                         |
| Radar 3                               | `radar3`                           |
| Healer Girl                           | `healergirl`                       |
| Constellation God II                  | `constellationgodii`               |
| Sky Dragon                            | `skydragon`                        |
| PAD Appreciation 2019 Exchange        | `padappreciation2019exchange`      |
| Japanese God                          | `japanesegod`                      |
| Taiko no Tatsujin Collab              | `taikonotatsujincollab`            |
| Dragon Ball Collab                    | `dragonballcollab`                 |
| Contract Dragon                       | `contractdragon`                   |
| Spring Fest Exchange                  | `springfestexchange`               |
| 9th Anniversary Memorial Exchange     | `9thanniversarymemorialexchange`   |
| Mesopotamian Gods                     | `mesopotamiangods`                 |
| Technical Machine Boss                | `technicalmachineboss`             |
| Gemstone Princess                     | `gemstoneprincess`                 |
| Samurai God II                        | `samuraigodii`                     |
| ECO Collab                            | `ecocollab`                        |
| PAD Appreciation Exchange             | `padappreciationexchange`          |
| BEAMS Collab                          | `beamscollab`                      |
| Special PEM                           | `specialpem`                       |
| Iron Star Dragon                      | `ironstardragon`                   |
| GROOVE COASTER Collab                 | `groovecoastercollab`              |
| Miscellaneous                         | `miscellaneous`                    |
| Magazine All Stars Collab             | `magazineallstarscollab`           |
| BLEACH Collab                         | `bleachcollab`                     |
| Marvel Collab                         | `marvelcollab`                     |
| Monster Hunter 4G Collab              | `monsterhunter4gcollab`            |
| Power Rangers                         | `powerrangers`                     |
| Mech Dragon                           | `mechdragon`                       |
| Starter Dragon                        | `starterdragon`                    |
| Kamen Rider                           | `kamenrider`                       |
| Tales of Artifact Dragons             | `talesofartifactdragons`           |
| Puzzle & Dragons Z Collab             | `puzzle&dragonszcollab`            |
| Three Kingdoms II                     | `threekingdomsii`                  |
| Constellation God                     | `constellationgod`                 |
| Pirate Dragon                         | `piratedragon`                     |
| Prince of Tennis                      | `princeoftennis`                   |
| Clash of Clans Dungeon                | `clashofclansdungeon`              |
| Celtic God                            | `celticgod`                        |
| Knight                                | `knight`                           |
| Greco-Roman God III                   | `greco-romangodiii`                |
| Capybara-san Collab                   | `capybara-sancollab`               |
| Ripper Dragon                         | `ripperdragon`                     |
| Marionette                            | `marionette`                       |
| Three Kindoms Tenka Trigger           | `threekindomstenkatrigger`         |
| Ninja Hattori Collab                  | `ninjahattoricollab`               |
| Mystic Dragon                         | `mysticdragon`                     |
| Dimension Dragon                      | `dimensiondragon`                  |
| HUNTER×HUNTER Collab                  | `hunter×huntercollab`              |
| Coloring Book                         | `coloringbook`                     |
| Elemental                             | `elemental`                        |
| Armor Dragon                          | `armordragon`                      |
| Mythical Beast                        | `mythicalbeast`                    |
| Kinnikuman Collab                     | `kinnikumancollab`                 |
| Warchief Dragon                       | `warchiefdragon`                   |
| Dragon Rider Girl                     | `dragonridergirl`                  |
| GungHo Collab Pal Egg                 | `gunghocollabpalegg`               |
| Pirates                               | `pirates`                          |
| Magician                              | `magician`                         |
| PAD Battle Tournament Collab          | `padbattletournamentcollab`        |
| Picture Book Exclusive                | `picturebookexclusive`             |
| Stone Dragon                          | `stonedragon`                      |
| Cyber Dragon                          | `cyberdragon`                      |
| Cyber Beast                           | `cyberbeast`                       |
| Dog Dragon                            | `dogdragon`                        |
| Fist of the North Star                | `fistofthenorthstar`               |
| Insect Dragon                         | `insectdragon`                     |
| Design Contest Monsters               | `designcontestmonsters`            |
| Radar 5                               | `radar5`                           |
| KOF Collab                            | `kofcollab`                        |
| Orb Dragon                            | `orbdragon`                        |
| Cat Dragon                            | `catdragon`                        |
| Snow Globe Dragon                     | `snowglobedragon`                  |
| Mickey Mouse & Friends                | `mickeymouse&friends`              |
| Samurai God III                       | `samuraigodiii`                    |
| Star Wars                             | `starwars`                         |
| Legendary Hero                        | `legendaryhero`                    |
| Yu-Gi-Oh! Duel Monsters Collab        | `yu-gi-oh!duelmonsterscollab`      |
| PAD W                                 | `padw`                             |
| Chaser                                | `chaser`                           |
| Chimera                               | `chimera`                          |
| Ninjala                               | `ninjala`                          |
| Resist Latent Tamadra                 | `resistlatenttamadra`              |
| Magic: The Gathering Collab           | `magic:thegatheringcollab`         |
| Prehistoric Dragon                    | `prehistoricdragon`                |
| Weapons/Braves                        | `weapons/braves`                   |
| Radar 4                               | `radar4`                           |
| Greco-Roman Myth                      | `greco-romanmyth`                  |
| Samurai Dragon                        | `samuraidragon`                    |
| Legendary Dragon                      | `legendarydragon`                  |
| Gungho Collab                         | `gunghocollab`                     |
| Pink REM                              | `pinkrem`                          |
| Grimoire                              | `grimoire`                         |
| Radar 2                               | `radar2`                           |
| Radar 1                               | `radar1`                           |
| Ninja Mob                             | `ninjamob`                         |
| Wisedragon                            | `wisedragon`                       |
| 10th Anniversary Memorial Exchange    | `10thanniversarymemorialexchange`  |
| McDonalds Collab                      | `mcdonaldscollab`                  |### Attributes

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