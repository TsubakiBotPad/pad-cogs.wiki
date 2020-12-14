## Manual integration tests on modification
1. Padinfo (uses everything)
    * check `^id` (all tabs)
        * evos tab including a card with an evo gem showing that evo gem's used-in cards
            * `^id uuvo typhon` should be typhon ana
            * `^id revo typhon` should be dx typhon, 3908
        * scroll buttons in both evo and number mode
    * Check awakening-restricted latents
        * Yoh Asakura (6184) does not have absorb pierce latent from SA
        * Revo parv (3243) - multiple latents work (sorting doesn't break)
2. Padglobal (uses monsters)
    * check `^which`, including:
        * `^which odindra` (mp card)
        * `^which tornado holy dragon` (farmable)
        * `^which creuse` (uncontroversial)
    * check `^padglobal addwhich`
3. Padevents (uses events)
    * check `^eventsna`
4. Padsearch (uses monsters)
    * check `^search`
        * `^search farmable shuffle` as of 2020-10-30 returned 12 results