---
hide:
  - navigation
  - toc
---

# Pure Stamina Sorcerer Master Guide — Update 50
### Solo PvE • Group Content • PvP • CP Roadmap (1200 → 1800)

**Character:** Stamina Sorcerer, pure class (no subclass), Class Mastery active
**Verified against:** Hyperioxes U50 *Solo Stamina Sorcerer* (soloed vet HM Scalecaller Peak, ~69.9k on the 6M dummy) plus Alcast/ESO-Hub/UESP for individual skills and the U50 Class Mastery pass. Hyperioxes and ESO-Hub are egress-blocked from this machine, so morphs were confirmed off search snippets, not the live page — anything I couldn't fully pin is flagged ⚠️. Revision date at the bottom.
**Philosophy:** A crit-fueled self-healing engine. **Critical Surge** heals you every time you crit (once a second), **Hurricane** wraps you in Major Resolve and a growing physical AoE, and **Pale Order** stacks heal-per-damage on top. You crit constantly, so you heal constantly — staying alive is mostly automatic, and Crystal Weapon shreds armor so everything else lands harder.

> **Confidence key:** ✅ verified against a current U50 source · ⚠️ confirm the exact morph/numbers on your own bar (in-game tooltips beat every guide, including this one).

**Weapon note:** this is the **melee** Stam Sorc — dual daggers, medium armor, up close, the household default. It shares its whole skeleton (Hurricane / Critical Surge / Bound Armaments / Greater Storm Atronach) with your [Magicka Sorcerer](magicka-sorcerer.md) — same class, stamina stat. If you want the *magicka* flavor of this class instead, that guide is the sibling.

