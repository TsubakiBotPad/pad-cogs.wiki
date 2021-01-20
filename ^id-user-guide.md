This guide is about `^id3`!!

Jump to...

* [Differences from ^id1](#differences-from-id1)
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
3. You can now NEGATE modifiers! For example `^id bal -god mori` returns Awoken Mori (as opposed to revo, which would be returned by `^id bal mori)
4. You can do e.g. `^id revo 130` to get revo Hades
5. The lookup is better in a lot of ways, and we've been able to remove a lot of manual configuration

## Parts of a query
A query has a few parts:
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
If you want help with running `^id` queries, one of the best ways is to run the command `^idhelp <monster id number>` and look at the lists of tokens. The tokens are divided into three classes:
* Modifier tokens
* Name tokens
* Manual tokens

Both name tokens and manual tokens fall into the "name of the monster" category, but manual tokens are treated with higher priority. Reading these reports will make you an expert in no time at all!

## Available modifiers
Please note that the rest of the article below this is automatically generated with the command `^exportmodifiers`. If you want to make any edit to it, please [open an issue](https://github.com/TsubakiBotPad/pad-cogs/issues/new) and suggest it to us so that we can edit our code! If you just edit by hand, it **will be overwritten** the next time we generate the section! (Edits to the article *above* this section are welcome!)


Jump to:

* [Types](#types)
* [Evolutions](#evolutions)
* [Misc](#misc)
* [Awakenings](#awakenings)
* [Attributes](#attributes)





### Evolutions

| Meaning            | Tokens                                        |
|--------------------|-----------------------------------------------|
| Base               | `base`                                        |
| Evolved            | `evo`, `evolved`                              |
| Ulimate            | `uvo`, `ult`, `ultimate`, `uevo`              |
| Super Ultimate     | `uuvo`, `uult`, `uultimate`, `uuevo`, `suvo`  |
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
| Awoken    | `awoken`                   |
| Enhance   | `enhance`, `fodder`, `enh` |
| Vendor    | `vendor`, `redeemable`     |

### Misc

| Meaning           | Tokens          |
|-------------------|-----------------|
| Chibi             | `chibi`, `mini` |
| Farmable          | `farmable`      |
| REM               | `rem`           |
| MP                | `mp`            |
| In JP Server      | `injp`          |
| In NA Server      | `inna`          |
| Only in JP Server | `jp`            |
| Only in NA Server | `na`            |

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
| Dragon Killer           | `dk`, `drk`, `killer`                     |
| God Killer              | `gk`, `gok`, `killer`                     |
| Devil Killer            | `vk`, `dek`, `killer`                     |
| Machine Killer          | `mk`, `mak`, `killer`                     |
| Balanced Killer         | `bk`, `bak`, `killer`                     |
| Attacker Killer         | `ak`, `aak`, `killer`                     |
| Physical Killer         | `pk`, `phk`, `killer`                     |
| Healer Killer           | `hk`, `hek`, `killer`                     |
| Evo Killer              | `evok`, `a2killer`                        |
| Awaken Killer           | `awok`, `a2killer`                        |
| Enhance Killer          | `enhk`, `a2killer`                        |
| Redeemable Killer       | `vendork`, `a2killer`                     |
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
| Resistance-Clouds       | `cloudres`                                |
| Resistance-Immobility   | `taperes`                                 |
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
| Fire Combo Enhance      | `ccr`                                     |
| Water Combo Enhance     | `ccb`                                     |
| Wood Combo Enhance      | `ccg`                                     |
| Light Combo Enhance     | `ccl`                                     |
| Dark Combo Enhance      | `ccd`                                     |### Attributes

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