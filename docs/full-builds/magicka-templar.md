---
hide:
  - navigation
  - toc
---

# Pure Magicka Templar Master Guide — Update 50
### Solo PvE • Group Content • PvP • CP Roadmap (1200 → 1800)

**Character:** Magicka Templar, pure class (no subclass), Class Mastery active
**Verified against:** the current U50 Hyperioxes Magicka Templar Solo build (soloed vet HM March of Sacrifices, ~67.4k CMX). This is the **Magicka sibling** of your Stamina Templar — the stamina version, and the shared class notes, live in [Pure Templar Master Guide (Stamina)](templar.md).
**Philosophy:** Kick ass and don't die. Templar is *the* healing class, and this build leans all the way in — **Puncturing Sweep heals you for 25% of the damage it does**, so your spammable is your main heal; Ritual of Retribution lays a healing zone, Honor the Dead is a full-panel burst heal, and Class Mastery turns your Sacred Ground into a passive heartbeat heal. Layered mitigation, damage that heals you, and a build you own end-to-end.
**Weapon note:** the main build is **melee — dual daggers front bar, inferno staff back bar, medium-lean armor**. Puncturing Sweep is a melee cone, so up-close *is* the natural way to play a Templar — there's no separate ranged sibling for this one. Prefer the stamina flavor of the same melee playstyle? See [templar.md](templar.md).

> **Confidence key:** Skill and set names are verified against U50 ESO-Hub / UESP / Fextralife tooltips and the live Hyperioxes solo MagPlar page (Aug 2026). **Radiant Glory / Radiant Oppression** are both morphs of Radiant Destruction — Glory (heals) is the "don't die" pick used here; Oppression is the pure-damage morph. **Class Mastery** names are verified against the ESO-Hub / Alcast U50 Class Mastery lists. The one scribed option (**Warding Contingency**) is flagged inline with a non-scribed alternative. PvP set metas rotate every season — confirm current pieces before spending gold. In-game tooltips override this file.