**Jump to:** [Class Mastery (pick 2 — stay pure class)](#0-class-mastery-pick-2-stay-pure-class) · [SOLO PvE](#1-solo-pve-skills) · [GEAR](#2-gear) · [GROUP CONTENT](#3-group-content-adaptation-notes) · [PvP (Cyrodiil & Battlegrounds)](#4-pvp-cyrodiil-battlegrounds) · [Champion Points](#5-champion-points-spend-order-1200-1800) · [SHOPPING LIST](#6-shopping-list) · [COMPANION](#companion)

---

## 0. Class Mastery (pick 2 — stay pure class)

Subclassing disables Class Mastery entirely (you'd lose both picks). You are pure class for exactly this reason — never subclass this character.

⚠️ *An earlier version of this page claimed all four Sorcerer masteries scale off the **higher** of your Max Magicka/Stamina. That was unsourced and has been removed — check each mastery's own tooltip for what it scales off before you count on it.*

| Situation | Mastery 1 | Mastery 2 |
|---|---|---|
| **Default (daggers)** — *our pick, see the note below* | **Conservation of Energy** — upgrades Blood Magic to refund on *any* costed ability. ⚠️ **U51 cut the return from 2% to 1.5% of Max Magicka and Stamina per proc** (and Blood Magic's heal from 5%/10% to 3%/6%), so the numbers this page used to quote are about a quarter high. Still your sustain engine and still the answer to the shortfall that plagues your DK — just a smaller one. | **Font of Power** — upgrades Exploitation to work on any Sorc ability and grants **+11% Weapon/Spell Damage** for 10s (scales off your Max Stamina). Your biggest single damage pick, costs nothing defensive. |
| **Need survivability** | Conservation of Energy | **Calculated Defense** replaces Font of Power — a Max-Health damage shield every time you start a cast, plus **6%** Weapon/Spell Damage to you and nearby group members if the shield doesn't break. |
| **Execute-heavy / add packs** | Conservation of Energy | **Static Reverberation** replaces Font of Power — **U51 took its proc chance 5% → 20% and its cooldown 300ms → 100ms, but restricted it to Sorcerer ability damage.** On a dagger bar full of Sorc abilities that's a real buff, and it moves this option up. Chance-on-damage Shock proc that scales with the target's missing health (the old Implosion, tuned down). Big in the last 30%. |

**Our deviation, stated plainly:** the live source's default pairing appears to be **Conservation of Energy + Static Reverberation**. We run **Conservation of Energy + Font of Power** instead and demote Static Reverberation to the execute/add-pack swap, because Font of Power's flat Weapon/Spell Damage is up all fight while Static Reverberation only pays out below half health. That's *our* call, not the source's — if you want the source-faithful setup, take Static Reverberation as Mastery 2.

*Masteries verified vs Alcast's U50 Class Mastery breakdown — ⚠️ confirm the live numbers on your bar; ZOS tunes these between seasons.*

---

## 1. SOLO PvE — Skills

### Base Setup

| Front Bar (Dual Daggers*) | Back Bar (Bow — ⚠️ read the Major Breach flag below) |
|---|---|
| 1. **Crystal Weapon** (morph of Crystal Shard, *Dark Magic*) — stamina spammable; second hit **shreds the target's armor** ✅ | 1. **Hurricane** (morph of Lightning Form, *Storm Calling*) — **Major Resolve** + Minor Expedition + a physical AoE that ramps up to +120% damage the longer it's up ✅ |
| 2. **Rending Slashes** (morph of Twin Slashes, *Dual Wield*) — physical bleed DoT + Minor Maim on the target (they hit *you* softer) ✅ | 2. **Endless Hail** (morph of Volley, *Bow*) — ground physical DoT; carries your back-bar weapon enchant ✅ |
| 3. **Deadly Cloak** (morph of Blade Cloak, *Dual Wield*) — AoE physical DoT + a defensive line that reduces **area** damage taken. ⚠️ It is *not* Minor Protection (an earlier version said it was) — confirm the exact wording in-game | 3. **Poison Injection** (morph of Poison Arrow, *Bow*) — poison DoT that deals **up to +120% more to enemies under 50% health** — your execute ✅ |
| 4. **Bound Armaments** (morph of Bound Armor, *Daedric Summoning*) — **Major Savagery** (crit) passively; light/heavy attacks build stacks, **fire at 4** ✅ | 4. **Elemental Susceptibility** (morph of Weakness to Elements, *Destruction Staff*) — applies **Major Breach (−5,948 armor)** for 30s plus Burning/Chilled/Concussed. **U51 gave it a 3,240 Magicka cost** (it was free before 28 September 2026) — one press per boss out of a pool a stamina build barely uses, so keep it, but stop treating it as free. ⚠️ Destruction Staff line, so it only works on a bar with a **destro staff** equipped — see the flag |
| 5. **Critical Surge** (morph of Surge, *Storm Calling*) — **Major Brutality** + **heals you ~3300 on any crit, once per second** — the survivability core ✅ | 5. **Resolving Vigor** (morph of Vigor, *Assault*) — burst self-heal; Minor Resolve. *Scribed alt if you'd rather: a self-heal grimoire — you have scribing.* ⚠️ |
| **Ult: Greater Storm Atronach** (morph of Summon Storm Atronach, *Daedric Summoning*) — big Shock hit + stun; ally can pop **Charged Lightning** for Major Berserk | **Ult: Greater Storm Atronach** — same ult both bars so it's always ready |

> ⚠️ **Major Breach flag — the one thing to sort out before you build this.**
> Nothing in the old base setup applied **Major Breach**, and Razor Caltrops was sitting in the situational swaps. That's ~5,948 armor left on every target you fight, which is a bigger loss than any gear choice on this page. **Elemental Susceptibility is now on the base bar** — the live Hyperioxes Stam Sorc slots it (it was free to cast when that page was written — **U51 gave it a 3,240 Magicka cost**, which doesn't change the recommendation but does mean one deliberate press rather than a spam) and explicitly warns that replacing the back-bar weapon is troublesome *because* Elemental Susceptibility is that strong for solo play.
>
> The catch: it's a **Destruction Staff** ability, so it can only be slotted on a bar carrying a destro staff. That means the source's back bar is very likely a **destruction staff, not a bow** — which would also mean **Endless Hail**, **Poison Injection** and the **Master's Bow** upgrade path below are *our* additions, not the source's. **This page has not been rewritten around that**; it's flagged instead. **Re-verify the back-bar weapon in-game / against the live page before you commit gold.**
>
> If you'd rather keep the bow back bar today: slot **Razor Caltrops** (*Alliance War > Assault*) in Elemental Susceptibility's place — it's stamina, works with any weapon, and also gives Major Breach. **Barbed Trap** (Minor Force) moves to the situational swaps either way; if you can find the slot, put it back.

*\*Dual daggers are the household default — best damage, up close, where you like to play. The **bow lives on the back bar** purely to load DoTs (Endless Hail, Poison Injection) and hold your buffs; you spend the fight on the front daggers bar. Prefer to fight at range full-time? The class also runs as a two-staff/bow-front magicka build — see the [Magicka Sorcerer](magicka-sorcerer.md) sibling.*

### Situational swaps (line sources called out)
- **Razor Caltrops** (*Alliance War > Assault*) — AoE DoT **+ Major Breach**; the **bow-compatible** stand-in for Elemental Susceptibility (see the flag above)
- **Barbed Trap** (morph of Trap Beast, *Fighters Guild*) — **Minor Force** (+10% crit damage) + DoT; the build's only Minor Force, so slot it back the moment you free a slot
- **Hardened Ward** (morph of Conjured Ward, *Daedric Summoning*) — a big 6s shield; in for Deadly Cloak on a scary boss (shield + Pale Order + Critical Surge = very hard to kill)
- **Streak / Bolt Escape** (*Storm Calling*) — the class teleport; mobility fights or cheesing mechanics (Storm Calling's escape is the best in the game)
- **Camouflaged Hunter** (*Fighters Guild*) — Minor Berserk on flank crits + a burst; it's your only Minor Berserk source, since a 1pc Slimecraw doesn't provide any
- **Precognition ult** (*Psijic Order*) — the solo-impossible-stun breaker (Zaan, etc.)

### Rotation (priority sweep — not a step counter)
Play it as **two sweeps**, not a 12-step list:

- **Back-bar sweep (every ~10s, or when a DoT drops):** Greater Storm Atronach when ready → Hurricane → Endless Hail → Poison Injection → **Elemental Susceptibility** (or Razor Caltrops on a bow bar) → swap.
- **Front-bar sweep (where you live):** light-attack-weave **Crystal Weapon** as your spammable, refresh **Rending Slashes** and **Deadly Cloak** when they expire, **fire Bound Armaments at 4 stacks**, and **keep Critical Surge up** (recast ~1s early — it's your heartbeat heal). Vigor whenever you dip.

**Pre-buff (before the pull):** Critical Surge → Hurricane → Bound Armaments (start stacking) → Deadly Cloak.

**Your stamina note:** Conservation of Energy + Bound Armaments both reward clean **light-attack weaving** — the same weave gap that starves your DK will starve this character too. If sustain feels tight, the fix is the weave and casting Critical Surge on time, **not** more recovery gear. Absorb Stamina glyph on the back-bar bow is the gear-side backstop if you still need it.

---

## 2. GEAR

**Armor weight: 5 Medium / 1 Light / 1 Heavy** — Medium for the stamina damage passives (Dexterity crit, Wind Walker stamina recovery — useful since blocking/rolling drains stamina), one Light and one Heavy so all three tiers of **Undaunted Mettle** fire (max Health/Magicka/Stamina per *distinct* weight worn). This is the melee/medium household default.

| Slot | Weight | Trait | Enchant | Set | Notes |
|---|---|---|---|---|---|
| Head | Medium | Divines | Stamina | Slimecraw **(1pc monster — 657 Crit Chance)** | you own it |
| Shoulders | Medium | Divines | Stamina | Order's Wrath | you craft it |
| Chest | **Heavy** | Divines | Stamina | Order's Wrath | the Heavy Mettle tier |
| Hands | Medium | Divines | Stamina | Order's Wrath | |
| Belt | **Light** | Divines | Stamina | Order's Wrath | |
| Legs | Medium | Divines | Stamina | Order's Wrath | |
| Boots | Medium | Divines | Stamina | Deadly Strike | |
| Necklace + Ring 1 | — | Bloodthirsty | Weapon Damage | Deadly Strike | |
| Ring 2 | — | — (mythic) | — | **Ring of the Pale Order** | heal-per-damage — a fixture, never dropped for solo |
| Front daggers | — | Nirnhoned / Sharpened | Poison + Weapon Damage | Deadly Strike (2 pieces) | melee default |
| Back bow | — | Infused | Weapon Damage (or Absorb Stamina) | Deadly Strike (2 pieces) | keeps Deadly Strike at 5pc on **both** bars |

*Because **both** weapon sets are Deadly Strike, you keep the full 5-piece on the front daggers bar AND the back bow bar — no dead-bar problem. **Deadly Strike boosts damage-over-time and channeled abilities by 15%**, and this build is a pile of DoTs (Hurricane, Endless Hail, Poison Injection, Rending Slashes, Deadly Cloak) — so it's near-BiS *and* craftable. **Order's Wrath** (5 body) is crit damage + crit chance, also craftable. Slimecraw 1pc + Pale Order finish it. Everything here is owned or you craft it — buildable today. In-game tooltips override.*

*Why only one monster piece: Ring of the Pale Order takes the mythic slot, and 12 gear slots only stretch to 5 + 5 + 1 monster + 1 mythic. So the helm is a **pure stat line** — Slimecraw's 2-piece Minor Berserk can never fire here. Slimecraw's 657 Critical Chance is the default because you already own it; if your Offensive Penetration is under the 18,200 cap, a penetration helm (Valkyn Skoria's 1-piece is 1,487 Offensive Penetration) is the better stat. Check your character sheet. See [Gear slot math](../shared/gear-math.md).*

**Fallback ladders (owned first):**
- Body: Order's Wrath → **Ansuul's Torment** (Sanity's Edge, ~+3–4% single target) → the Sorc class set for a class-set build (Infinite Archive) → any crafted crit set while you farm
- Weapons/jewelry: Deadly Strike (guild traders, near-BiS for DoTs) → **Aegis Caller** / **Sul-Xan's Torment** trial swaps → **Master's Bow** on the back bar to super-charge Endless Hail — ⚠️ this whole bow upgrade path assumes the bow back bar, which is the part flagged for re-verification above; don't buy it until that's settled
- For a pushed parse, check the live [Hyperioxes Stamina Sorcerer solo build](https://hyperioxes.com/eso/solo/stamina-sorcerer-build) — it's the primary source and gets re-tuned each season; the Order's Wrath + Deadly Strike core above is the "buildable today, clears everything" answer.

**Mundus:** The Thief (crit) → **The Lady** for brutal content (more resistances alongside Hurricane)
**Attributes:** 64 Stamina → shift toward Health (only ~−6%) as fights demand
**Food:** a Stamina + recovery dish (e.g. Lava Foot Soup-and-Saltrice, or Artaeum Takeaway Broth for tri-stat) — Conservation of Energy covers most of your sustain
**Potions:** Increase Power potions default (Dragonthorn + Blessed Thistle + Wormwood → Weapon Crit + Weapon Power + stamina return); Immovability pots for stun-heavy fights
**Race:** whatever the character already is — the spread is ~5%. **Redguard** is the only race with a real stamina-sustain passive if you're ever rerolling and the shortfall persists; otherwise leave it.

---

## 3. GROUP CONTENT — adaptation notes

Works as-is in normal/vet 4-mans. To optimize for a real group:

| What changes | Do this | Why |
|---|---|---|
| **Mythic** | Drop **Pale Order** → the 3rd Deadly Strike / trial-set jewelry | A group healer covers the heal |
| **Poison Injection or Barbed Trap** | Drop whichever covers penetration the tanks *already* provide | No point double-supplying it |
| **Class Mastery** | Lean **Font of Power** over Calculated Defense | Calculated Defense's group Weapon/Spell Damage matters less when you're already stacking raid buffs |
| **Armour weight** | Swap the Heavy piece back to Medium — the 6 Medium / 1 Light instanced split | Once you don't need the extra survivability |

For current trial parses, use the live group Stam Sorc builds at **hyperioxes.com/eso/sorcerer-builds** rather than this solo sheet.

---

## 4. PvP (Cyrodiil & Battlegrounds)

Stam Sorc is a strong bursty duelist — Streak mobility, Crystal Weapon burst, and Critical Surge self-healing all carry straight from PvE. Verified directionally against **Alcast's U50 Stamina Sorcerer PvP** build; **metas rotate seasonally**, so confirm current pieces before spending gold — this is directional, not a copy-paste.

### PvP bar

| Front Bar (Dual Wield) | Back Bar (Bow) |
|---|---|
| 1. Rending Slashes (morph of Twin Slashes, *Dual Wield*) — bleed pressure | 1. Hurricane (morph of Lightning Form, *Storm Calling*) — Major Resolve + growing AoE |
| 2. Crystal Weapon (morph of Crystal Shard, *Dark Magic*) — armour-shredding burst | 2. Poison Injection (morph of Poison Arrow, *Bow*) — the execute DoT |
| 3. Critical Surge (morph of Surge, *Storm Calling*) — Major Brutality **and** heal-on-crit | 3. Endless Hail (morph of Volley, *Bow*) — ranged ground pressure |
| 4. Hardened Ward (morph of Conjured Ward, *Daedric Summoning*) — shield | 4. Resolving Vigor (morph of Vigor, *Alliance War → Assault*) — heal-over-time |
| 5. Deadly Cloak (morph of Blade Cloak, *Dual Wield*) — Major Evasion + AoE damage | 5. Razor Caltrops (morph of Caltrops, *Alliance War → Assault*) — Major Breach + snare |
| **Ult:** Greater Storm Atronach (morph of Summon Storm Atronach, *Daedric Summoning*) — burst + stun | **Ult:** Precognition (*Psijic Order*) — the unblockable stun |

*Bound Armaments (morph of Bound Armor, *Daedric Summoning*) goes in front slot 5 over Deadly Cloak if you want Major Savagery and the light-attack stacks instead of Major Evasion.*

!!! note "How these bars were built"
    **The arrangement is ours; the skills are verified.** No published PvP bar was copied — these were assembled from skills already verified elsewhere in this guide, using standard PvP structure (pressure, burst, heal and CC on the front; buffs, shield, mobility on the back).

    **Re-checked 2026-09-26** against ESO-Hub's individual skill pages, once network access to the source sites was restored. Every skill's name, skill line and effect is confirmed current; several descriptions were corrected in that pass, and a base skill that had been slotted in place of a morph was fixed.

    **Nearest published reference:** Alcast's U50/U51 Stamina Sorcerer PvP build. Compare against it before spending gold, and treat these bars as a tested-by-nobody starting point rather than a parse-proven list. **Update 51 (28 Sept 2026) reworks the Major/Minor buff system, Mundus Stones and class passives** — re-verify after it lands.

| | PvP setup |
|---|---|
| **Carries over** | **Streak / Bolt Escape** (best escape in the game), **Crystal Weapon → Dizzying/Executioner** burst combos, **Hurricane** for the passive AoE + Major Resolve, **Critical Surge** healing, and **Hardened Ward** shield stacking off the Daedric Summoning line |
| **Armour & stats** | ~30k health, **Impen** traits |
| **Sets** | A burst proc set + a defensive/recovery set |
| **Mythic** | A survival mythic, if you want to lean tanky |
| **CP — Blue** | Swap toward **Ironclad + Duelist's Rebuff** |
| **CP — Red** | Boundless Vitality, Fortified, **Bastion** (for Ward), Pain's Refuge |

*Source: Alcast U50 Stamina Sorcerer PvP build — season metas rotate; the live page and in-game tooltips override. (Alcast is WebFetch-blocked here; search-snippet-level only — treat as directional.)*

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

**Slot (4):** Deadly Aim · Master-at-Arms · Fighting Finesse · Wrathful Strikes — the damage slots sit near the center, so they come first.

| # | Star | Action | What it does for you |
|---|---|---|---|
| 1 | **Deadly Aim** | **SLOT** (50) | +single-target damage — your DoTs and Crystal Weapon |
| 2 | **Master-at-Arms** | **SLOT** (50) | +direct damage (Crystal Weapon, Bound Armaments, light attacks) |
| 3 | **Fighting Finesse** | **SLOT** (50) | bigger crits — and you crit nonstop (Critical Surge + Bound Armaments) |
| 4 | **Wrathful Strikes** | **SLOT** (50) | flat damage on everything |
| 5 | Precision | buy max (20) | crit chance |
| 6 | Piercing | buy max (20) | armor penetration |
| 7 | **War Mage** *or* **Mighty** | buy max (30) | **+100 Weapon and Spell Damage** — War Mage for **Magical** (Magic/Flame/Frost/Shock), Mighty for **Martial** (Physical/Poison/Disease/Bleed). Same **Extended Might** cluster as Piercing above, so you're already standing there. **Both DKs are Flame → War Mage.** |
| 8 | **Flawless Ritual** *or* **Battle Mastery** | buy max (40) | +30% per stage to apply a status effect — Flawless Ritual for **Magical**, Battle Mastery for **Martial**. Also Extended Might; take the one matching the star above |
| 9 | Tireless Discipline | buy max (20) | max stamina |
| 10 | Eldritch Insight | buy max (20) | max magicka (feeds Conservation of Energy) |
| 11 | Blessed | buy max (20) | your heals hit harder |
| 12 | Quick Recovery | buy max (20) | healing received |
| 13 | Hardy | buy max | −direct damage (Staving Death cluster; minimum connectors to path in) |
| 14 | Elemental Aegis | buy max | −elemental damage |
| 15 | Preparation | buy max | −damage, always on |
| 16 | **Reaving Blows** | buy (50), swap option | heals off direct damage — the HPS swap for scary fights |
| 17 | Thaumaturge | buy (50), swap option | +DoT damage — in for Master-at-Arms on DoT-heavy trash |
| 18 | Ironclad / Duelist's Rebuff | buy (50), swap options | mitigation for specific hard hitters |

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
| 7 | Tumbling | buy max | cheaper dodge rolls (you dodge on stamina) |
| 8 | Sprinter + Hasty | minimum points | connectors to reach deeper stars |
| 9 | **Bloody Renewal** | **SLOT** (50) | **stamina back on kills** — add-heavy sustain, targets your shortfall |
| 10 | Defiance | buy max | mitigation |
| 11 | Mystic Tenacity | buy max | less stun/fear time |
| 12 | Siphoning Spells | buy (50), swap option | resources on kills |
| 13 | Bracing Anchor | buy (50), swap option | block-heavy fights |
| 14 | Celerity | buy (50), swap option | movement-heavy fights |
| 15 | Pain's Refuge | buy (50), swap option | −damage while debuffed — nasty-boss swap |

*Everything above the swap-option rows is the 1200 budget; the swap rows come online later.*

### 🟢 GREEN (Craft)

**Slot:** Steed's Blessing.

| # | Star | Action |
|---|---|---|
| 1 | **Steed's Blessing** | **SLOT** (50) — out-of-combat speed |
| 2 | Treasure Hunter | buy (needs ~35 connector points) — better chest loot |
| 3 | Gilded Fingers | buy — more gold |
| 4 | Liquid Efficiency | buy — potions/poisons sometimes not consumed |
| 5 | Meticulous Disassembly | buy — better refining |
| 6 | Anything else | taste — nothing here affects combat |

---

## 6. SHOPPING LIST
1. **Deadly Strike** (craftable — 8 traits, at a Malacath/Wrothgar station) — daggers + bow + 2 jewelry + boots; craftable, you own the pattern — near-BiS for this DoT build
2. **Order's Wrath** (craftable — Clockwork City station) — 5 body; also already yours
3. **Slimecraw** 1pc helm — account-wide, already yours
4. **Ring of the Pale Order** — account-wide, already yours
5. **Master's Bow** (vet Dragonstar Arena) — optional back-bar upgrade for Endless Hail once you want to push
6. **Scribing** (you have it from the DK) — covers the flexible slot-5 self-heal option

**Efficiency note:** this build is fully craftable from sets you already own — no farm required to reach "clears everything." The trial-set upgrades (Ansuul's, Aegis Caller) are strictly optional polish.

*Source: Hyperioxes U50 Solo Stamina Sorcerer (primary, verified via search snippets — the live page is egress-blocked here), Alcast U50 Class Mastery + Stam Sorc pages, ESO-Hub/UESP for individual morphs. Skills marked ⚠️ need an in-game tooltip check. Trust in-game tooltips over any guide. Revised 2026-08-18.*

---

## COMPANION

**Default pick: Isobel, built Tank.** All Heavy / Bolstered armor, Quickened jewelry + 1H sword + shield. Bar order: Provoke → Solar Ward → Beam of Reproach → Holy Ground → On Guard, Ult Baneslayer. She holds aggro off you (worth more than any companion heal given Pale Order already heals you), and her Penetrating Strikes buffs your light-attack weaving — the same weaving that fixes your sustain.

**Alternatives worth knowing:** **Zerith-Var (Tank)** applies Major Breach via Sepulchral Chill — free penetration that can free a bar slot. **Azandar (Tank)** brings Major AND Minor Vulnerability, best-rated for Infinite Archive.

**Craft Telvanni Efficiency** (5pc crafted) and wear it as a dedicated farming loadout when the companion is doing the real work — it halves their ability cooldowns. Swap back to Deadly Strike when you're carrying.

Full details for all eight companions, including farming perks and gear traits: see `../shared/companions.md`.
