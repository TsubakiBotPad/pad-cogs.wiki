The [id configuration doc](https://docs.google.com/spreadsheets/d/1EoZJ3w5xsXZ67kmarLE4vfrZSIIIAfj04HXeZVST3eY/edit#gid=0) is maintained by bot admins to provide some useful manual overrides to the automatic process of configuring `id`. It has several tabs, each of which has a distinct purpose.

## Treenames

Treenames (previously called "basenames") apply the name to **every single card in the tree**. This is what will be used most of the time.

## Nicknames

Nicknames are added to individual cards.

### Examples

* Fixing Winged Dragon because he is in the same tree as Dark Magician Girl: We give a nickname of `winged dragon` both to Winged Dragon (5810) and Winged Dragon equip (5810). (The same nickname is used in both cases; the modifier will be used to look up the equip.)
* `alb` and `acc` are given as nicknames for Awoken Liu Bei and Awoken Cao Cao, respectively, since these abbreviations refer to the specific evos in the trees. Note, however, that this comes at a price: queries like `base alb` cannot be resolved.

### Counterexamples

* BGoemon should NOT be added as a nickname for Beach Goemon. This should be a treename, even though his tree contains only one member. This is because if he ever got an evo, we would want to do things like `base bgoemon`, `equip bgoemon`, etc.
* In the above example, we would NOT add `equip winged dragon` as a nickname, because `equip` is a modifier. We just add `winged dragon` as the nickname, and allow `equip` to function normally as a modifier in the search.