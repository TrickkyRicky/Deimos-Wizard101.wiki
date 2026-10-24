# Playstyles

Combat automation in Deimos is driven by a **Playstyle** — a small text-based strategy language that tells the bot what to cast each round. This page documents every keyword, target, condition, and operator the parser accepts as of the current `multi-targeting` branch.

A Playstyle is loaded via the **Combat Config** tab (Import → Set Playstyles) or used as the default `default_config` in `src/config_combat.py`.

## Strategy structure

A Playstyle is one or more **lines**. Each line is either an unconditional priority list or a **round-specific** list pinned to one round number.

```
{1} <round 1 priorities>
{2} <round 2 priorities>
<priorities used in any round not pinned above>
```

- `{N}` at the start of a line locks that line to round `N`. Multiple `{N}` lines are allowed.
- A line without `{N}` is an **infinite-rounds** line — used in any round that has no pinned line.
- Multiple infinite-rounds lines can appear. Each one is used for one round, in order, and then the list repeats (line 1, line 2, line 1, line 2, ...). `{N}` lines do not take part in this rotation: if rounds 1 and 2 are pinned, round 3 uses the first infinite line.

Within a line, **moves are separated by `|`**. The bot evaluates them left to right and casts the first one whose condition passes (or the first whose move can find a candidate card if no condition is set).

```
?(enemy.harmful_wards < 3) any<trap> @ enemy | any<damage> @ enemy
```

Round 1: trap if enemy has fewer than 3 harmful wards, otherwise hit with any damage spell.

## Move config

Each priority entry has the shape:

```
[?(condition)] <move> [@ <target>] [& <move> [@ <target>] ...]
```

- `?(condition)` — optional gating predicate. If present and false, the entry is skipped.
- `<move>` — what to cast (a spell, a named card, or a special action).
- `@ <target>` — who to cast on. Defaults to the first enemy if omitted (where applicable).
- `& <move> @ <target>` — chain multiple moves in a single round entry. Each move-target pair is run in sequence.

## Moves

### Spell selection

Three forms of spell selection exist:

| Form | Example | Meaning |
|---|---|---|
| `any<type>` | `any<damage>` | Pick any card in hand whose effects match the spell type(s). |
| Named card (unquoted) | `Frost Giant` | Match by exact name (case-insensitive substring). Multi-word names such as `Deer Knight` or `Ship of Fools` can be written without quotes. |
| Quoted literal | `"Sharpened Blade - Amulet"` | Match by exact literal name (case-sensitive, with escapes). |

You can combine multiple type filters with `&`:

```
any<damage&aoe>            # an AoE damage card
any<heal&heal_self>        # a heal-self card
any<damage&gambit(harmful_wards,3)>   # a damage card that gambits 3 harmful wards
```

All filters must hold simultaneously for a candidate to qualify.

### Spell types

These are accepted inside `any<...>`:

