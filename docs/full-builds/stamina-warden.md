---
hide:
  - navigation
  - toc
---

# Pure Stamina Warden Master Guide — Update 50
### Solo PvE • Group Content • PvP • CP Roadmap (1200 → 1800)

**Character:** Stamina Warden, pure class (no subclass), Class Mastery active
**Verified against:** Hyperioxes U50 Stamina Warden Solo Build (June 2026) — soloed Veteran Dread Cellar, parses 72.8k
**Philosophy:** Status-effect engine. Everything you cast procs Burning/Chilled/Concussed/Poisoned, and your Class Masteries convert those procs into raw damage and healing. Bull Netch constantly purges debuffs off you — some fights get dramatically easier just from that.
**Weapon note:** this is the **melee** Stam Warden — dual daggers, up close. Want to fight at range with real bow skills instead? That's a dedicated guide → [Stamina Warden — Bow](stamina-warden-bow.md).

**Jump to:** [Class Mastery (pick 2 — stay pure class)](#0-class-mastery-pick-2-stay-pure-class) · [SOLO PvE](#1-solo-pve-skills) · [GEAR](#2-gear) · [GROUP CONTENT (dungeons/trials)](#3-group-content-dungeonstrials-adaptation-notes) · [PvP (Cyrodiil & Battlegrounds)](#4-pvp-cyrodiil-battlegrounds) · [Skill line passives](#skill-line-passives-buy-these-with-skill-points) · [Champion Points](#5-champion-points-spend-order-1200-1800) · [SHOPPING LIST](#6-shopping-list) · [COMPANION](#companion)

---

## 0. Class Mastery (pick 2 — stay pure class)

| Mode | Mastery 1 | Mastery 2 | Situational |
|---|---|---|---|
| Default | **Wild Adaptation** (333 Wpn/Spell Dmg per status effect on target, max 1665) | **Glacial Obstinance** (Bond with Nature also triggers on Winter's Embrace casts; +15% Wpn/Spell Dmg for 10s if at full health after the heal) | **Green-Keeper's Hide** replaces Glacial Obstinance if you need survivability (−3% damage taken per status effect on your attacker, max −15%) |

---

## 1. SOLO PvE — Skills

### Base Setup

| Front Bar (Dual Daggers*) | Back Bar (Ice Staff) |
|---|---|
| 1. **Bloody Soul** (scribed — Wield Soul, *Soul Magic*; scripts: Bleed / Druid's Resurgence / Resolve) | 1. Lotus Blossom (morph of Lotus Flower, *Green Balance*) |
| 2. Deep Fissure (morph of Scorch, *Animal Companions*) | 2. Winter's Revenge (morph of Impaling Shards, *Winter's Embrace*) |
| 3. Bull Netch (morph of Betty Netch, *Animal Companions*) | 3. Elemental Susceptibility (morph of Weakness to Elements, *Destruction Staff*) |
| 4. Arctic Blast (morph of Arctic Wind, *Winter's Embrace*) | 4. Elemental Blockade (morph of Wall of Elements, *Destruction Staff*) |
| 5. **Bloody Burst** (scribed — Soul Burst, *Soul Magic*; scripts: Bleed / Lingering Torment / Resolve) | 5. **Chilling Contingency** (scribed — Ulfsild's Contingency, *Mages Guild*; scripts: Frost / Lingering Torment / Force) |
| **Ult:** Wild Guardian (morph of Feral Guardian, *Animal Companions*) — *slotted for the 5% crit damage passive only — the bonus comes from **slotting** an Animal Companions ability, not from summoning. Never summon it, never spend ult on it. ⚠️ Confirm Feral Guardian's Ultimate cost on the tooltip in-game* | **Ult:** Northern Storm (morph of Sleet Storm, *Winter's Embrace*) — AoE damage + **50 Weapon/Spell Damage per tick, stacking to 450** + **Major Protection (−10% damage taken)** |

**What each does:**
- **Wield Soul** — spammable that restores 600 Stam+Mag per cast AND provides Major Resolve. Sustain and armor from your spammable.
- **Deep Fissure** — big hit + Major AND Minor Breach (your armor shred, no group needed)
- **Bull Netch** — stamina over time, Major Brutality, and constant debuff purging
- **Arctic Blast** — 20s AoE DoT that procs Chilled; doubles as a self-heal with no enemies around
- **Soul Burst** — AoE spammable DoT + Minor Resolve
- **Lotus Blossom** — Major Savagery + passive healing on every light/heavy attack (feeds Glacial Obstinance)
- **Winter's Revenge** — ground DoT with elevated status-proc chance; massive with Chilled procs
- **Elemental Susceptibility** — applies Burning + Chilled + Concussed every 7.5s, feeding Wild Adaptation stacks, plus Minor Vulnerability and Minor Maim via the procs. **U51 gave it a 3,240 Magicka cost** — it was free until 28 September 2026. On a stamina build that is the single most expensive thing on your bars; it's still worth the press for a 30-second Breach plus the status engine, but it is no longer a free pre-buff you spam
- **Every Animal Companions skill slotted = +5% crit damage each** (Advanced Species passive) — that's why Wild Guardian just sits there

*\*Dual daggers are the default (best damage, up-close). Want to fight at range with real bow skills? That's a separate guide → [Stamina Warden — Bow](stamina-warden-bow.md), which leans into Poison Injection / Endless Hail / Cutting Dive. (A plain bow front bar on *this* build is only −4.8% and needs zero skill changes, since it runs no weapon-line front-bar skills. Lightning staff −2.8%, Inferno −3.0%.)*

### Situational swaps (drop Winter's Revenge first, then Arctic Blast)
- **Resolving Vigor** (*Alliance War > Assault*) — burst-damage fights; replaces Soul Burst (both give Minor Resolve)
- **Living Trellis** (*Green Balance*) — spammable heal for sustained-pressure fights
- **Shimmering Shield** (morph of Crystallized Shield, *Winter's Embrace*) — massive shield vs projectiles only; situational but absurd where it works
- **Silver Leash** (*Fighters Guild*) — chain/stack trash packs
- **Ulfsild's with Gladiator's Tenacity script** — trades DoT for 8% damage reduction
- **Revealing Flare** (*Alliance War > Support, rank 7*) — passive Major Protection for the hardest fights
- **Precognition ult** (*Psijic Order*) — mandatory for a few solo-impossible stuns (Zaan etc.)

### Rotation — a sweep, not a checklist
Think of it as **"lay the ground, then live on the front bar."**

1. **Back bar, top to bottom:** Bull Netch (1s early) → Elemental Susceptibility → Elemental Blockade → Winter's Revenge. Fire **Northern Storm** here when it's ready.
2. **Swap to daggers.** Deep Fissure → Arctic Blast → Soul Burst → Ulfsild's (1s early).
3. **Wield Soul as filler.** That's your spammable and light-attack weave.
4. When the back-bar timers blink, swap back, re-sweep 1, swap forward. Repeat.

**Pre-buff:** Lotus Blossom, Bull Netch, Arctic Blast, Soul Burst, Deep Fissure, Ulfsild's.

**Lotus Blossom runs on its own timer — keep it out of the sweep.** It lasts **60 seconds**, so re-casting it every back-bar pass burns GCDs and resources you can't spare on this build. Pre-buff it, then only re-press it about once a minute (or after a death/phase reset). The source deliberately leaves it out of the repeating rotation for exactly this reason.

---

## 2. GEAR

### Overland (Base)

**Armor weight: 4 Medium / 3 Light** base and overland — Medium's Dexterity and Agility passives are the stamina build's damage core, but with **The Thief** on you're short on penetration, so three Light pieces buy it back through Light Armor's Concentration. **Instanced: 6 Medium / 1 Light**, because instanced content switches the Mundus to **The Lover** — the penetration now comes from the stone, so you can trade the Light pieces back for Medium's damage passives.

| Slot | Weight | Trait | Enchant | Set | Notes |
|---|---|---|---|---|---|
| Head | Medium | Divines | Stamina | Slimecraw | 1pc = 657 Crit Chance. Any monster helm works — you only get its **1-item** stat line, so compare those, not the procs ([why](../shared/gear-math.md)) |
| Shoulders | Medium | Divines | Stamina | Sul-Xan's Torment | |
| Chest | Medium | Divines | Stamina | Aerie's Cry | Warden class set — Infinite Archive. **U51: Eagle's Mark now procs off a Light *or* Heavy Attack**, so heavy-attack weaving no longer skips it |
| Hands | **Light** | Divines | Stamina | Aerie's Cry | Light in the base/overland 4/3 split |
| Belt | **Light** | Divines | Stamina | Aerie's Cry | always Light |
| Legs | Medium | Divines | Stamina | Aerie's Cry | |
| Boots | **Light** | Divines | Stamina | Aerie's Cry | Light in the base/overland 4/3 split |
| Necklace + Ring 1 | — | Bloodthirsty | Physical Harm | Sul-Xan's Torment | Rockgrove |
| Ring 2 | — | — (mythic) | — | **Ring of the Pale Order** | the unkillable button |
| Front bar | — | Charged | Poison + Shock | Sul-Xan daggers | melee default |
| Back bar | — | Infused | Weapon Damage | Crushing Wall Ice Staff | vMA |

*For instanced content, shift Hands + Boots (or any two Light slots other than the belt) **back to Medium** for the 6/1 split, and switch the Mundus to The Lover at the same time — the two go together. In-game tooltips override — confirm on your bar.*

**Note:** no Heavy piece here, so you forgo the third Undaunted Mettle tier — the Medium passives outweigh it on this build. If you'd rather have Mettle's full bonus, swap one Medium piece to Heavy (Reinforced) for a small survivability gain.

**Per-fight swap — Sul-Xan's Torment needs adds.** Its proc feeds off enemies dying, so in a fight with **no adds** it does close to nothing. Swap it out there; **Whorl of the Depths** is the strongest fallback for those fights (and stays fine everywhere else, so it's a reasonable default if you'd rather not swap).

**Fallback ladders (no trial gear needed):**
- Body: Aerie's Cry → Aegis Caller (Unhallowed Grave, −3.9%) → Tide-Born Wildstalker (crafted, −5.5%) → Order's Wrath (crafted)
- Weapons/jewelry: Sul-Xan → Whorl of the Depths → Aegis Caller → Symmetry of the Weald (West Weald overland) → Order's Wrath / Tide-Born (crafted, ~−5%)

**Mundus:** The Thief for base/overland (paired with 4 Medium / 3 Light) → **The Lover for instanced content** (paired with 6 Medium / 1 Light — The Lover is where the penetration comes from once the Light pieces come off) → The Lady for brutal content
**Attributes:** 64 Stamina → 32/32 → 64 Health for the nastiest fights (only −4.7% damage)
**Food:** Orzorga's Smoked Bear Haunch (Jewels of Misrule = budget). Full damage: Braised Rabbit + Tri-Stat/Heroism pots.
**Potions:** Armor potions (Bugloss + Mountain Flower + Mudcrab Chitin) — 5,280 armor uptime
**Race:** Nord for hard content (Rugged ≈ 5–7% mitigation); Khajiit/Dark Elf +3.5% damage

---

## 3. GROUP CONTENT (dungeons/trials) — adaptation notes

The solo build works fine in normal/vet 4-mans as-is. For optimized group DPS:

| What changes | Do this | Why |
|---|---|---|
| **Mythic** | Drop **Pale Order** → complete your 3rd Sul-Xan jewelry piece | Healers exist |
| **Elemental Susceptibility** | **Keep it** — a tank supplying Major Breach does *not* free this slot | Deep Fissure already covers Breach, so Susceptibility is on the bar for the **status effects** (Burning/Chilled/Concussed), which feed Wild Adaptation and Force of Nature. Only losing the status-effect engine would free it |
| **Deep Fissure's breach role** | Drop it if debuffers cover Major Breach | Redundant once the group supplies it |
| **Northern Storm** | Stays excellent | Personal damage + Major Protection through trial mechanics |

The group rotation differs enough that I won't guess it here — check the current Warden DPS build at **hyperioxes.com/eso/warden-builds** before a progression trial.

---

## 4. PvP (Cyrodiil & Battlegrounds)

Warden PvP staples translate well from this kit. Verified against Alcast's U50 **Stamina Warden "Assault"** build; season metas rotate, so confirm current pieces before investing.

### PvP bar

| Front Bar (Dual Wield or Two-Handed) | Back Bar (Bow) |
|---|---|
| 1. Deep Fissure (morph of Scorch, *Animal Companions*) — delayed burst + Major Breach / Minor Vulnerability | 1. Winter's Revenge (morph of Impaling Shards, *Winter's Embrace*) — ground AoE + snare |
| 2. Polar Wind (morph of Arctic Wind, *Winter's Embrace*) — burst heal scaling off **max health** | 2. Growing Swarm (morph of Swarm, *Animal Companions*) — ranged DoT that spreads |
| 3. Shimmering Shield (morph of Crystallized Shield, *Winter's Embrace*) — eats projectiles | 3. Lotus Blossom (morph of Lotus Flower, *Green Balance*) — Major Savagery + heal on light attack |
| 4. Bull Netch (morph of Betty Netch, *Animal Companions*) — Major Brutality **and** a purge every few seconds | 4. Living Trellis (*Green Balance*) — heal-over-time plus a burst heal on expiry |
| 5. Resolving Vigor (morph of Vigor, *Alliance War → Assault*) — heal-over-time | 5. Silver Leash (*Fighters Guild*) — the pull, for dragging someone off a keep wall |
| **Ult:** Northern Storm (morph of Sleet Storm, *Winter's Embrace*) — brawler ult, personal damage + Major Protection | **Ult:** Precognition (*Psijic Order*) — the unblockable stun |

!!! note "Polar Wind and Arctic Blast are the same skill"
    They're both morphs of **Arctic Wind**, so you can only run one. The solo build takes **Arctic Blast** for the instant heal-and-stun; PvP takes **Polar Wind** for the bigger max-health-scaled burst heal.

!!! note "How these bars were built"
    **The arrangement is ours; the skills are verified.** No published PvP bar was copied — these were assembled from skills already verified elsewhere in this guide, using standard PvP structure (pressure, burst, heal and CC on the front; buffs, shield, mobility on the back).

    **Re-checked 2026-09-26** against ESO-Hub's individual skill pages, once network access to the source sites was restored. Every skill's name, skill line and effect is confirmed current; several descriptions were corrected in that pass, and a base skill that had been slotted in place of a morph was fixed.

    **Nearest published reference:** Alcast's U50/U51 Stamina Warden PvP build, **"Assault"**. Compare against it before spending gold, and treat these bars as a tested-by-nobody starting point rather than a parse-proven list. **Update 51 (28 Sept 2026) reworks the Major/Minor buff system, Mundus Stones and class passives** — re-verify after it lands.

| | PvP setup |
|---|---|
| **Carries over** | Deep Fissure burst timing, **Shimmering Shield** (projectile-heavy Cyrodiil is its natural habitat), Bull Netch purge, Arctic Blast as an instant self-heal + stun morph, Northern Storm as a brawler ult |
| **Swap in — Polar Wind** *(Winter's Embrace)* | Your burst heal — max-health scaling, PvP gold |
| **Armour & stats** | **Heavy armor**, ~30k health, **Impen** traits, Health/tri-stat enchants — high burst and mobility while staying tanky |
| **Sets** | **Clever Alchemist** + **New Moon Acolyte** — both dump a huge amount of Weapon Damage, which scales your damage *and* your heals |
| **Monster set** | **Balorgh** — ultimate-scaling burst |
| **CP — Blue** | **Ironclad + Duelist's Rebuff** in, for Deadly Aim + Fighting Finesse |
| **CP — Red** | Boundless Vitality, Fortified, **Bastion** (Shimmering Shield + Bastion is a real combo), Pain's Refuge |
| **⚠️ Constraint** | ArzyeL's current Stam Warden PvP is a *subclassing* build, so it's **not for you** — subclassing disables Class Mastery. Alcast's "Assault" is the pure-class-compatible reference |

*Sources: [Alcast U50 Stam Warden "Assault" PvP build](https://alcasthq.com/eso-stamina-warden-pvp-build/) (+ [ArzyeL Stam Warden PvP](https://arzyelbuilds.com/eso-stamina-warden-pvp-build/), a subclassing variant). Season metas rotate — the live pages and in-game tooltips override.*

---

## Skill line passives — buy these with skill points

Rule of thumb: **buy every passive in every line you have a skill slotted from.** Priorities if you're short:

- **Animal Companions:** all — **Advanced Species** (+5% crit damage per slotted skill) is the whole reason Wild Guardian sits on the bar.
- **Winter's Embrace:** all — Arctic Blast, Winter's Revenge, and Northern Storm live here.
- **Green Balance:** all — Lotus Blossom lives here.
- **Dual Wield + Destruction Staff:** the flat-damage passives — both weapon lines are on your bars.
- **Medium Armor:** all — Dexterity and Agility are this build's damage core.
- **Undaunted:** Undaunted Mettle — HIGH.
- **Fighters Guild:** Slayer — HIGH.
- **Alchemy:** Medicinal Use (longer potion buffs).
- **Racial:** all.

---

## 5. Champion Points — Spend Order (1200 → 1800)

At CP 1200 you have ~400 points per color; at 1800, ~600. **Each table is in the order you actually unlock it** — the tree opens outward from the center, so buy top to bottom and every row is reachable by the time you get to it (connector stars come before the deeper stars they gate). The **`Slot`** line names the active stars for that tree — buy those as soon as the tree lets you reach them, and fill the passives as you path through. Exact node adjacency shifts a little with which stars you pick, so glance at the in-game tree to confirm.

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

**Slot (4):** Master-at-Arms · Deadly Aim · Fighting Finesse · **Force of Nature** (base/overland) — the damage slots sit near the center, so they come first. **Instanced content swaps Force of Nature → Wrathful Strikes**, because The Lover is supplying your penetration there and Force of Nature's penetration stops being the scarce thing.

| # | Star | Action | What it does for you |
|---|---|---|---|
| 1 | **Master-at-Arms** | **SLOT** (50) | +direct damage |
| 2 | **Deadly Aim** | **SLOT** (50) | +single-target damage |
| 3 | **Fighting Finesse** | **SLOT** (50) | bigger crits |
| 4 | **Wrathful Strikes** | buy (50), **instanced SLOT** | flat damage on everything — this is the *instanced* slot, in for Force of Nature once you're on The Lover |
| 5 | Precision | buy max (20) | crit chance |
| 6 | Piercing | buy max (20) | armor penetration |
| 7 | **War Mage** *or* **Mighty** | buy max (30) | **+100 Weapon and Spell Damage** — War Mage for **Magical** (Magic/Flame/Frost/Shock), Mighty for **Martial** (Physical/Poison/Disease/Bleed). Same **Extended Might** cluster as Piercing above, so you're already standing there. **Both DKs are Flame → War Mage.** |
| 8 | **Flawless Ritual** *or* **Battle Mastery** | buy max (40) | +30% per stage to apply a status effect — Flawless Ritual for **Magical**, Battle Mastery for **Martial**. Also Extended Might; take the one matching the star above |
| 9 | Eldritch Insight | buy max (20) | max magicka |
| 10 | Tireless Discipline | buy max (20) | max stamina |
| 11 | Blessed | buy max (20) | your heals hit harder |
| 12 | Quick Recovery | buy max (20) | healing received |
| 13 | Hardy | buy max | −direct damage (Staving Death cluster; minimum connectors to path in) |
| 14 | Elemental Aegis | buy max | −elemental damage |
| 15 | Preparation | buy max | −damage, always on |
| 16 | **Force of Nature** | **SLOT** (50) — base/overland | 660 penetration per status effect (up to 3300) — this build stacks status effects constantly, so it caps fast. This is the **base/overland** slot (with The Thief); swap it out for Wrathful Strikes in instanced content, where The Lover covers penetration. Buy it as early as the tree lets you reach it |
| 17 | **Reaving Blows** | buy (50), swap option | heals off direct damage |
| 18 | Ironclad / Duelist's Rebuff / Enduring Resolve / Unassailable | buy (50), swap options | direct / single-target / DoT / AoE mitigation for specific fights |

*Everything above the swap-option rows is the 1200 budget; the swap rows come online later.*

### 🔴 RED (Fitness)

**Slot (4):** Boundless Vitality · Fortified · Rejuvenation · Bloody Renewal — Boundless Vitality and Fortified are central; the deeper slots sit further out, so the connectors below come before them.

| # | Star | Action | What it does for you |
|---|---|---|---|
| 1 | **Boundless Vitality** | **SLOT** (50) | max health |
| 2 | **Fortified** | **SLOT** (50) | armor |
| 3 | **Rejuvenation** | **SLOT** (50) | resource recovery |
| 4 | Hero's Vigor | buy max | max health |
| 5 | **Tireless Guardian** | buy max (20) | Block costs **20 less Stamina per stage — up to 400 less per block.** A central star, reachable this early, and the best answer to a melee build bleeding Stamina on defence |
| 6 | **Fortification** | buy max (30) | +2% damage blocked per stage — also central. **Savage Defense** (−45 Stamina per stage off Bash, max 30) is the third of this group |
| 7 | Tumbling | buy max | cheaper dodge rolls |
| 8 | Sprinter + Hasty | minimum points | connectors to reach deeper stars |
| 9 | **Bloody Renewal** | **SLOT** (50) | 1500 stamina on kills |
| 10 | Defiance | buy max | mitigation |
| 11 | Mystic Tenacity | buy max | less stun/fear time |
| 12 | Celerity | buy (50), swap option | movement-heavy fights |
| 13 | Bracing Anchor | buy (50), swap option | block-heavy fights |
| 14 | Siphoning Spells | buy (50), swap option | magicka sustain in add-heavy fights |
| 15 | Pain's Refuge | buy (50), swap option | −damage while debuffed — nasty-boss swap |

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

## 6. SHOPPING LIST
1. **Scribing** (Gold Road) — Wield Soul, Soul Burst, Ulfsild's are three of your twelve slots
2. **Aerie's Cry** — Infinite Archive (Warden class set)
3. **Crushing Wall Ice Staff** — vet Maelstrom Arena
4. **Slimecraw** — vet Wayrest Sewers I
5. **Ring of the Pale Order** — Antiquities (if this is a new character; account-wide if collected)
6. **Sul-Xan's Torment** — Rockgrove; until then crafted Tide-Born/Order's Wrath at ~−5%

*Source: Hyperioxes U50 Stamina Warden Solo Build (verified, June 2026 revision). Skill names current as of U50 — trust in-game tooltips over any guide. Revised 2026-08-16.*

---

## COMPANION

**Default pick: Isobel, built Tank.** All Heavy / Bolstered armor, Quickened jewelry + 1H sword + shield. Bar order: Provoke → Solar Ward → Beam of Reproach → Holy Ground → On Guard, Ult Baneslayer. She holds aggro off you (worth more than any companion heal given Pale Order already heals you), and her Penetrating Strikes buffs your light-attack weaving.

**Alternatives worth knowing:** **Zerith-Var (Tank)** applies Major Breach via Sepulchral Chill — free penetration that can free a bar slot. **Azandar (Tank)** brings Major AND Minor Vulnerability, best-rated companion for Infinite Archive.

**Craft Telvanni Efficiency** (5pc crafted) and wear it when the companion is doing real work — it halves their ability cooldowns. Swap back to your damage set when you're carrying.

Full details for all eight companions, including farming perks and gear traits: see `../shared/companions.md`.
