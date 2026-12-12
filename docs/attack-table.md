# Attack table research

The research behind Attack Table's numbers: how a melee or ranged attack becomes a miss, dodge, parry, glancing blow, block, crit or hit, and how a monster's swing at you is decided. It covers WoW Classic (patch 1.12 rules, which Classic Era follows) and what WoW Forever changes. Every formula the addon uses is here, with its source.

Each claim is marked by how sure it is:

| Mark | Meaning |
|---|---|
| **Blizzard** | Stated by Blizzard: in the Classic bug-report forum, or in Forever patch notes, development notes, hotfixes or known-issues posts |
| **Measured** | Confirmed by logged player tests |
| **Estimate** | A best fit to logged data; Blizzard never gave the number |
| **Datamined** | Read from the game client's data or interface files, not tested in play |
| **Simulator** | Encoded in a simulator; the text says which |
| **Not confirmed** | A single or weak source, or general Classic knowledge without a source; the text says why |

The main Classic source is the classic-warrior wiki's [Attack table](https://github.com/magey/classic-warrior/wiki/Attack-table) page, which combines Blizzard's answers in the Classic bug-report forum with more than 150,000 logged test swings. Its formulas come from old wowwiki edits by a player called Beaza, confirmed by the wiki authors' own logs. The Forever results come from the sources in [Sources](#sources) and from the author's own combat logs, described in [Forever logs](#forever-logs).

## How one swing is decided

An automatic swing (a "white hit") is one roll from 0 to 100. The possible results are stacked in this order, and the roll lands in exactly one band:

1. Miss
2. Dodge
3. Parry
4. Glancing blow
5. Block
6. Critical hit
7. Ordinary hit (whatever is left)

The order and the one-roll design are **Not confirmed**: general Classic knowledge; the wiki page lists the chances but not the order.

Because it is one roll, the bands push each other off the table. If miss, dodge, parry, glancing and block already fill 60% of it, only 40% is left for crits and hits, so crit chance above 40% does nothing on white hits. That limit is the **crit cap**, and it is what the addon's bar shows.

**Behind the target**, monsters cannot parry or block. Dodge still happens from behind. **Not confirmed** as a stated rule, but a dual-wield test from behind logged 0 parries and 0 blocks in 48,445 swings (**Measured**, [Attack table](https://github.com/magey/classic-warrior/wiki/Attack-table)). In Forever, monsters can wrongly parry and block from behind when you stand very close (**Blizzard**, [known issues, October 1](https://us.forums.blizzard.com/en/wow/t/2352687/6)).

## Weapon skill and defense

Every result depends on the gap between your **weapon skill** and the target's **defense**:

- Your weapon skill rises as you use a weapon, up to your level × 5 (300 at level 60). Gear and racials can add more.
- A monster's defense is its level × 5, so a level 63 raid boss has 315.
- Raid bosses count as level 63, which is "+3 levels" for a level 60 player.

The formulas below use `TargetLevel*5` for the target's defense and `AttackerSkill` for your weapon skill.

## Miss

| Situation | Miss chance | Mark |
|---|---|---|
| Target 3 levels higher, one weapon | 8% | **Blizzard** |
| Gap of 10 or less | `5% + (TargetLevel*5 - AttackerSkill) * 0.1%` | **Measured** |
| Gap of 11 or more | `5% + (TargetLevel*5 - AttackerSkill) * 0.2%` | **Measured** |
| Target below level 10 | Normal chance × (target level ÷ 10) | **Measured** |
| Dual wielding, white swings | Normal chance + 19% | **Measured** |

**The 9% hit cap in Classic:** when the target's defense is more than 10 above your weapon skill, the first 1% of hit from gear or talents does nothing (**Blizzard**). Against a raid boss with 300 skill, you need 9% hit to never miss with one weapon, not 8%.

**Forever removes this.** At 1% hit against +3 targets, 300 of 4,259 attacks missed (7.04%), where Classic predicts 8% (**Measured**, summarized in [gunba CORE-001](https://github.com/gunba/wow-forever-sim/blob/forever/docs/uncertainties.md#core-001)). Forever's one-weapon boss hit cap is 8%.

**Weapon skill closes the gap.** With 305 skill the gap to 315 is 10, so the steeper formula and the 1% penalty both stop applying, and miss falls to 6% (**Blizzard** that the penalty goes away; **Measured** for the 6%).

**Dual wielding** raises the boss miss chance to 27% (8% + 19%). One test needed 28% hit to reach 0 misses: 27% hit still missed 1.01% of 48,445 swings, and 28% hit missed none of 5,398 (**Measured**). An older theory, that dual wielding gives 80% of the normal chance plus 20%, was disproved by this test.

**Forever keeps the +19%.** A dual-wielding Rogue at levels 13 to 19, with 0 to 2% hit, missed 2,151 of 9,187 white swings at monsters from 6 levels below to 3 above; Classic's rule, swing by swing, predicts 2,139 (**Measured**, [Forever logs](#forever-logs), November 13–17). Level 60 against a boss is untested.

## Dodge

| Situation | Dodge chance | Mark |
|---|---|---|
| Same-level monster | 5%, plus 0.5% per level higher | **Blizzard** |
| Boss (+3 levels) | 6.5% | **Blizzard** |
| Any monster | `5% + (TargetLevel*5 - AttackerSkill) * 0.1%` | **Measured** |
| Monster below level 10, Forever | The above × (monster level ÷ 10) | **Measured**, [Forever logs](#monsters-below-level-10) |

With 305 skill, a boss dodges 6% instead of 6.5%. In Forever, some items and a flask reduce your chance to be dodged (see [What WoW Forever changes](#what-wow-forever-changes)); the addon subtracts the game's expertise value.

## Parry

| Situation | Parry chance | Mark |
|---|---|---|
| Boss (+3 levels), from the front | 14% | **Blizzard** |
| Same-level monster, from the front | About 5% (4.97% in 7,044 swings) | **Measured** |
| Monster below level 10, Forever | About 5% × (monster level ÷ 10) | **Measured**, [Forever logs](#monsters-below-level-10) |

No source gives a formula for parry between these points. The addon uses the dodge formula there (**Not confirmed**).

## Block

| Situation | Block chance | Mark |
|---|---|---|
| Monster, from the front | `MIN(5%, 5% + (TargetLevel*5 - AttackerSkill) * 0.1%)`, never above 5% | **Measured** |
| Monster below level 10, Forever | The above × (monster level ÷ 10) | **Measured**, [Forever logs](#monsters-below-level-10) |

The wiki authors expected bosses to block 6.5% like dodge, but measured about 5%. A blocked attack still does damage, reduced by the shield's block value.

## Glancing blows

A glancing blow is a white hit that does reduced damage. Only automatic swings can glance, never abilities:

`GlancingChance = 10% + (TargetLevel*5 - MIN(AttackerLevel*5, AttackerSkill)) * 2%` (**Measured**)

| Target level | Chance to glance | Damage lost per glancing blow |
|---|---|---|
| Same level | 10% | 5% |
| +1 | 20% | 5% |
| +2 | 30% | 15% |
| +3 (boss) | 40% | 35% |

**Weapon skill doesn't change how often you glance.** It can't count above level × 5 here, so 305 skill still glances 40% of the time against a boss.

**Below your level:** no Blizzard statement or measurement. wowsims and gunba's Forever simulator use the formula as it is, so a target one level lower glances 0% ([wowsims `target.go` L327](https://github.com/wowsims/classic/blob/7779ebbf79dc7f1341e6ab939b28a3402c9a730a/sim/core/target.go#L327)); lovelaced's simulator keeps 10% for every lower level ([`model.rs` L116-122](https://github.com/lovelaced/forever-sim/blob/4e162794a91a5ad2b0c9d0bdd246ad06e16ca515/src/model.rs#L116-L122)). Both are **Simulator**. The author's Forever logs fit the formula as it is, including against monsters one level lower (see [Forever logs](#forever-logs)); the addon uses it.

**Weapon skill does change how much a glance costs.** The damage lost comes from this formula for melee classes (**Measured**):

```
Low end:  1.3 - 0.05 * (defense - skill), at most 0.91
High end: 1.2 - 0.03 * (defense - skill), at least 0.2, at most 0.99
Damage dealt = average of the two
```

| Defense minus skill | Damage lost per glance | Miss chance | Hit needed to never miss |
|---|---|---|---|
| 15 (boss, 300 skill) | 35% (measured 35.12%) | 8.0% | 9.0% |
| 13 | 27% (measured 26.74%) | 7.6% | 8.2% |
| 11 | 19% | 7.2% | 7.4% |
| 10 (boss, 305 skill) | 15% (measured 14.82%) | 6.0% | 6.0% |
| 5 | 5% (measured 4.96%) | 5.5% | 5.5% |
| 0 | 5% | 5.0% | 5.0% |

**Forever:** Blizzard lists the glancing chance as correct at all levels, but the damage lost per glance as wrong against higher-level targets (**Blizzard**, [known issues](https://us.forums.blizzard.com/en/wow/t/2352687)). One Forever test measured about 24.6% lost per glance against +3 targets instead of 35% (**Measured**, [gunba CORE-001](https://github.com/gunba/wow-forever-sim/blob/forever/docs/uncertainties.md#core-001)). No fix had been announced as of the [November 6 hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-november-6-2026). In Forever the addon shows the game's own glancing chance and damage lost (see [How the addon reads your stats](#how-the-addon-reads-your-stats)); in Classic Era it uses the formulas above.

## Critical hits

| Rule | Mark |
|---|---|
| Crit chance falls by 1% per level the target is above you, so 3% against a boss | **Blizzard** |
| Weapon skill above level × 5 does not raise crit chance against monsters | **Measured** |
| Against targets 3 or more levels above, crit from "auras" is reduced by a further flat amount | **Blizzard** that it exists |
| That amount is 1.8% | **Estimate**, from more than 60,000 hits |

**Formulas** (**Measured**):

```
BaseAttackRating = MIN(PlayerLevel*5, AttackRating)

BaseAttackRating below the monster's defense:
    CritChance = YourCrit + (BaseAttackRating - TargetDefense) * 0.2%
BaseAttackRating at or above the monster's defense:
    CritChance = YourCrit + (BaseAttackRating - TargetDefense) * 0.04%
```

### The boss reduction (the 1.8%)

**What counts as aura crit:** talents (Cruelty, Axe Specialization), gear with an `Equip:` line that gives crit, buffs (Leader of the Pack, Songflower Serenade) and consumables (Elixir of the Mongoose). Crit from Agility does not count, and neither does a class's base crit (**Measured**, magey's [Crit aura suppression](https://github.com/magey/classic-warrior/wiki/Crit-aura-suppression)). With 1% aura crit, two tests of 5,552 and 5,935 attacks found 3.7% and 4.0% total reduction: the 3% for levels plus roughly the whole 1%, which fits "1.8%, or all of your aura crit if less". One of the tests was a Hunter's Auto Shot, so the reduction applies to ranged attacks too.

**Total loss against a boss:** with at least 1.8% aura crit, a boss takes about 4.8% off the crit on your character sheet: 3% for levels and 1.8% for auras.

**Forever keeps it:** 5.19% crit observed against 5.61% expected with the reduction (**Measured**, [gunba CORE-001](https://github.com/gunba/wow-forever-sim/blob/forever/docs/uncertainties.md#core-001)). Whether Forever's Ruthless racial (+1% crit) and its crit rating on gear count as aura crit is untested.

The addon works out your aura crit by subtraction: sheet crit, minus crit from Agility, minus base crit.

**Base crit per class**, the crit a class has with zero Agility (**Simulator**, [wowsims `base_stats.go` L84-130](https://github.com/wowsims/classic/blob/7779ebbf79dc7f1341e6ab939b28a3402c9a730a/sim/core/base_stats.go#L84-L130); gunba copies it for Forever; no measured or datamined source):

| Class | Base melee crit |
|---|---|
| Warrior, Rogue, Hunter | 0% |
| Paladin | 0.7% |
| Druid | 0.9% |
| Shaman | 1.7% |
| Warlock | 2.0% |
| Priest | 3.0% |
| Mage | 3.2% |

**Agility for 1% crit in Forever**, by class and level (**Datamined**: the client's `PlayerExpectedStat` table, [wago.tools, build 1.60.1.70450](https://wago.tools/db2/PlayerExpectedStat?build=1.60.1.70450), unchanged in [build 70755](https://wago.tools/db2/PlayerExpectedStat?build=1.60.1.70755); gunba's [CORE-011](https://github.com/gunba/wow-forever-sim/blob/forever/docs/uncertainties.md#core-011) reports the same level-60 values). The addon uses it only when the game cannot report crit from Agility directly, and interpolates between the columns.

| Class | Level 10 | 20 | 30 | 40 | 50 | 60 |
|---|---|---|---|---|---|---|
| Warrior | 5.2 | 7.8 | 10.4 | 13.2 | 16.4 | 20.0 |
| Paladin | 5.8 | 8.1 | 10.7 | 13.5 | 16.5 | 19.8 |
| Hunter | 6.8 | 15.2 | 24.0 | 33.0 | 42.7 | 52.9 |
| Rogue | 3.5 | 8.1 | 13.0 | 18.0 | 23.4 | 29.0 |
| Priest | 11.0 | 12.5 | 14.0 | 15.5 | 17.5 | 20.0 |
| Shaman | 7.3 | 9.4 | 11.5 | 13.9 | 16.7 | 19.7 |
| Mage | 12.2 | 13.3 | 14.5 | 16.1 | 17.8 | 19.5 |
| Warlock | 7.7 | 9.7 | 12.0 | 14.3 | 17.0 | 20.0 |
| Druid | 6.3 | 8.8 | 11.2 | 13.9 | 16.8 | 20.0 |

The level-60 values match RankedBoost's [Agility page](https://rankedboost.com/world-of-warcraft/forever/stats/agility/): 20 Agility per 1% for most classes, 29 for Rogues and 53 for Hunters. No per-level table was found for Classic Era, where the addon relies on the game's own value.

## Special attacks ("yellow" attacks)

Abilities such as Heroic Strike, Mortal Strike, Bloodthirst, Sinister Strike and Stormstrike follow different rules (**Not confirmed**: general Classic knowledge; the wiki tested white hits only):

- They can't glance.
- The dual-wield miss penalty doesn't apply, so their miss chance is the one-weapon one.
- Miss, dodge, parry and block are rolled first. A second, separate roll then decides whether a hit crits, so abilities have no crit cap. The addon shows their crit as a share of the hits.

Some abilities break these rules: some can't be dodged, parried or blocked (Overpower in Classic); spells cast by melee classes (shocks, Flametongue, and in Classic every Judgement except Judgement of Command, a melee attack) use the spell table instead; in Forever, Judgement counts as a ranged attack since November 11, using the ranged hit chance and no longer triggering effects that need a melee attack, except Judgement of Command, a melee attack again since November 13 (**Blizzard**, [hotfixes](https://worldofwarcraft.blizzard.com/en-us/news/24315281/wow-forever-hotfixes-november-9-2026)); extra automatic swings (Windfury, Sword Specialization) use the white table.

## Ranged attacks

The sources disagree on two points: whether monsters dodge ranged attacks, and whether Auto Shot's crit is part of one roll (and so can be pushed off) or a second roll.

| Source | Results | Crit | Mark |
|---|---|---|---|
| [forever-hunter wiki, Ranged Attack Table](https://github.com/classic-hunter/forever-hunter/wiki/Ranged-Attack-Table) (October 29, 2026) | Miss, block (front only), crit, hit; no dodge, parry or glancing | A second roll for all ranged attacks, so no crit cap | **Not confirmed**: "based on established Classic mechanics and Hunter testing", no logs shown |
| [wowsims `spell_outcome.go` L533-553](https://github.com/wowsims/classic/blob/7779ebbf79dc7f1341e6ab939b28a3402c9a730a/sim/core/spell_outcome.go#L533-L553), and gunba's Forever fork the same | Miss (no two-weapon penalty), block from the front | A second roll | **Simulator** |
| [lovelaced `combat.rs` L122-195](https://github.com/lovelaced/forever-sim/blob/4e162794a91a5ad2b0c9d0bdd246ad06e16ca515/src/engine/combat.rs#L122-L195) | Auto Shot: miss, dodge, block, crit, hit; no parry or glancing | Auto Shot one roll (crit cap); shots a second roll | **Simulator** |

Ranged miss uses the melee formulas with ranged weapon skill. Classic's hit suppression applies to ranged attacks; whether Forever removed it for them is **Not confirmed** ([gunba CORE-001](https://github.com/gunba/wow-forever-sim/blob/forever/docs/uncertainties.md#core-001) says the ranged scope is not established). No measured ranged results were found.

The addon follows the majority: no dodge (editable from 0%), no parry or glancing, block from the front, and crit as a second roll. Wands are not covered: their shots are spells.

## Monsters' attacks on you

A monster's white swing at you is one roll, in this order: miss, dodge, parry, block, crit, crushing blow, hit (**Simulator**: wowsims [`spell_outcome.go` L631-647](https://github.com/wowsims/classic/blob/7779ebbf79dc7f1341e6ab939b28a3402c9a730a/sim/core/spell_outcome.go#L631-L647); gunba and lovelaced the same). A **crushing blow** does 150% damage. Enough miss, dodge, parry and block pushes crushing blows and then crits off the end; tanks call that "uncrushable". Shield Block (+75% block) and Holy Shield (+30% block in Forever) exist for this.

Your **defense** is a skill, like weapon skill, that rises as monsters hit you. The gap below is the monster's weapon skill (its level × 5) minus your defense. The formulas are in Forever's character-sheet code ([`Camelot/PaperDollFrameStats.lua` L57-82](https://github.com/Gethe/wow-ui-source/blob/ca8368f2f2380cbe696854f7f2646387c278a61b/Interface/AddOns/Blizzard_UIPanels_Game/Camelot/PaperDollFrameStats.lua#L57-L82), build 70532; **Datamined**: Blizzard's model, defined but not called by anything in that build).

| Result | Chance | Mark |
|---|---|---|
| Miss | `5% - gap * 0.04%` | **Datamined**; fits the [Forever logs](#forever-logs) |
| Dodge, parry, block | Your own chance from the character sheet, minus `0.04%` per point the monster's skill is above your level × 5 | **Simulator** for the adjustment, which is not in Blizzard's code; fits the Forever logs |
| Crit, Classic | `5% + gap * 0.04%`; enough defense makes you immune (440 at level 60 against a +3 boss) | **Datamined**, the same formula; **Not confirmed** for Classic itself: community wikis (wowwiki and vanilla-wow fandom, "Critical strike" and "Defense"), sourcing unclear. Both Forever simulators assume it (**Simulator**: [gunba `target.go`](https://github.com/gunba/wow-forever-sim/blob/forever/sim/core/target.go), [lovelaced `enemies.toml`](https://github.com/lovelaced/forever-sim/blob/main/data/base/enemies.toml)) |
| Crit, Forever | Since December 1, 2026: monsters of level 10 and up crit you about 4% of the time, about a fifth below the Classic formula, and defense still lowers it; monsters below level 10 almost never crit. Raid bosses crit players who are not tanking about 5% of the time, and tanks 0 to 4.5%. Before December 1: about 0.2% while the gap was under 10, about 1 to 2% from 10 up | **Measured**, [Monster crits since December 1](#monster-crits-since-december-1) and [Public raid logs](#public-raid-logs), from a server change Blizzard has not announced. Earlier rates: [Monsters rarely crit](#monsters-rarely-crit) |
| Crushing blow | `gap * 2% - 15%`, only when the gap is 15 or more; defense counts only up to your level × 5 | **Datamined**, and **Measured** in [Forever logs](#monsters-rarely-crit): none below a gap of 15, 20 against 26.6 predicted from 15 to 19. 15% from a boss at level 60, none from +2; lovelaced's simulator gives +2 monsters 5% |

**Abilities** never crush, and their crit is a second roll on the hits (**Simulator**, lovelaced). **From behind**, players are assumed to dodge but not parry or block (**Not confirmed**; lovelaced assumes it).

**Example:** a level 60 warrior with 400 defense against a level 63 boss has a gap of −85: miss 8.4%, crushing 15%, and in Classic crit 1.6%. The ordinary-hit slice is whatever is left after the warrior's own dodge, parry and block.

## Measured results

### Classic

White hits only, from the [Attack table](https://github.com/magey/classic-warrior/wiki/Attack-table) page (**Measured**). Averages are weighted by number of swings.

| Target | Swings | Hit | Crit | Miss | Parry | Dodge | Block | Glancing | Damage lost per glance |
|---|---|---|---|---|---|---|---|---|---|
| Same level | 7,044 | 61.13% | 8.21% | 5.20% | 4.97% | 5.30% | 5.11% | 10.09% | ~5.03% |
| +1 level | 2,000 | 55.20% | 2.25% | 6.00% | 5.75% | 5.95% | 4.55% | 20.30% | ~4.85% |
| +2 levels | 1,999 | 45.27% | 1.75% | 6.20% | 6.55% | 5.70% | 5.30% | 29.21% | ~14.19% |
| +3 levels | 31,779 | 22.20% | 4.42% | 7.81% | 13.97% | 6.29% | 4.94% | 40.36% | ~35.12% |
| +3, +2 skill | 1,200 | 24.75% | 3.50% | 7.83% | 12.17% | 5.17% | 3.42% | 43.17% | ~26.74% |
| +3, +5 skill | 28,063 | 21.27% | 7.80% | 5.99% | 13.49% | 6.04% | 5.13% | 40.28% | ~14.82% |
| +3, two weapons, 27% hit, behind | 48,445 | 30.60% | 21.81% | 1.01% | 0% | 6.43% | 0% | 40.15% | ~35.02% |
| +3, two weapons, 28% hit, behind | 5,398 | 31.70% | 22.05% | 0% | 0% | 6.58% | 0% | 39.68% | ~35.23% |

The wiki also lists a "+3, +9 skill" result filed as one weapon with an 18.93% miss rate. That fits a dual-wielding rogue (the 19% penalty), not one weapon, and the page doesn't explain it, so it is left out.

### Forever logs

The author's own combat logs from WoW Forever, written by the game with `/combatlog` and read with a script; no game memory or files were changed. Each line of the log gives the attacker's and target's level, so every swing at a monster of known level can be compared with the formulas above. Attack Table's stat snapshots, saved at the start of each fight, give the character's weapon skill, hit, crit and defense at that moment (**Measured** throughout this section).

| Logs | Builds | What they hold |
|---|---|---|
| November 4–6, 2026 (13 logs) | 1.60.1.70790 | Two characters with one weapon, levels 1–8: 1,366 white swings at monsters of known level. Every player in view: 27,155 white swings at monsters |
| November 6–9, 2026 (18 logs) | 1.60.1.70840 and 70862 | Five characters at levels 1–13: 2,027 white swings at monsters and 2,458 monster white swings at them. Every player in view: 18,811 landed monster swings at players |
| November 6–12, 2026 (36 logs, including the 18 above) | 1.60.1.70840, 70862, 70888 (the November 10 client) and 70938 (November 12) | Five characters at levels 1–17: 8,931 monster white swings of known level at them, used in [Monsters rarely crit](#monsters-rarely-crit). Every player in view: 35,165 landed monster swings at players |
| November 13–17, 2026 (12 logs) | 1.60.1.70938 and 70959 (first seen November 17) | A dual-wielding Rogue at levels 13–19: 9,187 white swings at monsters of known level. A Warrior, a Shaman and a Priest with one weapon, levels 8–20: 2,480 white swings. Every player in view: 14,549 landed monster swings at players, 36 crits |
| November 18–22, 2026 (10 logs) | 1.60.1.70959 and 71037 (first seen November 20) | A Shaman and a Priest with one weapon, levels 13–18: 639 white swings at monsters of known level. Three characters at levels 13–18: 1,478 monster white swings of known level at them. Every player in view: 19,836 landed monster swings at players, 44 crits |
| November 22–23, 2026 (6 logs) | 1.60.1.71037 | A Shaman, a Warrior and a Mage, levels 16–23: 2,022 monster white swings of known level at them, monster levels 10 to 25. Every player in view: 7,151 landed monster swings at players, 28 crits |
| November 22 to December 12, 2026 (41 logs) | 1.60.1.71037 to 71346 | Six characters at levels 1–30, a new Druid among them: 13,013 monster white swings of known level at them from November 28, the oldest stat snapshot left in the save file. Every player in view: 132,615 landed monster swings at players and 22,044 at pets; 13,802 monster spell and ranged hits on players and pets. Used in [Monster crits since December 1](#monster-crits-since-december-1) |

#### Your swings

Predicted values add up the formulas swing by swing, using the character's weapon skill at that moment.

| Result | November 4–6, predicted | Logged | November 6–9, predicted | Logged | November 13–17, one weapon, predicted | Logged |
|---|---|---|---|---|---|---|
| White swings | | 1,366 | | 2,027 | | 2,480 |
| Miss | 34.1 | 36 | 55.4 | 58 | 113.0 | 100 |
| Dodge, with the below-level-10 rule | 38.9 | 34 | 63.2 | 56 | 110.4 | 107 |
| Parry, with the same rule | 36.8 | 41 | 49.2 | 47 | 124.0 | 114 |
| Block, with the same rule | 35.6 | 34 | 48.6 | 33 | 106.0 | 87 |
| Glancing | 190.1 | 181 | 87.7 | 90 | 158.2 | 118 |
| Crit | 66.3 | 69 | 149.7 | 165 | 141.4 | 151 |
| Crit damage | 2× | 2.00× | | | | |

Everything fits except blocks in the later logs, 33 against 48.6, for a reason the logs do not show; blocks also ran low in the earlier logs from other players (below), and again in the November 13–17 logs, 87 against 106. Those logs also show fewer glancing blows than the formula, 118 against 158 for the one-weapon characters and 745 against 940 for the dual-wielding Rogue, whose prediction uses the main hand's skill for both hands. The earlier logs matched the formula, and the cause is not known: snapshots taken at the start of a fight may lag the weapon skill gained during it. Characters' weapon skill often lagged behind the most their level allowed, which is why glancing shows up even against lower-level monsters.

#### Monsters below level 10

Below level 10, monsters dodge, parry and block less, in step with their level, just as they cause fewer misses. The Classic sources give this rule for miss only. Every player's white swings at monsters in the first 13 logs, where the log gives the monster's level (other players' hit and weapon skill are unknown, so this shows the trend, not exact chances):

| Monster level | Swings | Miss | Dodge | Parry | Block | 5% × level ÷ 10 |
|---|---|---|---|---|---|---|
| 1 | 2,090 | 0.0% | 0.3% | 0.2% | 0.7% | 0.5% |
| 2 | 1,535 | 0.7% | 0.9% | 1.4% | 1.4% | 1.0% |
| 3 | 2,234 | 1.3% | 1.4% | 1.7% | 1.2% | 1.5% |
| 4 | 1,451 | 2.3% | 2.0% | 2.8% | 2.6% | 2.0% |
| 5 | 1,036 | 0.9% | 1.6% | 2.4% | 2.1% | 2.5% |
| 6 | 1,461 | 2.9% | 2.4% | 3.1% | 2.4% | 3.0% |
| 7 | 1,267 | 4.1% | 3.0% | 3.2% | 2.8% | 3.5% |
| 8 | 599 | 3.8% | 4.2% | 4.3% | 3.8% | 4.0% |
| 9 | 160 | 4.4% | 6.2% | 1.9% | 6.9% | 4.5% |
| 10 | 208 | 8.2% | 8.2% | 6.2% | 3.4% | 5.0% |

| Totals, levels 1 to 9 (11,833 swings) | Miss | Dodge | Parry | Block |
|---|---|---|---|---|
| Logged | 206 | 205 | 243 | 226 |
| With the rule | 234 | 234 | 234 | 234 |
| A flat 5% | 592 | 592 | 592 | 592 |

The rule still held after the November 6 client update: every player's 937 white swings at monsters of logged level 1 to 9 in the first five later logs gave 22 misses, 19 dodges, 25 parries and 11 blocks, where the rule predicts 23 of each and a flat 5% 47. Blocks ran low, 11 against 23. In the later logs, one character's swings at monsters of levels 1–5 were dodged 0.5% of the time, against 4.8% without the rule and 1.4% with it. The rule stops at level 10.

**Parry by level gap** (the November 4–6 logs, raw counts). These mostly follow the monster's own level, as above, rather than the gap:

| Monster level compared with you | Shaman swings | Shaman parries | Warrior swings | Warrior parries |
|---|---|---|---|---|
| 1 lower | 130 | 1 | 244 | 4 |
| Same | 221 | 9 | 225 | 7 |
| 1 higher | 137 | 2 | 57 | 3 |
| 2 higher | 133 | 14 | 25 | 0 |

**Front or behind:** the log shows this for landed swings, from the attacker's and monster's positions and the monster's facing. It gives no positions for parries or other avoided swings, so those take theirs from the nearest landed swings. Where the swings on both sides put the attacker more than 120° off the monster's nose, 3 of 226 swings were parried, about what a monster's front gives at those levels. A looser count, using any landed swing within 2.5 seconds, finds 26 parries and 27 blocks in 2,090 swings from behind. Five logs from November 6 and 7 give a stronger hint: 5 parries where both neighbouring swings were from behind, against 51 landed swings there, when a monster's front would give about 2; the looser count finds 9 parries and 6 blocks in 459 swings. All of this fits Blizzard's bug report that monsters can parry and block from behind, but none of it pins down the moment of the parry (**Not confirmed**).

**Damage lost per glance** fits the formula once monster armor is taken out (181 glances, the November 4–6 logs; armor removed with Classic's armor formula using each monster's logged armor):

| Target defense minus weapon skill | Glances | Formula | Logged, corrected for armor |
|---|---|---|---|
| Under 5 | 59 | 5.0% | 4.6% |
| 5 to 9 | 57 | 5.8% | 2.9% |
| 10 to 14 | 53 | 20.2% | 19.3% |
| 15 or more | 12 | 50.7% | 46.3% |

#### Monsters' swings at you

Monster misses, your dodge, parry and block against them, and crushing blows all fit the formulas in [Monsters' attacks on you](#monsters-attacks-on-you). For a warrior with a shield, over 1,015 swings: miss 5.8% logged against 5.4% predicted, dodge 7.5% against 7.9%, parry 4.6% against 5.4%, block 6.8% against 6.0%. Crushing blows: 4 where 6.9 were expected, all on a character whose defense lagged.

#### Monsters rarely crit

**These rates held until November 30, 2026.** Since December 1, monsters of level 10 and up crit close to Classic's rate; see [Monster crits since December 1](#monster-crits-since-december-1).

Forever's monsters crit far less often than Classic's formula, at every defense gap seen so far. All 36 logs from November 6 to 12 (builds 70840 to 70938), monster levels 1 to 38 hitting the author's characters of levels 1 to 17. The gap is worked out per swing: the monster's level × 5 minus the character's defense from the latest snapshot, counting defense only up to level × 5 as the crushing rule does. "Classic predicts" uses `5% + gap * 0.04%` on every swing.

| Gap | Swings | Crits | Classic predicts | Crushing blows | Crushing predicted |
|---|---|---|---|---|---|
| Under 5 | 7,881 | 8 | 375 | 0 | 0 |
| 5 to 9 | 791 | 3 | 42 | 0 | 0 |
| 10 to 14 | 134 | 1 | 7 | 0 | 0 |
| 15 to 19 | 31 | 0 | 2 | 2 | 6 |
| 20 to 24 | 11 | 2 | 0.6 | 4 | 3 |
| 25 and up | 83 | 2 | 7 | 71 | Nearly every landed swing (81) |

The 12 logs from November 13 to 17 (builds 70938 and 70959), monster levels up to 26 hitting the author's characters of levels 8 to 20, measured the same way:

| Gap | Swings | Crits | Classic predicts | Crushing blows | Crushing predicted |
|---|---|---|---|---|---|
| Under 5 | 6,429 | 9 | 306 | 0 | 0 |
| 5 to 9 | 648 | 3 | 34 | 0 | 0 |
| 10 to 14 | 266 | 0 | 15 | 0 | 0 |
| 15 to 19 | 113 | 1 | 6 | 18 | 21 |
| 20 to 24 | 5 | 0 | 0.3 | 1 | 1.2 |
| 25 and up | 52 | 0 | 3 | 17 | 21 |

The 10 logs from November 18 to 22 (builds 70959 and 71037), monster levels 9 to 23 hitting the author's characters of levels 13 to 18, measured the same way:

| Gap | Swings | Crits | Classic predicts | Crushing blows | Crushing predicted |
|---|---|---|---|---|---|
| Under 5 | 1,016 | 1 | 47 | 0 | 0 |
| 5 to 9 | 131 | 1 | 7 | 0 | 0 |
| 10 to 14 | 133 | 3 | 7 | 0 | 0 |
| 15 to 19 | 157 | 1 | 9 | 21 | 28 |
| 20 to 24 | 17 | 0 | 1 | 3 | 4.4 |
| 25 and up | 24 | 0 | 1.5 | 15 | 12.5 |

The 6 logs from November 22 and 23 (build 71037), monster levels 10 to 25 hitting a Shaman at levels 18 to 20, a Warrior at 21 to 23 and a Mage at 16 and 17, measured the same way. The Mage's last swings, from level 24 and 25 monsters, use a snapshot from an hour earlier at level 16; defense counts only up to level × 5 either way, so their gap is 45 or more:

| Gap | Swings | Crits | Classic predicts | Crushing blows | Crushing predicted |
|---|---|---|---|---|---|
| Under 5 | 1,783 | 4 | 83 | 0 | 0 |
| 5 to 9 | 98 | 1 | 5 | 0 | 0 |
| 10 to 14 | 87 | 0 | 5 | 0 | 0 |
| 15 to 19 | 42 | 0 | 2.4 | 6 | 7.5 |
| 20 to 24 | 0 | 0 | 0 | 0 | 0 |
| 25 and up | 12 | 0 | 0.8 | 4 | 9.1 |

- **Under a gap of 10:** 11 crits in 6,734 landed swings, 0.16% (95% range 0.08% to 0.29%). At Classic's 5% there would be about 420. The crit flag is read correctly: players' own crits are 7% of their landed swings in the same logs, and crushing blows appear.
- **Under a gap of 10, November 13 to 17:** 12 crits in 5,053 landed swings, 0.24%, close to the earlier rate. November 18 to 22: 2 crits in 929 landed swings, 0.22%, where Classic predicts about 54. November 22 and 23: 5 crits in 1,582 landed swings, 0.32% (95% range 0.10% to 0.74%), where Classic predicts about 88. Across all four sets: 30 crits in 14,298 landed swings, 0.21% (95% range 0.14% to 0.30%).
- **From 10 up:** 5 crits in 259 swings, 1.9% (95% range 0.6% to 4.5%), where Classic predicts about 17. The November 13 to 17 logs add 1 crit in 290 landed swings, where Classic predicts about 24, so the two sets together give 6 in 549, 1.1% (95% range 0.4% to 2.4%). Fewer than 6 would happen about once in 1,200 tries at Classic's rate, so the Classic formula overstates crits here too, by about three times. The November 18 to 22 logs add 4 crits in 261 landed swings, 1.5%, where Classic predicts about 19, for 10 in 810 across all three sets, 1.2% (95% range 0.6% to 2.3%). The November 22 and 23 logs add 0 crits in 135 landed swings, where Classic predicts about 8 (0 would happen about 3 times in 10,000 at Classic's rate), for 10 in 945 across all four sets, 1.1% (95% range 0.5% to 1.9%). The two crits at 25 and up came from level 36 and 38 monsters hitting a level 17 Warrior, a gap of 100 or more, where Classic gives over 9%.
- **No hidden crits:** of 5,753 unflagged plain hits under a gap of 10, 27 do at least 1.8 times the monster's median hit, about what damage spread gives; 5% crits would add about 290.
- **Crushing blows** fit the formula from a gap of 20 up. At 15 to 19 there were 2 where about 6 were predicted, so the threshold may sit above 15 in Forever, but 31 swings cannot settle it.

#### Public dungeon logs

Other players' public reports on [Warcraft Logs Forever](https://forever.warcraftlogs.com/) show the same low rate up to level 60. These are the 12 dungeon reports linked from its front page on November 13, 2026, each one's last full run, counting landed monster melee swings on every player (the damage-taken view filtered to melee; its Crit % column appears only when a crit happened). The reports give neither defense nor character level, so these numbers are by dungeon, not by gap.

| Run | Landed swings | Crits |
|---|---|---|
| [Deadmines](https://forever.warcraftlogs.com/reports/KFyrPfhW3zXcVbLC?fight=last&type=damage-taken&ability=1) | 1,183 | 0 |
| [Hall of Thanes](https://forever.warcraftlogs.com/reports/nCqzBV7WRjNtm82D?fight=last&type=damage-taken&ability=1) | 674 | 4 |
| [Stockades](https://forever.warcraftlogs.com/reports/MTpDQkgBvrwzfHFZ?fight=last&type=damage-taken&ability=1) | 528 | 1 |
| [Excavation Site: Wetlands](https://forever.warcraftlogs.com/reports/BgtLWv8614qK2aPQ?fight=last&type=damage-taken&ability=1) | 710 | 3 |
| [Excavation Site: Wetlands](https://forever.warcraftlogs.com/reports/9zvGcLPqMfwAKg78?fight=last&type=damage-taken&ability=1) | 725 | 0 |
| [City of Dalaran](https://forever.warcraftlogs.com/reports/qb3XPNAx9KZ1nWpt?fight=last&type=damage-taken&ability=1) | 471 | 2 |
| [Scarlet Monastery Graveyard](https://forever.warcraftlogs.com/reports/8y9hqfxmTpCFwW6g?fight=last&type=damage-taken&ability=1) | 667 | 0 |
| [Scarlet Monastery Library](https://forever.warcraftlogs.com/reports/yWkRcHwLVGx9tqnT?fight=last&type=damage-taken&ability=1) | 730 | 1 |
| [Scarlet Monastery Library](https://forever.warcraftlogs.com/reports/Hc2AhTgvWnmaD4Yy?fight=last&type=damage-taken&ability=1) | 341 | 0 |
| [Scarlet Monastery Library](https://forever.warcraftlogs.com/reports/xatLVdXqQTKf21RH?fight=last&type=damage-taken&ability=1) | 303 | 0 |
| [Scarlet Monastery Library](https://forever.warcraftlogs.com/reports/MpZ9JDK7hmdLcQ2y?fight=last&type=damage-taken&ability=1) | 28 | 0 |
| [Dire Maul](https://forever.warcraftlogs.com/reports/tQfhj2JbzZkYXFvx?fight=last&type=damage-taken&ability=1) | 547 | 1 |
| **Total** | **6,907** | **12 (0.17%)** |

- **The same rate as the author's logs** (0.16% under a gap of 10), and no rise with level: Dire Maul, a dungeon for levels 55 to 60, had 1 crit in 547 swings. Classic would give over 340 crits across these runs. The runs include elite monsters and dungeon bosses.
- **Most crits fell on tanks**, whose defense keeps up. Two players who weren't tanking in one Wetlands run were crit in 2 of 40 and 1 of 29 swings, which fits about 2% once defense falls behind.
- **Crushing blows start at a gap of 15, as in Classic.** None below 15 in either set; from 15 to 19, 20 against 26.6 predicted across both sets, and from 25 up, 17 against 20.6 in the later logs. The November 18 to 22 logs again show none below 15 and fewer than predicted from 15 to 19 (21 against 28), so across all three sets that band has 41 against 55; from 20 up they give 18 against 17. The November 22 and 23 logs show none below 15, 6 against 7.5 from 15 to 19 (47 against 62.5 across all four sets), and 4 against 9.1 from 25 up: a Mage 8 levels below level 24 and 25 monsters took 2 in 9 landed swings, where Classic gives about 80%. Nine swings from two kinds of monster cannot show whether crushing blows stop rising with the gap.
- **Raid bosses:** see [Public raid logs](#public-raid-logs).

#### Crits under a gap of 10 since November 10

Through the morning of November 10 there were no crits at all under a gap of 10. They appear from the afternoon of November 10, on build 70888:

| Build | Character level | Landed swings, gap under 10 | Crits | Rate |
|---|---|---|---|---|
| 70840 and 70862 (November 6 to 10) | 1 to 11 | 1,986 | 0 | 0% |
| 70840 and 70862 | 12 to 13 | 427 | 0 | 0% |
| 70888 (November 10 to 12) | 1 to 11 | 662 | 0 | 0% |
| 70888 | 12 to 17 | 3,406 | 9 | 0.26% (0.12% to 0.50%) |
| 70938 (November 12) | 10 to 12 | 253 | 2 | 0.8% |
| 70938 (November 13 to 17) | 8 to 11 | 229 | 0 | 0% |
| 70938 (November 13 to 17) | 12 to 20 | 4,674 | 11 | 0.24% |
| 70959 (November 17) | 12 to 19 | 150 | 1 | 0.7% |
| 70959 (November 18 to 20) | 13 to 16 | 130 | 1 | 0.8% |
| 71037 (November 20 to 22) | 13 to 18 | 799 | 1 | 0.13% |

The crits came from monsters of levels 10 to 18 (Defias Pillagers and Highwaymen, a Fleshripper, a Slark, a Stonesplinter Trogg and others) on a Warrior, a Rogue and a Shaman, each at 1.3 to 3 times that monster's median hit. These logs cannot tell whether the new build or the higher character levels brought them: at 0.26%, 427 swings at levels 12 and 13 on the older build would show no crit 33% of the time. Either way, Forever's monster crit is not zero under a gap of 10, though it is still under a tenth of Classic's.

Every player in view shows the same rise: 22 crits in 21,002 landed monster swings before November 10 at midday (0.10%), 24 in 14,163 after (0.17%). The November 18 to 22 logs give 44 in 19,836 (0.22%), and the November 22 and 23 logs, with a raid group, 28 in 7,151 (0.39%). These counts mix tanks with players far below the monster, and the log gives no player's level, so the rise cannot be split by gap.

Blizzard confirms that monsters can crit in Forever: the [Deep Dive Panel Recap](https://news.blizzard.com/en-us/article/24303313/world-of-warcraft-forever-deep-dive-panel-recap) redesigns Reckoning "to work for tanks who are immune to critical hits", and the [October 8 development notes](https://us.forums.blizzard.com/en/wow/t/2360696/5) fix Rage "from taking critical strikes or crushing blows" (**Blizzard**). No Blizzard post, simulator or fan site gives a Forever chance; a search on November 9, 2026 found none.

#### Monster crits since December 1

Between 22:40 on November 30 and 16:00 on December 1, 2026, monster crits went back to about Classic's rate. The client stayed on build 71139 across the change, so it was made on the servers. Blizzard's [December 1 hotfixes](https://worldofwarcraft.blizzard.com/en-us/news/24315281/wow-forever-hotfixes-november-9-2026) raise the damage of outdoor monsters by 20% and players' health by about 25%, but do not mention crits (**Blizzard**), and [maxdps's list of unlisted changes](https://maxdps.com/forever/patch-notes/unlisted), which reads only the client files, has nothing either (both checked December 12).

Every player in view, landed monster melee swings by monster level. The log gives neither players' level nor their defense, so these mix tanks with everyone else:

| Monster level | Swings, November 22–30 | Crits | Swings, December 1–12 | Crits |
|---|---|---|---|---|
| 1 to 9 | 506 | 0 | 7,102 | 3 (0.04%) |
| 10 to 19 | 25,884 | 87 (0.34%) | 3,042 | 159 (5.2%) |
| 20 to 29 | 10,209 | 23 (0.23%) | 24,982 | 1,273 (5.1%) |
| 30 to 40 | 418 | 5 (1.2%) | 2,269 | 120 (5.3%) |

The change stops sharply at level 10: from December 1, level 9 monsters landed 1,212 swings with no crit, and level 10 monsters crit 30 times in 513 (5.8%).

The author's characters from December 1, against monsters of level 10 and up, measured as in [Monsters rarely crit](#monsters-rarely-crit):

| Gap | Swings | Landed | Crits | Classic predicts | Crushing blows | Crushing predicted |
|---|---|---|---|---|---|---|
| Under 5 | 5,854 | 4,354 | 152 (3.5%) | 199 | 0 | 0 |
| 5 to 9 | 1,255 | 1,029 | 47 (4.6%) | 54 | 0 | 0 |
| 10 to 14 | 1,314 | 1,097 | 48 (4.4%) | 60 | 0 | 0 |
| 15 to 19 | 878 | 714 | 31 (4.3%) | 41 | 100 | 136 |
| 20 to 24 | 646 | 523 | 18 (3.4%) | 31 | 124 | 144 |
| 25 and up | 196 | 149 | 10 (6.7%) | 9 | 54 | 63 |

- **About a fifth below Classic:** 306 crits in 7,866 landed swings, 3.9% (95% range 3.5% to 4.3%), where Classic's formula predicts 394 (5.0%). That shortfall is far too large to be chance, and it shows at every gap.
- **Defense still counts:** the lowest band, mostly monsters below the character's level, has the lowest rate, as the formula says.
- **Crushing blows are unchanged:** none under a gap of 15, and 278 from 15 up against 343 predicted, low as in every earlier set.
- **Pets:** monsters crit Hunter and Warlock pets 605 times in 12,002 landed swings (5.0%) from December 1, against 28 in 10,042 (0.28%) before. The log gives no pet's level or defense.
- **Monster spells never crit:** 0 crits in 13,802 monster spell and ranged hits on players and pets from November 22 to December 12, before and after the change; 4,364 of them were physical abilities.

#### Public raid logs

Forever's raids opened on December 9. These are other players' public reports on [Warcraft Logs Forever](https://forever.warcraftlogs.com/), read on December 12: each report's boss fights (kills and wipes), damage taken filtered to melee, summed per player. Adds that fight beside the boss are included, the view gives no defense, and players with 300 or more landed swings are counted as tanks.

| Report | Raid | Tanks: landed swings | Crits | Others: landed swings | Crits |
|---|---|---|---|---|---|
| [a7LDT3xgXRG4wjBV](https://forever.warcraftlogs.com/reports/a7LDT3xgXRG4wjBV?boss=-2&difficulty=0&type=damage-taken&ability=1) | Hyjal Summit | 441 | 0 | 226 | 6 |
| [GxCpwQB94D8jnatZ](https://forever.warcraftlogs.com/reports/GxCpwQB94D8jnatZ?boss=-2&difficulty=0&type=damage-taken&ability=1) | Hyjal Summit | 4,836 (3 tanks) | 185: 4.5%, 4.3% and 1.0% | 1,643 | 90 |
| [FwfP2WaGkgXhxrY1](https://forever.warcraftlogs.com/reports/FwfP2WaGkgXhxrY1?boss=-2&difficulty=0&type=damage-taken&ability=1) | Hyjal Summit | 7,875 (4 tanks) | 123: 0.7%, 3.6% (a Druid), 0.6% and 3.8% | 1,835 | 95 |
| [xY1RTjyvnGw8hPJf](https://forever.warcraftlogs.com/reports/xY1RTjyvnGw8hPJf?boss=-2&difficulty=0&type=damage-taken&ability=1) | Onyxia's Lair | 830 (2 tanks) | 11: 0% and 3.2% | 144 | 8 |
| **Total** | | **13,982** | **319 (2.3%)** | **3,848** | **199 (5.2%)** |

- **Raid bosses crit as in Classic.** Players who are not tanking were crit 5.2% of the time (95% range 4.5% to 5.9%), close to the Classic formula's 5.6% for a level 63 boss against 300 defense.
- **Some tanks look crit immune.** Two tanks took no crit in 441 and 489 landed swings, and others 0.6 to 4.5%, which fits defense pushing crits off the table as in Classic. Without their defense, the reports cannot show whether Forever's immunity point is Classic's 440.

## What monster crits mean in play

Until November 30, monsters almost never crit ([Monsters rarely crit](#monsters-rarely-crit)), and defense was worth little while leveling. Since December 1 that no longer holds: monsters of level 10 and up, raid bosses included, crit nearly as often as Classic's formula says ([Monster crits since December 1](#monster-crits-since-december-1)). What follows is worked out from those measurements; none of it has been tested in play (**Not confirmed**).

- **Defense counts again**, as in Classic. Each point of the monster's skill above or below your defense moves its crit chance by about 0.04%, and raid tanks will want enough defense to be crit immune.
- **Keep your defense skill trained.** It rises only when monsters hit you, so it lags on characters who level at range or by healing, and every point it falls behind adds crit chance.
- **Monsters below level 10** still almost never crit.
- **Crushing blows** from monsters 3 or more levels above you are unchanged: 15% or more, as in Classic.
- **Talents that trigger when you are crit**, such as Blood Craze (Warrior), Reckoning (Paladin) and Martyrdom (Priest), proc about as often as in Classic again.
- **Monster spells** never crit, before or after the change.

## What WoW Forever changes

| Topic | Forever | Mark |
|---|---|---|
| Table against +3 targets | 8% miss, 6.5% dodge, 14% parry, 40% glancing, 5% block in a 3,644-attack test: the same as Classic. Not at level 60 against a real boss | **Measured**, [gunba CORE-001](https://github.com/gunba/wow-forever-sim/blob/forever/docs/uncertainties.md#core-001) |
| Monsters below level 10 | Miss, dodge, parry and block all scale with monster level ÷ 10 | **Measured**, [Forever logs](#monsters-below-level-10) |
| Monster crits on you | Since December 1: about 4% from monsters of level 10 and up, a fifth below the Classic formula, and lowered by defense as in Classic; raid bosses crit players who are not tanking about 5%. Monsters below level 10 almost never crit. Before December 1: about 0.2% while your defense kept up | **Measured**, [Forever logs](#monster-crits-since-december-1) and [public raid logs](#public-raid-logs) |
| Monster spell crits | None: 0 in 13,802 monster spell and ranged hits | **Measured**, [Forever logs](#monster-crits-since-december-1) |
| Hit suppression | Gone: every point of hit counts; the one-weapon boss hit cap is 8% | **Measured**, 4,259 attacks, same summary |
| Paladin Judgement | A ranged attack, using the ranged hit chance, since November 11; in Classic it is rolled as a spell. Whether it can be dodged, parried, blocked or crit like a ranged attack is untested | **Blizzard**, [November 11 hotfixes](https://worldofwarcraft.blizzard.com/en-us/news/24315281/wow-forever-hotfixes-november-9-2026) |
| Judgement of Command | A melee attack that triggers on-hit effects, since November 13; Blizzard says it was the one Judgement treated as melee in Classic, and every other Judgement stays ranged. Whether it uses the melee hit chance is untested | **Blizzard**, [November 13 hotfixes](https://worldofwarcraft.blizzard.com/en-us/news/24315281/wow-forever-hotfixes-november-9-2026) |
| Crit suppression against +3 | Still there | **Measured**, same summary |
| Glancing damage | Damage lost per glance against higher-level targets is a known bug; about 24.6% at +3 | **Blizzard**, [known issues](https://us.forums.blizzard.com/en/wow/t/2352687); **Measured**, same summary |
| Parry and block from behind | Monsters can parry and block from behind at very close range, a bug. Still so in the November 22 to December 12 logs: where the landed swings on both sides put the attacker behind, monsters parried 117 times, where their front would give about 147 | **Blizzard**, [known issues, October 1](https://us.forums.blizzard.com/en/wow/t/2352687/6); **Measured**, [Forever logs](#forever-logs) |
| Racial weapon skill | Gone: Human Sword Specialization became Ruthless (+1% crit); the Orc and Dwarf weapon racials were removed | **Blizzard**, [October 15 notes](https://eu.forums.blizzard.com/en/wow/t/631316/6) and [October 26 notes](https://us.forums.blizzard.com/en/wow/t/2360696/7) |
| Items with weapon skill | Give less per item; Edgemaster's Handguards reported at +1 instead of +7 | **Blizzard**, [Deep Dive Panel Recap](https://news.blizzard.com/en-us/article/24303313/world-of-warcraft-forever-deep-dive-panel-recap); **Not confirmed** for +1 ([Warcraft Tavern](https://www.warcrafttavern.com/forever/news/weapon-skills-in-world-of-warcraft-forever/)) |
| Dodge and parry reduction | Some items reduce your chance to be dodged or parried; a flask's expertise aura removes 5% dodge | **Blizzard**, same recap; **Datamined**, [tzcnt README](https://github.com/tzcnt/WarriorSim/blob/master/data/forever/README.md) |
| Dual wield | Queued Heroic Strike no longer raises off-hand hit; Furious Precision gives off-hand hit | **Blizzard**, [October 1 notes](https://eu.forums.blizzard.com/en/wow/t/631316/4) |
| Dual-wield miss penalty | +19%, the same as Classic, at levels 13 to 19 | **Measured**, [Forever logs](#forever-logs) |
| Crits in PvP | No longer have reduced efficacy; affects player targets only | **Blizzard**, [October 8 notes](https://eu.forums.blizzard.com/en/wow/t/631316/5) |
| Ruthless crit | Unknown whether it counts as aura crit | **Not confirmed**: untested |

## How the addon reads your stats

From Blizzard's interface code in [Gethe/wow-ui-source](https://github.com/Gethe/wow-ui-source): the `forever` branch at 1.60.1 build 70532 (commit `ca8368f`) and the `classic_era` branch at 1.15.9 build 70576 (commit `4192ac6`) (**Datamined**).

| Need | Forever | Classic Era |
|---|---|---|
| Weapon skill | `C_SkillInfo.GetSkillLineInfoByID` (rank and modifier) | `UnitAttackBothHands`, `UnitRangedAttack` |
| Hit | `GetHitModifier`, `GetOffhandHitModifier`, `GetRangedHitModifier`, each plus hit rating from `GetCombatRatingBonus(CR_HIT_MELEE)` or `CR_HIT_RANGED`, as the character sheet adds them | `GetHitModifier` |
| Crit | `GetCritChance`, `GetRangedCritChance` | Same |
| Crit from Agility | `GetCritChanceFromStat(stat, value)`, a fraction the character sheet multiplies by 100 | Not confirmed; the Agility table is used otherwise |
| Expertise | `GetExpertisePercent` (main hand, off hand, ranged) | Exists |
| Glancing chance and damage lost | `GetGlancingBlowChance(skill, defense)` and `GetGlancingBlowPenalty(skill, defense)`, fractions; Blizzard's skills window reads them for a raid boss ([`Camelot/SkillsFrame.lua` L288-290](https://github.com/Gethe/wow-ui-source/blob/9dc84f0/Interface/AddOns/Blizzard_UIPanels_Game/Camelot/SkillsFrame.lua#L288-L290), build 70862) | None; the formulas above |
| Defense, dodge, parry, block | `UnitDefense`, `GetDodgeChance`, `GetParryChance`, `GetBlockChance` | Same |
| Dual wielding | `IsDualWielding` | Same |

**Hidden in combat on Forever:** the hit, crit, rating, expertise, glancing and stat functions are flagged `SecretWhenUnitStatsRestricted`, so Forever hides their values in combat. The addon reads them out of combat and keeps the last values it saw; `C_Secrets.ShouldUnitStatsBeSecret()` tells it when.

**Not a Forever rule:** Forever's character-sheet code also contains fixed miss, dodge and parry tables under the comment "Hit and Expertise are being removed from items". The block is identical to the retail client's and dates from retail's removal of hit from gear.

## Still open

- What defense makes a tank crit immune against level 63 raid bosses. Raid reports show tanks with no crits, but not their defense.
- Why monster crits since December 1 run about a fifth below the Classic formula.
- Whether monsters crit pets at the same rate as players; 5.0% is seen, with no pet level in the log.
- Whether monsters dodge ranged attacks, and whether Auto Shot's crit can be pushed off. A logged hunter would settle both.
- The table at level 60 against a level 63 boss in Forever, and glancing damage after Blizzard's fix.
- Why glancing blows ran about a quarter below the formula in the November 13–17 logs, after matching it earlier.
- Whether abilities still use a separate crit roll in Forever.
- Whether Ruthless and Forever's crit rating on gear count toward the 1.8%.
- Whether `GetDodgeChance` already includes defense above level × 5.
- The monster table in Classic Era: roll order, crushing chance at +2, and avoidance from behind.

**Testing it yourself:** turn on combat logging (Attack Table's checkbox, or `/combatlog`), log a few thousand swings against monsters of known level, then count the results, the way the classic-warrior wiki's authors tested Classic.

## Sources

| Source | What it gives | Mark |
|---|---|---|
| [classic-warrior wiki: Attack table](https://github.com/magey/classic-warrior/wiki/Attack-table) | Classic formulas and 150,000+ logged swings | **Blizzard** answers and **Measured** |
| [classic-warrior wiki: Crit aura suppression](https://github.com/magey/classic-warrior/wiki/Crit-aura-suppression) | What the boss crit reduction applies to | **Measured** |
| [Forever development notes](https://us.forums.blizzard.com/en/wow/t/2360696) ([EU copy](https://eu.forums.blizzard.com/en/wow/t/631316)) | Forever changes, October 1 to November 2, 2026 | **Blizzard** |
| [Forever known issues](https://us.forums.blizzard.com/en/wow/t/2352687) | Glancing damage bug; parry and block from behind | **Blizzard** |
| [Deep Dive Panel Recap](https://news.blizzard.com/en-us/article/24303313/world-of-warcraft-forever-deep-dive-panel-recap), September 13, 2026 | Weapon skill on items; tanks immune to crits | **Blizzard** |
| [Forever hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-november-6-2026) | No glancing fix as of November 6 | **Blizzard** |
| [gunba/wow-forever-sim](https://github.com/gunba/wow-forever-sim), `forever` branch: `docs/uncertainties.md` (CORE-001, CORE-011), `sim/core/target.go` | Summaries of Forever beta tests; monster crit assumption | **Measured** (summaries), **Simulator** |
| [lovelaced/forever-sim](https://github.com/lovelaced/forever-sim) | Ranged and monster tables, glancing below your level | **Simulator** |
| [wowsims/classic](https://github.com/wowsims/classic) | Roll order, ranged table, base crit | **Simulator** |
| [tzcnt/WarriorSim Forever data](https://github.com/tzcnt/WarriorSim/blob/master/data/forever/README.md) | Expertise aura | **Datamined** |
| [forever-hunter wiki: Ranged Attack Table](https://github.com/classic-hunter/forever-hunter/wiki/Ranged-Attack-Table) | Ranged results | **Not confirmed** |
| [Gethe/wow-ui-source](https://github.com/Gethe/wow-ui-source) | Blizzard's interface code: character-sheet formulas and the functions the addon calls | **Datamined** |
| [wago.tools `PlayerExpectedStat`](https://wago.tools/db2/PlayerExpectedStat?build=1.60.1.70450) | Agility for 1% crit by class and level | **Datamined** |
| [RankedBoost: Agility](https://rankedboost.com/world-of-warcraft/forever/stats/agility/) | Level-60 Agility values | **Not confirmed** |
| [Warcraft Tavern: weapon skills in Forever](https://www.warcrafttavern.com/forever/news/weapon-skills-in-world-of-warcraft-forever/) | Edgemaster's Handguards at +1 | **Not confirmed** |
| The author's Forever combat logs, November 4–9, 2026 | Everything marked **Measured** with a link to [Forever logs](#forever-logs) | **Measured** |
