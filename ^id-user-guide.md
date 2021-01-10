This guide is about `^id3`!!

## Differences from ^id1

### Regressions (things that no longer work)
1. You can no longer put "prefixes" attached to the name of the monster without a space. For example, you used to be able to query `ashiva` and get Awoken Shiva; this no longer works, you now need to write `a shiva` with a space. The same thing for like `ny ganesha` etc.
2. The prefix `x` doesn't exist anymore for xmas cards, it's now `xm`. That's because `x` is used for null-main-attribute cards, and we can't have any overlapping prefixes.

**New features**
1. You can now specify **multiple prefixes** like in `^id2`! For example `^id base gh yomi` works! Or `^id l equip shelling ford`
2. We have a TON of new prefixes (if you don't know what this means, see [next section](https://github.com/TsubakiBotPad/pad-cogs/wiki/%5Eid-User-guide))!
    * Types (god, attacker, etc)
    * Awakenings (7c, fua, tpa, taperes, etc)
    * A lot more series than before (dbdc, mystics, etc - though it's not complete yet, we're working on it still)
    * Rarity - based on both the actual card, and the base of the tree (via either 7* or 7*b)
3. You can now NEGATE prefixes! For example `^id bal -god mori` returns Awoken Mori (as opposed to revo, which would be returned by `^id bal mori)
4. You can do e.g. `^id revo 130` to get revo Hades
5. The lookup is better in a lot of ways, and we've been able to remove a lot of manual configuration

## Parts of a query
A query has a few parts:
1. Prefixes (optional) - you can specify 0 or more prefixes. These can include:
    * Attributes - `r` or `rl` or `r/l` etc are supported.
    * Types - `god`, `attacker`, etc are supported
    * Awakenings - `taperes`, `tpa`, etc
    * Rarity - `7*` or `7*b` to refer to the rarity of the card or the rarity of the card's tree's base, respectively
    * Series name or nickname
    * `nonpixel` or `np`
    * Evo types - `base`, `equip`, `revo`, etc
2. The name of the monster (also optional) - if you want, you can specify only prefixes, particularly if one of the prefixes is a series name. But usually you will want to also specify a monster name too. We do some fuzzy matching. The name of a monster could also be an id number.
    * If you specify an id number along with evo type prefixes, the evo type prefixes will still apply.

## Available prefixes
###Attributes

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
###Types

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
###Evolutions

| Meaning            | Tokens                                         |
|--------------------|------------------------------------------------|
| base               | `base`                                         |
| evolved            | `evo`, `evolved`                               |
| ulimate            | `uvo`, `ult`, `ultimate`, `uevo`               |
| super ultimate     | `uuvo`, `uult`, `uultimate`, `uuevo`, `suvo`   |
| transform          | `transform`, `trans`, `transformed`            |
| awoken             | `awoken`, `awo`, `a`                           |
| mega awoken        | `mega`, `mawoken`, `mawo`, `ma`, `mega awoken` |
| reincarnated       | `revo`, `reincarnated`                         |
| super reincarnated | `srevo`, `super`, `sr`, `super reincarnated`   |
| pixel              | `pixel`, `p`, `dot`, `px`                      |
| nonpixel           | `nonpixel`, `np`                               |
###Awakenings

| Meaning         | Tokens                                    |
|-----------------|-------------------------------------------|
| ENHANCEDHP      | `hp+`, `hp`                               |
| ENHANCEDATK     | `atk+`, `atk`                             |
| ENHANCEDRCV     | `rcv+`, `rcv`                             |
| REDUCERED       | `elresr`, `elres`                         |
| REDUCEBLUE      | `elresb`, `elres`                         |
| REDUCEGREEN     | `elresg`, `elres`                         |
| REDUCELIGHT     | `elresl`, `elres`                         |
| REDUCEDARK      | `elresd`, `elres`                         |
| AUTOHEAL        | `autoheal`                                |
| BINDRES         | `unbindable`                              |
| BLINDRES        | `resb`                                    |
| JAMMERRES       | `resj`                                    |
| POISONRES       | `resp`                                    |
| ENHANCEDRED     | `oer`, `oe`                               |
| ENHANCEDBLUE    | `oeb`, `oe`                               |
| ENHANCEDGREEN   | `oeg`, `oe`                               |
| ENHANCEDLIGHT   | `oel`, `oe`                               |
| ENHANCEDDARK    | `oed`, `oe`                               |
| EXTMOVE         | `te`, `finger`                            |
| BINDRECOVERY    | `bindrcv`                                 |
| SKILLBOOST      | `sb`                                      |
| REDROW          | `rowr`, `row`                             |
| BLUEROW         | `rowb`, `row`                             |
| GREENROW        | `rowg`, `row`                             |
| LIGHTROW        | `rowl`, `row`                             |
| DARKROW         | `rowd`, `row`                             |
| TPA             | `tpa`, `pronged`                          |
| SKILLBINDRES    | `sbr`                                     |
| ENHANCEDHEAL    | `htpa`, `oeh`                             |
| MULTIBOOST      | `multi`, `mb`                             |
| DRAGONKILLER    | `dk`, `drk`, `killer`                     |
| GODKILLER       | `gk`, `gok`, `killer`                     |
| DEVILKILLER     | `vk`, `dek`, `killer`                     |
| MACHINEKILLER   | `mk`, `mak`, `killer`                     |
| BALANCEDKILLER  | `bk`, `bak`, `killer`                     |
| ATTACKERKILLER  | `ak`, `aak`, `killer`                     |
| PHYSICALKILLER  | `pk`, `phk`, `killer`                     |
| HEALERKILLER    | `hk`, `hek`, `killer`                     |
| EVOMATKILLER    | `evok`, `a2killer`                        |
| AWOKENKILLER    | `awok`, `a2killer`                        |
| FODDERKILLER    | `enhk`, `a2killer`                        |
| REDEEMKILLER    | `vendork`, `a2killer`                     |
| ENHCOMBO7C      | `7c`                                      |
| GUARDBREAK      | `gb`                                      |
| FUA             | `fua`                                     |
| ENHTEAMHP       | `teamhp`, `thp`                           |
| ENHTEAMRCV      | `teamrcv`, `trcv`                         |
| VDP             | `vdp`                                     |
| EQUIP           | `equip`, `assist`, `eq`                   |
| SUPERFUA        | `sfua`                                    |
| SKILLCHARGE     | `rainbowhaste`, `skillcharge`, `hasteawo` |
| UNBINDABLE      | `unbindable`                              |
| EXTMOVEPLUS     | `te+`, `finger+`                          |
| CLOUDRESIST     | `cloudres`, `cloud`                       |
| TAPERESIST      | `taperes`, `tape`                         |
| SKILLBOOSTPLUS  | `sb+`                                     |
| HP80ORMORE      | `>80`, `highhp`                           |
| HP50ORLESS      | `<50`, `lowhp`                            |
| ELSHIELD        | `elshield`, `elh`, `hel`                  |
| ELATTACK        | `el`                                      |
| ENHCOMBO10C     | `10c`                                     |
| COMBOORB        | `co`, `corb`                              |
| VOICE           | `voice`                                   |
| DUNGEONBONUS    | `dgbonus`, `dgboost`                      |
| REDUCEDHP       | `hp-`                                     |
| REDUCEDATK      | `atk-`                                    |
| REDUCEDRCV      | `rcv-`                                    |
| UNBLINDABLE     | `resb+`, `b+`                             |
| UNJAMMABLE      | `resj+`, `j+`                             |
| UNPOISONABLE    | `resp+`, `p+`                             |
| JAMMERBLESSING  | `jblessing`, `sfj`, `jsurge`              |
| POISONBLESSING  | `pblessing`, `sfp`, `psurge`              |
| REDCOMBOCOUNT   | `ccr`                                     |
| BLUECOMBOCOUNT  | `ccb`                                     |
| GREENCOMBOCOUNT | `ccg`                                     |
| LIGHTCOMBOCOUNT | `ccl`                                     |
| DARKCOMBOCOUNT  | `ccd`                                     |
###Misc

| Meaning   | Tokens             |
|-----------|--------------------|
| chibi     | `chibi`, `mini`    |
| farmable  | `farmable`, `nrem` |
| rem       | `rem`              |
| mp        | `mp`               |
| injp      | `jp`               |
| inna      | `na`               |

## Getting help
If you want help with running `^id` queries, one of the best ways is to run the command `^idhelp <monster id number>` and look at the lists of tokens. The tokens are divided into three classes:
* Prefix tokens
* Name tokens
* Manual tokens

Both name tokens and manual tokens fall into the "name of the monster" category, but manual tokens are treated with higher priority. Reading these reports will make you an expert in no time at all!