**Jump to:** [Class Mastery (pick 2 — stay pure class)](#0-class-mastery-pick-2-stay-pure-class) · [SOLO PvE](#1-solo-pve-skills) · [GEAR](#2-gear) · [GROUP CONTENT](#3-group-content-adaptation-notes) · [PvP](#4-pvp) · [Champion Points](#5-champion-points-spend-order-1200-1800) · [Skill line passives](#skill-line-passives) · [SHOPPING LIST (in priority order)](#6-shopping-list-in-priority-order) · [COMPANION](#companion)

---

## 0. Class Mastery (pick 2 — stay pure class)

Two Class Mastery Points, not skill points. Subclassing disables this system entirely, so you stay pure class. Templar's five all key off **Sacred Ground** uptime (your Ritual of Retribution / Nova / Spear Shards / Radial Sweep / Solar Barrage) and **Burning Light** procs (your Sweeps). Two of them line up perfectly with kick-ass-don't-die.

| Mode | Mastery 1 | Mastery 2 | Situational swap |
|---|---|---|---|
| Solo PvE / Group | **Judgment's Brand** | **Bastion of Light** | Devout Guardian replaces Bastion of Light if you'd rather have a repeating damage shield than the flat heal |
| PvP | **Judgment's Brand** | Steadfast Candescence or Devout Guardian | Steadfast Candescence if you brawl on block; Devout Guardian for the shield |

- **Judgment's Brand** — when Burning Light procs (it procs off Puncturing Sweep constantly), your Templar abilities gain a flat chunk of damage done for ~3s — **1,600 since U51, up from 1,400**. This is *why* Sweep is the strongest solo Templar spammable in U50 — it's a near-permanent damage buff on your whole kit.
- **Bastion of Light** — your Sacred Ground now also counts while your Nova and Spear Shards are down and while Radial Sweep / Solar Barrage are active, and while Sacred Ground is up you heal ~1498 Health/sec; hit full health in combat and you also bank 2 Ultimate. This is the passive "heartbeat heal" that makes the build unkillable — you'll almost always have Ritual of Retribution or Luminous Shards on the ground under you.
- *Swaps:* **Devout Guardian** (a repeating ~3.7k damage shield + recovery while on Sacred Ground) and **Steadfast Candescence** (Sacred Ground refreshes while you block, +20% block mitigation) are the block-tank flavors — good in a fight where you eat a big telegraphed hit on block.

---

## 1. SOLO PvE — Skills

This is your bread and butter — the verified U50 solo MagPlar. Melee, up close, dual daggers, and it heals more than any DPS build in the household.

### Skills — Base Setup

| Front Bar (Dual Daggers*) | Back Bar (Inferno Staff) |
|---|---|
| 1. Puncturing Sweep (morph of Puncturing Strikes, *Aedric Spear*) | 1. Channeled Focus (morph of Rune Focus, *Restoring Light*) |
| 2. Radiant Glory (morph of Radiant Destruction, *Dawn's Wrath*) | 2. Degeneration (morph of Entropy, *Mages Guild*) |
| 3. Ritual of Retribution (morph of Cleansing Ritual, *Restoring Light*) | 3. Elemental Susceptibility (morph of Weakness to Elements, *Destruction Staff*) |
| 4. Luminous Shards (morph of Spear Shards, *Aedric Spear*) | 4. Elemental Blockade (morph of Wall of Elements, *Destruction Staff*) — shows as **Blockade of Fire** with a flame staff |
| 5. Quick Cloak (morph of Blade Cloak, *Dual Wield*) | 5. Honor the Dead (morph of Rushed Ceremony, *Restoring Light*) |
| **Ult:** Everlasting Sweep (morph of Radial Sweep, *Aedric Spear*) | **Ult:** Solar Prison (morph of Nova, *Dawn's Wrath*) |

*\*Dual daggers are the household default — best damage and the up-close playstyle you run. Dagger enchants: main-hand **Poison**, off-hand **Absorb Magicka** (that off-hand Absorb Magicka feeds your magicka pool so Channeled Focus isn't your only sustain lever). Inferno back bar powers Elemental Blockade (which displays as "Blockade of Fire") and Elemental Susceptibility. Puncturing Sweep is a melee cone regardless of weapon, so a two-staff (inferno front) setup also works — you lose Quick Cloak's Major Evasion but keep everything else; it's ~2% behind and squishier, the alternative rather than the default.*

**What each does (and why it fits "don't die"):**
- **Puncturing Sweep** — your spammable, a melee cone that hits up to 6 and **heals you for 25% of the damage done**. It feeds Judgment's Brand, so doing damage *is* your damage buff *and* your main heal. This is the healing-over-damage morph (the other, **Biting Jabs**, trades the heal for Major Brutality — that's the stamina build's pick, see [templar.md](templar.md)).
- **Radiant Glory** — execute; its bonus damage scales as the target drops below 50% health, and it hits hardest under ~30%. Cheap, and it **heals you** for ~15% of the damage. A Templar's execute is also a heal. (Want the higher-damage morph and don't need the heal? **Radiant Oppression** parses a hair higher — noise here.)
- **Ritual of Retribution** — your Sacred Ground. Ground DoT that **cleanses up to 2 harmful effects on cast**, and the tile that keeps **Bastion of Light** healing you every second. Stand in it.
- **Luminous Shards** — a second Sacred Ground tile (more Bastion of Light uptime) that hits the whole pack, and whose synergy you can press yourself in solo play for **3960 Stamina and Magicka**. That self-usable synergy is why the live build runs this morph rather than Blazing Spear (the same base skill, Spear Shards, with a damage synergy instead) — same Sacred Ground contribution, but Luminous is a free resource button on a bar with no other sustain skill. On single-target fights you can drop it for a swap below.
- **Quick Cloak** — Major Evasion (−20% AoE damage taken) for the whole melee profile. Requires two one-handers, which you have.
- **Channeled Focus** — Major Resolve (armor) *and* Magicka recovery — it powers your magicka-cost kit (Sweep, Ritual, Degeneration, Honor the Dead) without a dedicated sustain skill — and Luminous Shards' self-usable synergy backs it up.
- **Degeneration** — a 22-second DoT that grants you **Major Brutality** (+20% Weapon and Spell Damage). **This is the slot that fixes a real hole in this build:** Puncturing Sweep, unlike Biting Jabs, does *not* grant that buff, so without Degeneration you have no Major Brutality source on the bar at all — you'd be relying on potion uptime for your single biggest damage multiplier. It's a Mages Guild skill (not scribed), so it's available to anyone. The live U50 solo MagPlar runs it for exactly this reason.
- **Elemental Susceptibility** — **core, not situational.** It applies **Major Breach: −5948 Armor** on the target for 30 seconds. **U51 gave it a 3,240 Magicka cost** — it was effectively free until 28 September 2026, which is worth knowing if you learned this bar on the old patch. Solo you have no group debuffer handing you that, so this single button is one of the biggest damage increases on the bar — and it keeps status effects rolling with the flame staff.
- **Elemental Blockade** (it reads "Blockade of Fire" on a flame staff) — ground DoT; refreshes status effects and holds enemies in your damage zones.
- **Honor the Dead** — full-panel **burst heal** that partially refunds its magicka when you cast it below ~half health. Your panic button.
- **Everlasting Sweep** (front ult) — spinning AoE that **heals you** and lengthens itself per enemy hit; also a Radial Sweep, so it keeps Bastion of Light's Sacred Ground alive. Your damage-and-heal ultimate.
- **Solar Prison** (back ult) — drops a **Major Maim** zone (enemies deal ~10% less) plus a stun. Your "survive this pull" button.

### Situational swaps (with skill line sources)
- **Warding Contingency** — *scribed Contingency grimoire, Soul Magic* (scripts: throw up a damage shield when struck — *confirm scripts in-game*) — you have scribing (Gold Road), so this is free "don't die" value in the Luminous Shards slot on single-target fights. **No scribing or unsure of the script? Use Living Dark below** — same job, from a class line.
- **Living Dark** — *Templar > Dawn's Wrath* (morph of Eclipse) — heals you and snares attackers when you're struck; the non-scribed defensive slot for single-target fights
- **Biting Jabs** — *Templar > Aedric Spear* (the other Sweep morph) — trade the 25%-of-damage heal for Major Brutality (+ Minor Berserk — confirm in-game) when a fight isn't threatening your health (this is the stamina build's spammable)
- **Vampire's Bane** — *Templar > Dawn's Wrath* (morph of Sun Fire) — a long flame DoT that hands you **Major Savagery + Major Savagery** (Weapon and Spell crit). It came off the base bar because your Increase Power potions already carry Major Savagery — slot it back (in for Elemental Blockade) on long fights where you're not drinking on cooldown
- **Solar Barrage** — *Templar > Dawn's Wrath* (morph of Solar Flare) — an AoE DoT that **follows you**, grants **+5% damage done with class abilities**, and counts as Sacred Ground. A fine third Sacred Ground source when you'd rather have it than Blockade
- **Blazing Spear** — *Templar > Aedric Spear* (the other Spear Shards morph) — the damage-synergy version of Luminous Shards; take it in a group, where someone else is pressing the synergy anyway
- **Resolving Vigor** — *Alliance War > Assault* — a burst-heal-over-time for invulnerability phases where Pale Order can't heal you (earn AP in Battlegrounds/Cyrodiil)
- **Precognition** ult — *Psijic Order guild line (Summerset)* — mandatory for a few solo-impossible stuns
- **Remembrance** ult — *Templar > Restoring Light* (morph of Rite of Passage) — a channeled group heal + big personal mitigation; a panic ultimate for one-shot mechanics

### Rotation (priority sweep — refresh whatever is highest, then Sweep as filler)
1. **Ritual of Retribution** (stand in it — it's your heal engine) → 2. **Channeled Focus** (Major Resolve up) → 3. **Degeneration** (Major Brutality up) → 4. **Elemental Susceptibility** (Major Breach on the target) → 5. **Elemental Blockade** → 6. **Luminous Shards** on packs (press the synergy — it's your resource button) → 7. **Everlasting Sweep** when it's up → 8. **Puncturing Sweep** as filler forever → 9. **Radiant Glory** below ~30% (it starts scaling at 50%) → 10. **Honor the Dead** only when health dips.

The whole game is: keep the DoTs/buffs (Ritual, Channeled Focus, Degeneration, Elemental Susceptibility, Blockade) rolling, then hold Puncturing Sweep. Because Sweep feeds Judgment's Brand and heals 25%, and Ritual feeds Bastion of Light, doing damage *is* your buff uptime *and* your healing — you rarely press a heal at all.

**Pre-buff before pulls:** Channeled Focus, Degeneration, Elemental Blockade, then drop Ritual of Retribution and Elemental Susceptibility as you engage. Solar Prison is your "survive this mechanic" ult; Everlasting Sweep is your DPS-and-heal ult.

---

## 2. GEAR

**Armor weight: 5 Medium / 1 Light / 1 Heavy.** Medium keeps the up-close melee profile a touch tankier (and its Dexterity/Agility passives back the dual-dagger damage); the single Light **belt** and single Heavy **chest** exist to trigger the second and third tiers of **Undaunted Mettle**, which grants max Health/Magicka/Stamina for *each distinct weight worn* — a 5/1/1 split fires all three tiers, worth more than a seventh medium piece. A full-Light version does ~2% more magicka damage but is noticeably squishier — not the trade this repo makes.

| Slot | Weight | Trait | Enchant | Set |
|---|---|---|---|---|
| Head | Medium | Divines | Magicka | **Slimecraw** **(1pc monster — 657 Crit Chance)** |
| Shoulders | Medium | Divines | Magicka | Order's Wrath |
| Chest | **Heavy** | Reinforced | Magicka | Order's Wrath |
| Hands | Medium | Divines | Magicka | Order's Wrath |
| Belt | **Light** | Divines | Magicka | Order's Wrath |
| Legs | Medium | Divines | Magicka | Order's Wrath |
| Boots | Medium | Divines | Magicka | Deadly Strike |
| Necklace + Ring 1 | — | Bloodthirsty | Spell Damage | Deadly Strike |
| Ring 2 | — | — (mythic) | — | **Ring of the Pale Order** |
| Front (2 daggers) | — | Charged / Nirnhoned | Poison + Absorb Magicka | Deadly Strike |
| Back bar (Inferno Staff) | — | Infused | Weapon Damage | *(Maelstrom / standalone)* |

*Deadly Strike is doing real work here, not filling space: its 5-piece boosts **damage-over-time and channeled abilities by 15%**, and Puncturing Sweep is a channel while Ritual / Degeneration / Blockade are DoTs — the set is built for exactly this kit (boots + 2 jewelry + 2 daggers = 5). **Note the weights: Deadly Strike body pieces are crafted in Medium only** — there is no Light or Heavy Deadly Strike armor — so the Deadly Strike boot *is* the Medium slot here, and the odd Heavy piece sits on the chest instead. Order's Wrath is flat crit chance + crit damage (5 body). Both are **craftable and you already own them**, so this whole build is buildable at your own station today — no trial grind. In-game tooltips override — confirm on your bar.*

*Why only one monster piece: Ring of the Pale Order takes the mythic slot, and 12 gear slots only stretch to 5 + 5 + 1 monster + 1 mythic. So the helm is a **pure stat line** — Slimecraw's 2-piece Minor Berserk can never fire here. Slimecraw's 657 Critical Chance is the default because you already own it; if your Offensive Penetration is under the 18,200 cap, a penetration helm (Valkyn Skoria's 1-piece is 1,487 Offensive Penetration) is the better stat. Check your character sheet. See [Gear slot math](../shared/gear-math.md).*

**Where it comes from:** Order's Wrath = crafted; Deadly Strike = Cyrodiil set from guild traders (you own both). Slimecraw = 1pc monster **helm** from **vet Wayrest Sewers I** (the Undaunted chest gives only the shoulders). Ring of the Pale Order = Antiquities. Maelstrom inferno staff (Crushing Wall) = vet Maelstrom Arena — the only piece worth chasing, and even that's optional.

**Fallback ladders (you don't need trial gear — you own your endgame):**
- Body: Order's Wrath → **you own it, it's the endgame body set here.** Cheaper crit alt: Mother's Sorrow (overland, dirt cheap on traders).
- Weapons/jewelry: **Deadly Strike — you own it and it's best-in-slot for a channel/DoT Templar.** Marginal trial upgrade later: Ansuul's Torment (Sanity's Edge) in interrupt-heavy fights, ~a few %.
- Back staff: any inferno staff until you earn Crushing Wall; the Maelstrom staff only buffs Elemental Blockade, so it's a small gain.

**Mundus:** The Thief default → The Lover if your penetration is short → The Lady for the nastiest content
**Attributes:** 64 Magicka default → 32/32 Health/Magicka when struggling → 64 Health for one-shot fights (only ~−5% damage)
**Food:** Witchmother's Potent Brew (max Magicka + recovery), or Bewitched Sugar Skulls for the tri-stat health buffer on hard content
**Potions:** Increase Power potions (Cornflower + Lady's Smock + Water Hyacinth) — Spell Damage + crit + magicka return
**Race note:** Race is the smallest dial in the build (~5% spread) and costs real money to change — default to whatever the character already is. High Elf / Breton lean magicka if you ever re-roll, but it's not worth the crowns for the difference.

---

## 3. GROUP CONTENT — adaptation notes

Same character, different job: the group brings buffs, debuffs, and a healer, so you drop self-sufficiency for damage.

| What changes | Do this | Why |
|---|---|---|
| **Mythic** | Drop **Ring of the Pale Order** → a third jewelry piece of your damage set (a full Deadly Strike / trial-set jewelry line) | A healer exists |
| **Honor the Dead & Quick Cloak** | Drop both → slot a group utility skill | The healer covers you, and the group provides Major Evasion sources |
| **Luminous Shards → Blazing Spear** | Flip to the damage morph | In a group someone else takes the synergy, so the damage morph wins |
| **Ritual of Retribution** | Stays | It's now a group heal *and* your Bastion of Light engine; Spear Shards stacks more Sacred Ground on top |
| **Elemental Susceptibility** | Comes off → put **Vampire's Bane** or **Solar Barrage** in that slot | The group's debuffers already supply Major Breach. **Degeneration stays** unless someone else supplies Major Brutality |
| **Puncturing Sweep → Biting Jabs** | Optional flip | If the group's healing is solid and you want the Major Brutality buff instead of the lifesteal — but Sweep's heal costs you almost nothing, so keeping it is fine |
| **Ultimates** | **Everlasting Sweep** stays as your spammed ult; **Solar Prison / Solar Disturbance** for burn phases | Solar Prison is a group Major Maim zone |
| **Weapon/jewelry set** | Deadly Strike stays strong, but a trial set (**Ansuul's Torment**, Sanity's Edge) edges it | In fights where you interrupt something every ~30s |

This is a directional adaptation, not a tested raid parse — for a progression trial, verify bars against the **live Hyperioxes group Templar DPS build** before the run rather than trusting this section.

---

## 4. PvP

Templar came through the U49/U50 rework as a premier brawler — Sweep pressure, layered self-healing, and Purifying Light burst. Your PvE chassis translates, but PvP wants burst, hard CC, and bigger health.

### PvP bar

| Front Bar (Dual Wield or 1H + Shield) | Back Bar (Restoration Staff) |
|---|---|
| 1. Puncturing Sweep (morph of Puncturing Strikes, *Aedric Spear*) — spammable pressure with lifesteal | 1. Channeled Focus (morph of Rune Focus, *Restoring Light*) — Major Resolve + Magicka sustain |
| 2. Purifying Light (morph of Backlash, *Dawn's Wrath*) — 1,161 Magic Damage on cast, marks for 6s, then bursts for 1,285 — and the burst **heals you** | 2. Ritual of Retribution (morph of Cleansing Ritual, *Restoring Light*) — purge + heal |
| 3. Honor the Dead (morph of Rushed Ceremony, *Restoring Light*) — burst heal | 3. Degeneration (morph of Entropy, *Mages Guild*) — Major Brutality + a heal proc |
| 4. Living Dark (morph of Eclipse, *Dawn's Wrath*) — a 10s sphere that lashes back at anyone who damages you, **snaring them 40%**, and heals you | 4. Luminous Shards (morph of Spear Shards, *Aedric Spear*) — ranged pressure + a synergy for allies |
| 5. Radiant Glory (morph of Radiant Destruction, *Dawn's Wrath*) — the long-range execute | 5. Elemental Susceptibility (morph of Weakness to Elements, *Destruction Staff*) — Major Breach |
| **Ult:** Everlasting Sweep (morph of Radial Sweep, *Aedric Spear*) — AoE damage **and** heal | **Ult:** Solar Prison (morph of Nova, *Dawn's Wrath*) — group Major Maim zone |

!!! note "How these bars were built"
    **The arrangement is ours; the skills are verified.** No published PvP bar was copied — these were assembled from skills already verified elsewhere in this guide, using standard PvP structure (pressure, burst, heal and CC on the front; buffs, shield, mobility on the back).

    **Re-checked 2026-09-26** against ESO-Hub's individual skill pages, once network access to the source sites was restored. Every skill's name, skill line and effect is confirmed current; several descriptions were corrected in that pass, and a base skill that had been slotted in place of a morph was fixed.

    **Nearest published reference:** Alcast's U50/U51 Magicka Templar PvP build. Compare against it before spending gold, and treat these bars as a tested-by-nobody starting point rather than a parse-proven list. **Update 51 (28 Sept 2026) reworks the Major/Minor buff system, Mundus Stones and class passives** — re-verify after it lands.

| | PvP setup |
|---|---|
| **Carries over** | Puncturing Sweep pressure and lifesteal (Judgment's Brand still fires), Honor the Dead burst heal, Channeled Focus resolve, Everlasting Sweep for AoE heal-and-damage |
| **Swap in — Purifying Light** *(the other Backlash morph, Dawn's Wrath)* | Your burst — it heals you when the delayed blast lands, so your combo is also a heal |
| **Swap in — Living Dark** *(Eclipse morph, Dawn's Wrath)* | Passive heal-and-snare when attacked |
| **Swap in — Ritual of Rebirth / Breath of Life** | An extra burst heal in the healer role |
| **Armour & stats** | Heavier armor or a 5/1/1 split, ~30k+ health, **Impen** on all armor, Health/tri-stat enchants |
| **Front bar set** | A damage set you own (**Deadly Strike** is a legitimate stat option) or a proc set |
| **Back bar set** | **Rallying Cry** — the PvP survival staple |
| **Monster set** | **Balorgh** for ultimate-scaling burst |
| **Mythic** | **Gaze of Sithis** for a max-tank no-block build, or keep **Pale Order** for the raw self-heal |

*Metas rotate every season — treat the sets as directional. Cross-check the current Alcast U50 Templar PvP build before spending gold; the live page plus in-game tooltips override.*

---

## 5. Champion Points — Spend Order (1200 → 1800)

At CP 1200 you have ~400 points per color; at 1800, ~600. **Each table is in the order you actually unlock it** — the tree opens outward from the center, so buy top to bottom and every row is reachable by the time you get to it (connector stars come before the deeper stars they gate). The **`Slot`** line names the 4 active stars for that tree — buy those as soon as the tree lets you reach them, and fill the passives as you path through. Exact node adjacency shifts a little with which stars you pick, so glance at the in-game tree to confirm.

!!! tip "This table is a priority list, not the whole tree"
    **Warfare has 48 stars — 35 slottable, 13 passive.** Maxing all 13 Warfare passives costs **320 points**; four slottables cost 200. **Fitness has 41 stars — 28 slottable, 13 passive**, totalling **342 points** of passives. The table below names what matters most *for this build*, in the order you reach them. It is not the whole tree.

    **These Warfare passives are not in the table below, and two of them are large:**

    | Passive | Max | What it does |
    |---|---|---|
    | **War Mage** | 30 | **+100 Weapon and Spell Damage to Magical attacks** — Magic, Flame, Frost, Shock |
    | **Mighty** | 30 | **+100 Weapon and Spell Damage to Martial attacks** — Physical, Poison, Disease, Bleed |
    | **Flawless Ritual** | 40 | +30% per stage chance to apply a **Magical** status effect |
    | **Battle Mastery** | 40 | +30% per stage chance to apply a **Martial** status effect |

    Take **whichever of War Mage / Mighty matches your damage type**, plus the matching status-effect star. Check your own tooltips — the damage type is not always what the resource pool implies. **Both Dragonknights deal Flame (Magical) since U49**, the stamina one included.

    Fitness also leaves out **Tireless Guardian** (Block costs 20 less Stamina per stage, max 20), **Savage Defense** (Bash costs 45 less per stage, max 30) and **Fortification** (+2% damage blocked per stage, max 30) — all of which earn their place if you block a lot in melee.

    **The rule that follows: remaining passives outrank every "swap option" row.** A passive works every second of every fight; a fifth slottable does nothing at all unless you un-slot something for it. And because re-slotting is **free** out of combat and a full respec costs only **3,000 gold**, there is no reason to pre-buy a configuration you merely *might* want later — buy it when you need it.

    *Star costs and effects verified 2026-09-26 against esodecoded.com's datamined star pages.*

### 🔵 BLUE (Warfare)

**Slot (4):** Master-at-Arms · Deadly Aim · Fighting Finesse · Wrathful Strikes — the damage slots sit near the center, so they come first.

| # | Star | Action | What it does for you |
|---|---|---|---|
| 1 | **Master-at-Arms** | **SLOT** (50) | +direct damage — Sweep and Radiant Glory are direct |
| 2 | **Deadly Aim** | **SLOT** (50) | +single-target damage — your Sweep channel on a boss |
| 3 | **Fighting Finesse** | **SLOT** (50) | bigger crits (your Increase Power potions carry the Major crit buffs) |
| 4 | **Wrathful Strikes** | **SLOT** (50) | flat damage on everything |
| 5 | Precision | buy max (20) | crit chance |
| 6 | Piercing | buy max (20) | armor penetration |
| 7 | **War Mage** *or* **Mighty** | buy max (30) | **+100 Weapon and Spell Damage** — War Mage for **Magical** (Magic/Flame/Frost/Shock), Mighty for **Martial** (Physical/Poison/Disease/Bleed). Same **Extended Might** cluster as Piercing above, so you're already standing there. **Both DKs are Flame → War Mage.** |
| 8 | **Flawless Ritual** *or* **Battle Mastery** | buy max (40) | +30% per stage to apply a status effect — Flawless Ritual for **Magical**, Battle Mastery for **Martial**. Also Extended Might; take the one matching the star above |
| 9 | Eldritch Insight | buy max (20) | max magicka (fuels Sweep / Ritual / Degeneration / Honor the Dead) |
| 10 | Tireless Discipline | buy max (20) | max stamina |
| 11 | **Blessed** | buy max (20) | **your heals hit harder — huge on a Templar** (Sweep's 25%, Ritual, Honor the Dead, Everlasting Sweep, Pale Order) |
| 12 | Quick Recovery | buy max (20) | healing received |
| 13 | Hardy | buy max | −direct damage (Staving Death cluster; minimum connectors to path in) |
| 14 | Elemental Aegis | buy max | −elemental damage |
| 15 | Preparation | buy max | −damage, always on |
| 16 | **Thaumaturge** | buy (50), swap option | boosts your DoTs (Ritual, Degeneration, Blockade) on DoT-heavy fights |
| 17 | **Reaving Blows** | buy (50), swap option | heals off direct damage; stacks with Sweep + Pale Order + Bastion for absurd solo healing |
| 18 | Ironclad / Duelist's Rebuff | buy (50), swap options | −direct / −single-target damage for a boss that hits like a truck |

*Everything above the swap-option rows is the 1200 budget; the swap rows come online later.*

### 🔴 RED (Fitness)

**Slot (4):** Boundless Vitality · Fortified · Rejuvenation · Expert Evasion — Boundless Vitality and Fortified are central; the deeper slots sit further out, so the connectors below come before them.

| # | Star | Action | What it does for you |
|---|---|---|---|
| 1 | **Boundless Vitality** | **SLOT** (50) | max health |
| 2 | **Fortified** | **SLOT** (50) | armor |
| 3 | **Rejuvenation** | **SLOT** (50) | resource recovery — this build has no free-sustain class skill like your DK's Soul of Flame, so recovery earns its slot |
| 4 | Hero's Vigor | buy max | max health |
| 5 | **Tireless Guardian** | buy max (20) | Block costs **20 less Stamina per stage — up to 400 less per block.** A central star, reachable this early, and the best answer to a melee build bleeding Stamina on defence |
| 6 | **Fortification** | buy max (30) | +2% damage blocked per stage — also central. **Savage Defense** (−45 Stamina per stage off Bash, max 30) is the third of this group |
| 7 | Tumbling | buy max | cheaper dodge rolls |
| 8 | Sprinter + Hasty | minimum points | connectors to deeper stars |
| 9 | **Expert Evasion** | **SLOT** (50) | cheaper, stronger dodge rolls |
| 10 | Defiance | buy max | mitigation |
| 11 | Mystic Tenacity | buy max | less stun/fear time |
| 12 | Bloody Renewal | buy (50), swap option | resources on kills — add-heavy fights (a second sustain lever) |
| 13 | Siphoning Spells | buy (50), swap option | magicka back on kills if Channeled Focus isn't enough |
| 14 | Bracing Anchor | buy (50), swap option | block-heavy fights (in for Expert Evasion) |
| 15 | Pain's Refuge + Bastion | buy (50), swap options | the PvP defensive pair |

*Everything above the swap-option rows is the 1200 budget; the swap rows come online later.*

### 🟢 GREEN (Craft)

**Slot:** Steed's Blessing.

| # | Star | Action |
|---|---|---|
| 1 | **Steed's Blessing** | **SLOT** (50) — out-of-combat speed |
| 2 | Treasure Hunter | buy (needs ~35 connector points) — better chest loot |
| 3 | Gilded Fingers | buy — more gold |
| 4 | Liquid Efficiency | buy — potions sometimes not consumed |
| 5 | Meticulous Disassembly | buy — better refining |
| 6 | Anything else | taste — nothing here affects combat |

---

## Skill line passives

Rule of thumb: **buy every passive in every line you have a skill slotted from.** Skill points are abundant. Priority order if you're short:

- **Aedric Spear** (Puncturing Sweep, Luminous Shards, Everlasting Sweep) — all 4 — HIGH, and two are bigger than this page said. **Spear Wall** grants **Minor Berserk *and* Minor Protection for 6 seconds** on every Aedric Spear activation — on a Sweep spammable that's **+5% damage done and −5% damage taken, permanently**, not just mitigation. **Balanced Warrior** was reworked in U51 to give Armor per Templar ability slotted *and* Weapon/Spell Damage scaled off your total Armor plus a flat amount per Templar ability slotted (no cap) — so a class-heavy bar is now worth damage as well as armour. **Piercing Spear** is +12% Critical Damage while an Aedric Spear ability is slotted
- **Dawn's Wrath** (Radiant Glory) — all 4; **Illuminate** and **Enduring Rays** (longer DoTs) matter, and **Restoring Spirit** cuts ability costs (helps sustain) — HIGH
- **Mages Guild** (Degeneration) — **Might of the Guild** (damage while a Mages Guild ability is slotted) and the rest of the line; level it by collecting Lorebooks — HIGH
- **Restoring Light** (Channeled Focus, Ritual of Retribution, Honor the Dead) — all 4; **Master Ritualist**, **Light Weaver**, and **Sacred Ground** feed your heal engine directly — HIGH
- **Dual Wield** (Puncturing Sweep is cast off it, Quick Cloak) — the flat damage passives + Twin Blade and Blunt — HIGH
- **Destruction Staff** (back bar) — Tri Focus, Penetrating Magic, Ancient Knowledge, Elemental Force
- **Medium Armor** — Dexterity, Agility — HIGH; **Light/Heavy Armor** — stat passives for your single pieces
- **Soul Magic** (if you slot Warding Contingency) — the line passives
- **Undaunted** — **Undaunted Mettle** (your 5/1/1 pays out fully) — HIGH
- **Alchemy** — Medicinal Use — HIGH; **Racial** — all

---

## 6. SHOPPING LIST (in priority order)

1. **Craft Order's Wrath; buy Deadly Strike from a guild trader** — you own both traits; this is your entire endgame body/weapon/jewelry, no grind
2. **Slimecraw** 1pc helm — **vet Wayrest Sewers I** (the helm drops there; the Undaunted chest gives only the shoulders)
3. **Ring of the Pale Order** — Antiquities (keep it; it's the fixture)
4. **Scribing** (Gold Road) → Warding Contingency for the defensive slot (or skip it and run Living Dark — no scribing needed)
5. **Crushing Wall inferno staff** — vet Maelstrom Arena (optional, small Blockade gain)
6. **Ansuul's Torment** — Sanity's Edge, only for grouped/interrupt fights later
7. Keep: Slimecraw, Ring of the Pale Order, Order's Wrath, Deadly Strike

---

*Sources: Hyperioxes U50 Magicka Templar Solo build (soloed vet HM March of Sacrifices, ~67.4k). Skill morphs and lines verified vs ESO-Hub / UESP / Fextralife U50 tooltips; Solar Barrage confirmed as a morph of Solar Flare (Dawn's Wrath), Solar Prison as a morph of Nova, Luminous Shards and Blazing Spear as the two morphs of Spear Shards, and Degeneration as a morph of Entropy (Mages Guild — not scribed). **Puncturing Sweep does not grant Major Brutality — that's Biting Jabs' buff — which is why Degeneration is on the base bar.** Elemental Susceptibility promoted from swap to base bar to match the live build. Class Mastery names verified vs ESO-Hub / Alcast U50 Class Mastery lists. Warding Contingency scripts flagged to confirm in-game. PvP is directional — cross-check the current Alcast U50 Templar PvP page, metas rotate seasonally. In-game tooltips override any guide. Revision date: 2026-08-18.*

---

## COMPANION

**Default pick: Isobel, built Tank.** All Heavy / Bolstered armor, Quickened jewelry + 1H sword & shield. Bar order: Provoke → Solar Ward → Beam of Reproach → Holy Ground → On Guard, Ult Baneslayer. She holds aggro off you (worth more than any companion heal, since Puncturing Sweep + Pale Order + Bastion of Light already heal you), and her Penetrating Strikes buffs your light-attack weaving — the discipline that keeps your magicka sustain honest.

**Alternatives worth knowing:** **Zerith-Var (Tank)** applies Major Breach — free penetration that can free a bar slot. **Azandar (Tank)** brings Major and Minor Vulnerability, best-rated for Infinite Archive.

Full details for all eight companions, including farming perks and gear traits: see `../shared/companions.md`.
