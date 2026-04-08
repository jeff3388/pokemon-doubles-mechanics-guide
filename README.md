# Pokémon Doubles Mechanics Guide — VGC Rules, Targeting, and Doubles-Only Interactions

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Last Commit](https://img.shields.io/github/last-commit/twjojo/pokemon-doubles-mechanics-guide)
![Stars](https://img.shields.io/github/stars/twjojo/pokemon-doubles-mechanics-guide)

A complete reference for **mechanics unique to Pokémon Doubles (VGC format)** — covering targeting, spread moves, field effects, and interactions that don't exist in singles. Essential reading for singles players transitioning to VGC, and a useful reference for experienced doubles players.

---

## Contents

- [Doubles vs Singles: Key Differences](#doubles-vs-singles-key-differences)
- [Targeting System](#targeting-system)
- [Spread Move Mechanics](#spread-move-mechanics)
- [Protect Mechanics](#protect-mechanics)
- [Redirection](#redirection)
- [Field Effects in Doubles](#field-effects-in-doubles)
- [Speed and Turn Order](#speed-and-turn-order)
- [Fainted Pokémon Effects](#fainted-pokémon-effects)
- [Interaction Reference](#interaction-reference)
- [Common Mechanic Mistakes](#common-mechanic-mistakes)

---

## Doubles vs Singles: Key Differences

| Mechanic | Singles | Doubles |
|----------|---------|---------|
| Active Pokémon | 1 vs 1 | 2 vs 2 |
| Spread moves | All moves hit 1 target | Some moves hit both opponents simultaneously |
| Spread damage penalty | N/A | ×0.75 for moves hitting 2 opponents |
| Targeting | Always hits opponent | Player chooses target each turn |
| Ally targeting | Not possible | Some moves target your own partner |
| Fake Out | Rarely used | Core mechanic (only works turn 1 in battle) |
| Redirection | Impossible | Rage Powder / Follow Me redirects targeted moves |
| Speed ties | Common | More impactful; affects both Pokémon simultaneously |
| Trick Room | Minor format niche | Full competitive archetype |
| Field effects | Weather + Terrain | Weather + Terrain + Tailwind + Trick Room + Rooms |

---

## Targeting System

### Move Targets in Doubles

Every move has a targeting type that determines what it can hit:

| Target Type | Description | Examples |
|------------|-------------|---------|
| `single-opponent` | One opponent of your choice | Most attacking moves |
| `both-opponents` | Both opponents (spread) | Earthquake, Rock Slide, Heat Wave |
| `ally` | Your partner only | Helping Hand, Heal Pulse |
| `all-adjacent` | Both opponents + your partner | Earthquake (hits ally too!) |
| `ally-side` | Your entire side | Tailwind, Wide Guard, Aurora Veil |
| `opponent-side` | Opponent's entire side | Spikes, Stealth Rock (not used in VGC) |
| `field` | Entire field | Trick Room, Gravity, Magic Room |
| `self` | User only | Protect, Swords Dance, Nasty Plot |

### Earthquake Hits Allies

**This is the most common targeting mistake in VGC.**

Earthquake's target is `all-adjacent` — it hits **your partner** as well as both opponents:

```
❌ Wrong assumption: Earthquake only hits opponents
✅ Correct: Earthquake hits your partner too (at ×0.75 damage)

Workaround: Partner uses Protect, or partner is Flying-type / has Levitate
```

**Common Earthquake users:** Koraidon, Groudon, Garchomp, Landorus-T  
**Common Earthquake partners:** Incineroar (partner uses Protect or is Fire/Flying type)

### Rock Slide vs Stone Edge in Doubles

```
Rock Slide: hits both opponents at ×0.75, 90% accuracy, 30% flinch
Stone Edge: hits one opponent at full power, 80% accuracy, high crit ratio

Doubles preference: Rock Slide (spread chip + flinch) over Stone Edge
```

---

## Spread Move Mechanics

### The ×0.75 Modifier

Any move that targets **both opponents simultaneously** deals 75% of its calculated damage to each target:

```
Spread Damage = floor(Normal Damage × 0.75)
```

This applies to each target independently — both opponents take 75% damage.

**Does NOT apply to:**
- Moves that hit a single chosen opponent
- Moves that hit only your ally
- Self-targeting moves

### Spread Move List (Common VGC Moves)

| Move | Type | Raw BP | Effective BP (×0.75) |
|------|------|--------|---------------------|
| Earthquake | Ground | 100 | 75 |
| Rock Slide | Rock | 75 | 56.25 |
| Blizzard | Ice | 110 | 82.5 |
| Heat Wave | Fire | 95 | 71.25 |
| Discharge | Electric | 80 | 60 |
| Origin Pulse | Water | 110 | 82.5 |
| Precipice Blades | Ground | 120 | 90 |
| Astral Barrage | Ghost | 120 | 90 |
| Dazzling Gleam | Fairy | 80 | 60 |
| Hyper Voice | Normal | 90 | 67.5 |

### Helping Hand + Spread Interaction

Helping Hand (+50%) and the spread penalty (×0.75) **both apply:**

```
Helped spread move = base × 1.5 × 0.75 = base × 1.125

Net result: +12.5% over unboosted spread move
Net result: −25% vs Helping Hand on a single-target move
```

Helping Hand is more valuable on **single-target moves** targeting the same opponent as the partner.

---

## Protect Mechanics

### Why Protect Is Core in Doubles

In singles, Protect is a minor defensive tool. In doubles, Protect is a **core strategic move** used every game:

1. **Scouting** — See what the opponent targets before committing
2. **Stalling field effects** — Let Trick Room turns expire, or wait for weather to run out
3. **Avoiding Fake Out** — Use Protect on your setter when opponent has a Fake Out user
4. **Double Protect** — One Pokémon attacks while the other is safe (force 2v1 on one target)
5. **Protecting the sweeper** — Redirect + Protect combo to let a Pokémon attack freely

### Protect Variants

| Move | Priority | Effect | Notes |
|------|----------|--------|-------|
| Protect | +4 | Full immunity 1 turn | Universal, stacks poorly |
| Detect | +4 | Full immunity 1 turn | Same as Protect, different move |
| Spiky Shield | +4 | Immune + damages contact attackers | Blocks Fake Out |
| King's Shield | +4 | Immune + −2 Atk if contact | Used by Aegislash |
| Wide Guard | +3 | Blocks spread moves for entire side | Critical in doubles |
| Quick Guard | +3 | Blocks priority moves for entire side | Blocks Fake Out for the whole side |

### Consecutive Protect Failure

Using Protect (or Detect) twice in a row has reduced success:
```
Turn 1 Protect: 100% success
Turn 2 Protect: ~33% success (roughly)
Turn 3 Protect: ~11% success (roughly)
```

**Wide Guard and Quick Guard reset this counter.** Alternating between Protect and Wide Guard avoids the consecutive failure penalty.

### Feint — Breaking Protect

Feint (priority +2) breaks Protect for that turn AND removes Wide Guard from the entire field:

```
Feint removes:
- Protect (that specific Pokémon)
- Wide Guard (the entire side)
- Quick Guard (the entire side)
```

This is rare in VGC but relevant when an opponent spams Wide Guard.

---

## Redirection

Redirection is a doubles-exclusive mechanic where a support Pokémon pulls all single-target moves to itself.

### How It Works

When Amoonguss uses Rage Powder (or Indeedee-F uses Follow Me):
- All **single-target** moves from both opponents are redirected to the user
- **Spread moves are NOT redirected** (Earthquake still hits both)
- **Ally-targeting moves** (Helping Hand) are not affected

```
Amoonguss uses Rage Powder:
→ Opponent A's single move → hits Amoonguss
→ Opponent B's single move → hits Amoonguss
→ Opponent A's spread move (Rock Slide) → NOT redirected, still hits both
```

### Rage Powder vs Follow Me

| Move | User | Priority | Can Target Allies | Notes |
|------|------|----------|-------------------|-------|
| Rage Powder | Amoonguss | +2 | Yes | Bug type — doesn't work on Grass-type opponents (rarely relevant) |
| Follow Me | Indeedee-F | +3 | Yes | Normal type, no type restrictions |

Follow Me has higher priority than Rage Powder — it activates before Rage Powder in the same turn.

### Beating Redirection

1. **Spread moves** — Hit both opponents, bypass redirection
2. **Safety Goggles on the attacker** — Ignores Rage Powder specifically (Bug-type)
3. **Taunt the redirector** — Blocks Rage Powder / Follow Me (status move)
4. **KO the redirector** — Fastest solution; one turn of unprotected partner
5. **Stalwart / Propeller Tail ability** — Moves with these abilities ignore redirection
6. **Target the redirector directly** — Choose the redirector as your target; redirect of a move targeting the redirector itself doesn't apply

---

## Field Effects in Doubles

### Trick Room

```
Duration:  5 turns (not 4)
Priority:  −7 (lower than almost every move)
Effect:    Reverses Speed order; slowest Pokémon move first
Ends:      Can be cancelled early by using Trick Room again
```

**Critical doubles interaction:** Trick Room has −7 priority. A Fake Out user (priority +3) acts before TR is set. This is why Fake Out is used to stop TR setters.

### Tailwind

```
Duration:  4 turns (not 5)
Priority:  0 (Prankster gives +1, acting before non-priority moves)
Effect:    Doubles Speed of all Pokémon on your side for 4 turns
Ends:      Cannot be manually cancelled
```

### Terrain

All terrains affect only **grounded** Pokémon (non-Flying, non-Levitate):

| Terrain | Effect on Grounded Pokémon | Setter |
|---------|--------------------------|--------|
| Electric | +30% Electric damage; blocks sleep | Miraidon (Hadron Engine) |
| Psychic | +30% Psychic damage; blocks priority (not self) | Indeedee-F (Psychic Surge) |
| Grassy | +30% Grass damage; restores 1/16 HP/turn; Grassy Glide +1 priority | Rillaboom (Grassy Surge) |
| Misty | ×0.5 Dragon damage; blocks status conditions | Whimsicott (manual Misty Terrain) |

### Wide Guard Coverage

Wide Guard blocks ALL spread moves — including moves from your own partner:

```
Your Incineroar uses Wide Guard
→ Opponent's Earthquake blocked ✅
→ Your own partner's Earthquake also blocked (but why would you do this?)
```

---

## Speed and Turn Order

### How Turn Order Works

Within the same priority bracket, faster Pokémon moves first. Four Pokémon act per turn, ordered by Speed:

```
Priority +4 (Protect) → Priority +3 (Fake Out, Rage Powder) → Priority 0 (most moves)
Within each priority bracket: faster Pokémon first
Speed tie: random 50/50
```

### All Four Pokémon Act Each Turn

In doubles, **both players' Pokémon all choose moves simultaneously**, and all four act in Speed order (highest first, or lowest first under Trick Room).

### Trick Room and Speed

Under Trick Room, the Speed order is **completely reversed within each priority bracket:**

```
Under Trick Room:
- Iron Hands (50 Speed) moves before Flutter Mane (135 Speed)
- But: Fake Out (+3 priority) still goes before all normal moves
- Priority brackets are NOT affected by Trick Room — only the order within brackets
```

### Paralysis and Speed

Paralysis halves Speed stat:
```
Halved Speed = floor(original Speed / 2)
```

A paralyzed Pokémon has 25% chance to be "fully paralyzed" (cannot move that turn).

---

## Fainted Pokémon Effects

### Supreme Overlord (Kingambit, Chien-Pao)

Each fainted ally boosts Attack and Special Attack:
```
+10% per fainted ally, max +50% at 5 fainted allies
Applies when the Pokémon enters battle
Recalculated on each switch-in
```

In doubles, allies faint faster — Supreme Overlord stacks accumulate quickly in a long game.

### Beast Boost (Ultra Beasts)

Raises the highest stat each time the Pokémon KOs an opponent. In doubles, you're more likely to get multiple KOs, making Beast Boost snowball faster.

### Soul-Heart (Magearna)

Raises Special Attack each time any Pokémon faints — including your own allies. In doubles, allies faint more frequently, giving more boosts.

---

## Interaction Reference

### Fake Out Interactions

| Scenario | Result |
|----------|--------|
| Fake Out vs Protect | Protect succeeds; Fake Out flinch does not apply |
| Fake Out vs Quick Guard | Quick Guard blocks Fake Out for the whole side |
| Fake Out vs Inner Focus | Inner Focus prevents flinch |
| Fake Out vs Steadfast | Steadfast raises Speed when flinched — Fake Out triggers Steadfast |
| Fake Out vs Amoonguss redirect | Rage Powder redirects Fake Out to Amoonguss |
| Fake Out turn 2 | Fails — Fake Out only works on the first turn the user is in battle |

### Earthquake Interactions

| Scenario | Result |
|----------|--------|
| EQ vs Flying partner | Does not hit Flying-type partner |
| EQ vs Levitate partner | Does not hit partner with Levitate |
| EQ vs Protecting partner | Protect blocks EQ on that Pokémon |
| EQ vs Wide Guard | Wide Guard blocks EQ for the entire side |
| EQ vs Underground (Dig) | Hits Pokémon using Dig for 2× damage |
| EQ vs Grounded Flying (Gravity) | Under Gravity, Flying-types are grounded; EQ hits them |

### Redirection Interactions

| Scenario | Result |
|----------|--------|
| Rage Powder vs Spread move | Spread moves are NOT redirected |
| Rage Powder vs Grass-type attacker | Rage Powder does NOT redirect moves from Grass-type Pokémon |
| Follow Me vs Psychic Terrain | Follow Me does not interact with terrain |
| Rage Powder vs Safety Goggles | Safety Goggles ignores powder moves; Rage Powder doesn't redirect Safety Goggles holder's moves |
| Redirect vs Helping Hand | Helping Hand targets an ally; not affected by redirection |

---

## Common Mechanic Mistakes

### 1. Forgetting Earthquake Hits Your Partner

**Mistake:** Using Earthquake without checking if partner is protected.  
**Fix:** Either have partner use Protect, ensure partner is Flying-type / Levitate, or use a different move.

### 2. Not Knowing Which Moves Are Spread

**Mistake:** Thinking Heat Wave targets one opponent.  
**Fix:** Learn the spread move list. Heat Wave, Blizzard, Discharge, Rock Slide, and Earthquake are the most common mistakes.

### 3. Using Protect Consecutively Without Alternating

**Mistake:** Protect → Protect → Protect (each failing more often).  
**Fix:** Alternate with Wide Guard, or use a different move between Protects.

### 4. Assuming Rage Powder Blocks Spread Moves

**Mistake:** Thinking Amoonguss's Rage Powder will protect your partner from Rock Slide.  
**Fix:** Rage Powder only redirects **single-target** moves. Rock Slide still hits both opponents (and if your partner is on the opposing side — they're always an opponent in standard format).

### 5. Not Counting Trick Room Turns

**Mistake:** Setting TR and not tracking when it expires.  
**Fix:** Count: TR lasts 5 turns including the turn it's set. Turn 1 (set) → Turns 2-5 (TR active) → Turn 6 (TR ends).

### 6. Triggering Steadfast with Fake Out

**Mistake:** Using Fake Out on a Pokémon with Steadfast, giving it +1 Speed.  
**Fix:** Know your opponent's ability. Lucario, Gallade, and Justified Pokémon with Steadfast should not be Fake Out targets.

---

## Related Resources

- [VGC strategy guides — pokestats.cc](https://pokestats.cc/guides) — Team building guides explaining how doubles mechanics shape competitive archetypes
- [VGC damage calculator — pokestats.cc](https://pokestats.cc/pokedex/damage-calculator) — Calculate spread move damage at ×0.75 modifier for Level 50 VGC
- [Pokémon Showdown](https://pokemonshowdown.com) — Practice doubles mechanics in a free browser simulator

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to add interactions, fix mechanic descriptions, or contribute edge case documentation.

---

## License

MIT License.
