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
    * `nonpixel` or `np` or `nonchibi` or `nc`
    * Evo types - `base`, `equip`, `revo`, etc
2. The name of the monster (also optional) - if you want, you can specify only prefixes, particularly if one of the prefixes is a series name. But usually you will want to also specify a monster name too. We do some fuzzy matching. The name of a monster could also be an id number.
    * If you specify an id number along with evo type prefixes, the evo type prefixes will still apply.

## Available prefixes
We [plan to make more user-friendly documentation](https://github.com/TsubakiBotPad/pad-cogs/issues/424), but for now see [this Python file](https://github.com/TsubakiBotPad/pad-cogs/blob/master/dadguide/token_mappings.py). The things in parentheses are the prefixes.

## Getting help
If you want help with running `^id` queries, one of the best ways is to run the command `^idhelp <monster id number>` and look at the lists of tokens. The tokens are divided into three classes:
* Prefix tokens
* Name tokens
* Manual tokens

Both name tokens and manual tokens fall into the "name of the monster" category, but manual tokens are treated with higher priority. Reading these reports will make you an expert in no time at all!