| Keyword | Selects |
|---|---|
| `damage` | Single-target damage |
| `aoe` | AoE damage |
| `heal` | Heal (self or other) |
| `heal_self` | Heal targeting self |
| `heal_other` | Heal targeting another |
| `blade` | Outgoing-damage charm on self |
| `charm` | Charm on enemy |
| `ward` | Ward on self |
| `trap` | Ward on enemy |
| `enchant` | Enchant (treasure card boost) |
| `aura` | Charm/ward effect targeting `self` with a positive round count (a true aura) |
| `global` | Charm/ward effect with `target_global` target |
| `polymorph` | Polymorph |
| `shadow` | Shadow pip spell |
| `shadow_creature` | Shadow creature |
| `pierce` | Pierce |
| `prism` | Prism |
| `dispel` | Dispel |
| `inc_damage` | Incoming damage modifier |
| `out_damage` | Outgoing damage modifier |
| `inc_heal` | Incoming heal modifier |
| `out_heal` | Outgoing heal modifier |
| `mod_damage` | Damage-modifying enchant |
| `mod_heal` | Heal-modifying enchant |
| `mod_pierce` | Pierce-modifying enchant |
| `req_met` | Card with at least one currently-active conditional-effect branch (any requirement type — hanging effects, school, pips, health, etc.) |
| `gambit(...)` | See [Verbs](#verbs) |
| `clear(...)` | See [Verbs](#verbs) |
| `echo(...)` | See [Verbs](#verbs) |
| `swap(...)` | See [Verbs](#verbs) |

### Verbs

Wizard101 has four broad ways spells interact with hanging effects (charms, wards, over-time effects, auras). Each is exposed as a verb keyword.

#### `gambit(<hanging_type>[, <count>])`

Matches cards that **consume your own beneficial-X or the enemy's harmful-X for a bonus**. Disposition baked into the type pins which side; an unspecified disposition matches both.

```
any<gambit(harmful_charms)>          # any card that gambits harmful charms (target side)
any<gambit(beneficial_wards)>        # any card that gambits self's beneficial wards
any<gambit(harmful_wards,3)>         # require at least 3 harmful wards on enemy
any<gambit(charms)>                  # either side accepted
```

#### `clear(<hanging_type>[, <count>])`

Matches cards that **consume your own harmful-X or the enemy's beneficial-X for a bonus** (the inverse of gambit).

```
any<clear(harmful_over_time)>        # consume own harmful HoT
any<clear(beneficial_charms,2)>      # consume 2 enemy beneficial charms
```

#### `echo(<hanging_type>[, <count>])`

Matches cards that **read a hanging effect on the enemy and apply the same category to the caster** — e.g. enemy has a beneficial charm → you gain a beneficial charm.

```
any<echo(beneficial_charms)>         # mirror a beneficial charm from enemy to self
any<echo(beneficial_wards)>          # mirror a beneficial ward from enemy to self
```

The matcher checks (1) a requirement reading the **target** side of the named category (with the requested disposition, or both halves if no disposition is given), AND (2) the branch's output applies a hanging-category effect targeting the caster. Echo never reads caster-side requirements — it's strictly a target→self mirror.

#### `swap(<hanging_type>[, <count>])`

Matches cards that **exchange N hanging effects of a specific (category, disposition) between caster and target** — e.g. `swap(harmful_wards)` is a "swap traps" spell that puts your traps on the enemy and the enemy's on you.

```
any<swap(harmful_wards)>             # swap traps (disposition harmful, ward category)
any<swap(beneficial_charms)>         # swap beneficial charms
any<swap(harmful_over_time)>         # swap harmful HoTs
```

> **Note:** `swap()` is only defined for charms, wards, and over-time effects. `swap(<aura>)` will silently match nothing — the game has no `swap_aura` effect type.

#### Hanging type names

Each category exposes plural canonical names plus singular aliases. All combine with `beneficial_` / `harmful_` prefixes (or no prefix for "either side").

| Category | Canonical | Alias | Disposition forms |
|---|---|---|---|
| Charms | `charms` | `charm` | `beneficial_charms`, `harmful_charms` (and the singular variants) |
| Wards | `wards` | `ward` | `beneficial_wards`, `harmful_wards` |
| Over-time | `over_time` | `ot` | `beneficial_over_time`, `harmful_over_time` (and the `ot` variants) |
| Auras | `auras` | `aura` | `beneficial_auras`, `harmful_auras` (and singular `beneficial_aura`, `harmful_aura`) |

Dropping the disposition prefix (`gambit(charms)` instead of `gambit(beneficial_charms)`) means "either side counts."

The optional second argument to `gambit/clear/echo/swap` is the **minimum count** (default 1, must be ≥ 1) — `gambit(harmful_wards, 3)` requires at least 3 harmful wards.

### Special moves

| Move | Action |
|---|---|
| `pass` | Pass the round. |
| `willcast` | Triggers the willcast slot (pet-card auto-casts). |
| `draw` | Draw a card. |
| `draw(N)` | Draw up to N cards (capped at hand size). |
| `discard @ spell(<filter>)` | Discard a card from hand that matches the filter, e.g. `discard @ spell(any<prism>)`. Discarding is free and does not use up your turn. |

`discard` reports success even when no matching card is in hand, so chain it with a real move using `&`:

```
discard @ spell(any<prism>) & any<damage> @ boss
```

### Enchants

Append an enchant in `[brackets]` immediately after the spell:

```
any<damage>[colossal] @ enemy
any<damage>[any<mod_damage>] @ enemy   # any damage-mod enchant
"Frost Giant"["Sharpened"] @ enemy
```

A second enchant slot is supported with another `[...]` block:

```
any<damage>[colossal][monstrous] @ enemy
```

Enchants are optional: if no matching enchant is in hand, the cast proceeds unenchanted.

## Targets

Use `@` to specify the target.

| Target | Meaning |
|---|---|
| `self` | The casting wizard. |
| `boss` | The boss in combat (the enemy flagged as boss). |
| `enemy` | The first enemy. |
| `enemy(N)` | The Nth enemy (zero-indexed). |
| `ally` | The first ally. |
| `ally(N)` | The Nth ally. |
| `enemies` | All enemies (multi-target select-all). |
| `allies` | All allies (multi-target select-all, includes self). |
| `aoe` | Treat target as full-board AoE. |
| `<name>` | Named participant (unquoted, by display name). |
| `"<name>"` | Named participant (quoted literal). |
| `spell(<filter>)` | Target a spell card in hand matching the filter (used for enchant targeting, e.g. `Sharpened @ spell(any<blade>)`). |
| `select(<targets>)` | Multi-target selection: e.g. `select(enemy(0), enemy(2))`. |

Multi-target spells (cards using `multi_target_enemy` / `multi_target_friendly`) are auto-detected. If you target a single enemy on a multi-target card, the bot wraps it in a list and clicks confirm. To select multiple specific targets you can use either `select(enemy(0), enemy(1))` or the equivalent bare comma list `enemy(0), enemy(1)`. To target every enemy or ally, use `enemies` / `allies`.

## Conditions

A condition is `?(<target>.<attribute> <op> <value>[%])`.

```
?(self.health < 25%) any<heal_self> @ self
?(enemy.harmful_wards < 3) any<trap> @ enemy
?(self.beneficial_charms >= 4) any<damage> @ enemy
```

### Condition targets

| Form | Meaning |
|---|---|
| `self` | The casting wizard. |
| `boss` | The boss enemy. |
| `enemy` | First enemy. |
| `enemy(N)` | Nth enemy. |
| `ally` | First ally. |
| `ally(N)` | Nth ally. |
| `any(enemies)` | Group: true if any enemy matches. |
| `all(enemies)` | Group: true if all enemies match. |
| `avg(enemies)` | Group: average across enemies satisfies the comparison. |
| `any(allies)` / `all(allies)` / `avg(allies)` | Same for allies. |

### Comparison operators

`<`, `<=`, `>`, `>=`, `==`, `!=`

### Values

Numeric. Append `%` to compare against the attribute's percent of its max (e.g. `health < 25%` means current health below 25% of `max_health`). Percent mode requires a companion `max_<attribute>` awaitable to exist on `CombatMember`; if it doesn't, the condition silently evaluates as false.

### Attributes

Two kinds of attributes are supported:

**1. Member attributes** — any zero-argument awaitable on a `CombatMember`. Common ones:

- `health` — current health (use `%` for fraction of `max_health`)
- `mana` — current mana (use `%` for fraction of `max_mana`)

- `school` — the participant's school, compared against a school **name** (see below)

(Any other awaitable attribute on `CombatMember` works — the parser doesn't whitelist them.)

#### School conditions

`school` is compared against a school name, so no school IDs are needed. Only `==` and `!=` are allowed, and `%` does not apply.

```
?(boss.school == death) any<prism> @ boss
?(enemy(1).school != fire) any<damage> @ enemy(1)
?(any(enemies).school == ice) any<aoe> @ enemies
?(all(enemies).school != storm) any<ward> @ self
```

Valid names (case-insensitive, underscores optional): `fire`, `ice`, `storm`, `myth`, `life`, `death`, `balance`, `sun`, `moon`, `star`, `shadow`, `gardening`, `castle_magic`, `whirly_burly`, `fishing`, `cantrips`. An unknown name is reported as an error when the Playstyle is loaded.

A condition on `boss` is false when the fight has no boss, including `boss.school != death`. Use `all(enemies)` or `enemy(N)` for fights that may not have a boss.

**2. Hanging-effect counts** (pseudo-attributes) — automatically generated from the registry:

| Attribute | Counts |
|---|---|
| `charms` / `beneficial_charms` / `harmful_charms` | Charms on participant (with disposition filter). |
| `wards` / `beneficial_wards` / `harmful_wards` | Wards. |
| `over_time` / `beneficial_over_time` / `harmful_over_time` | Over-time effects. (Aliases: `ot`, `beneficial_ot`, `harmful_ot`.) |
| `auras` / `beneficial_auras` / `harmful_auras` | Auras (always 0 or 1 — the engine caps auras at one per side). |

Singular variants (`charm`, `ward`, `aura`) work too.

## Round specifiers

Pin a line to a specific round with `{N}`:

```
{1} any<trap> @ enemy
{2} any<aura> @ self
any<damage> @ enemy
```

Round 1: trap. Round 2: aura. Every other round: hit.

## Examples

### Simple farmer

Hit the boss every round, fall back to enemy if no boss:

```
any<damage> @ boss | any<damage> @ enemy
```

### Setup → ramp → spam

```
?(enemy.harmful_wards < 3) any<trap> @ enemy
| ?(self.beneficial_charms < 1) any<blade> @ self
| any<damage>[colossal] @ enemy
```

### Aura + gambit combo

```
?(enemy.harmful_wards < 3) any<trap> @ enemy
| ?(self.beneficial_auras < 1) any<aura> @ self
| ?(enemy.harmful_wards >= 3) any<damage&gambit(beneficial_auras)&gambit(harmful_wards,3)>[colossal] @ enemy
| any<damage> @ enemy
```

Set up 3 traps and an aura, then cast a damage spell that gambits both for bonus damage, fallback to plain damage.

### Heal-when-low

```
?(self.health < 30%) any<heal_self> @ self | any<damage> @ enemy
```

### Multi-target select

```
"Tempest" @ select(enemy(0), enemy(2)) | any<damage> @ enemy
```

### Echo build

```
?(enemy.beneficial_charms >= 1) any<echo(beneficial_charms)>[any<mod_damage>] @ enemy
| any<damage> @ enemy
```

When the enemy has any beneficial charm, fire an echo spell (which mirrors that charm category to self) with a damage enchant. Otherwise plain hit.

### Prism only against Death enemies

```
?(boss.school == death) any<prism> @ boss | any<damage> @ boss
?(boss.school != death) discard @ spell(any<prism>) & any<damage> @ boss
```

If the boss is Death school, cast the prism on it. Otherwise discard the prism and attack in the same turn.

### Fast farming with a Death prism, Berserk and big spells

For fights with several enemies and no guaranteed boss:

```
{1} ?(boss.school == death) any<prism> @ boss
| ?(enemy(0).school == death) any<prism> @ enemy(0)
| ?(enemy(1).school == death) any<prism> @ enemy(1)
| ?(enemy(2).school == death) any<prism> @ enemy(2)
| ?(enemy(3).school == death) any<prism> @ enemy(3)
| ?(all(enemies).school != death) discard @ spell(any<prism>) & any<blade & out_damage>[sharp] @ self
| any<blade & out_damage>[sharp] @ self
{2} any<blade & out_damage>[sharp] @ self | Berserk @ self
Berserk @ self | Scarecrow @ enemies | Deer Knight @ enemies | Ship of Fools @ enemies
```

- Round 1: prism the first Death enemy. If no enemy is Death, discard the prism and cast a sharp blade instead.
- Round 2: cast a sharp blade if one is in hand, otherwise Berserk.
- Round 3 onward: the first castable spell from the last line, so Berserk, then Scarecrow (needs 7 pips), then Deer Knight, then Ship of Fools. Spells that are not in hand or not affordable are skipped.

### Round-pinned opener

```
{1} any<blade> @ self
{2} any<trap> @ enemy
{3} any<damage> @ enemy
any<damage> @ enemy
```

## Notes

- Lines are tried top-to-bottom each round. The first move whose condition passes (and whose card is castable) is selected.
- If no priority matches, the bot **passes**.
- A `Playstyle` is reloaded each time you click **Set Playstyles** in the GUI.
- Debug traces (`[REQ-DBG]`, `[COND-DBG]`, `[MT-DBG]`, `[INSPECT]` deck dump) can be enabled by setting the environment variable `DEIMOS_COMBAT_DEBUG=1` before launching Deimos.
