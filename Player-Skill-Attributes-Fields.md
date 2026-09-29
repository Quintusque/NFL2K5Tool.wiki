# Player Skill Attributes Field Reference

This page documents the valid values for the "Skills" tab fields in the Player
editor. Raw rating stats plus the handful of special-cased fields that sit
alongside them (`Position`, `PowerRunStyle`, `DevelopmentArchetype`, `JerseyNumber`).
Bio/physical fields (`Height`, `Weight`, `BodyType`) technically live on the
**Appearance** tab in code, but are included here too since `PlayerValidator`
checks them together with position for realism.

## Core rating stats

`Speed`, `Agility`, `PassArmStrength`, `Stamina`, `KickPower`, `Durability`,
`Strength`, `Jumping`, `Coverage`, `RunRoute`, `Tackle`, `BreakTackle`,
`PassAccuracy`, `PassReadCoverage`, `Catch`, `RunBlocking`, `PassBlocking`,
`HoldOntoBall`, `PassRush`, `RunCoverage`, `KickAccuracy`, `Leadership`,
`Composure`, `Scramble`, `Consistency`, `Aggressiveness`

- **Type:** single raw byte, stored directly
- **Standard range:** 0–99
- **No range validation is currently performed on write.** Any integer 0–255 will
  be accepted and written as-is (values above 99 aren't meaningful to the game and
  aren't checked for).

## Position

Must be one of: `QB`, `K`, `P`, `WR`, `CB`, `FS`, `SS`, `RB`, `FB`, `TE`, `OLB`,
`ILB`, `C`, `G`, `T`, `DT`, `DE`. 

This drives every other position-aware check on this page (Weight, BodyType, DevelopmentArchetype range).

## PowerRunStyle

One of exactly three named values — this is a real enum, not a free integer:

| Name | Raw byte |
|---|---|
| `Finesse` | 1 |
| `Balanced` | 0x32 (50) |
| `Power` | 0x63 (99) |

Any other value is rejected outright (the write path uses `Enum.Parse`, which
throws on an unrecognized name).

## DevelopmentArchetype

A friendly **1–12** number (mapped internally onto the real save's profile/subtype
nibble). Writing a value outside 1–12 is **automatically clamped** to that range
rather than rejected — you can't accidentally write garbage here.

However, only 10 positions ever use the full 1–12 range in retail data:

| Position(s) | Range |
|---|---|
| QB, WR, CB, RB, FB, TE, OLB, ILB, DT, DE | 1-12|
| K, P, FS, SS, C, G, T | 1-6|

This narrower rule is **not enforced on write** — it's only checked by the separate "Check Development
Archetype" validator, which flags (but never changes) values retail would never generate for that position. 

`[Profile, Subtype]` is the structure used for development archetype so positions which have only the range 1-6, probably don't read `[Profile]` value.

## JerseyNumber

A raw integer packed across two bytes. No explicit range validation exists in the write path, but jersey numbers should stay within the game's real **0–99** range to mean anything sensible in-game.

## Weight

Technically an Appearance-tab field, backed by a simple formula: **raw byte + 150 = displayed weight**. No range is enforced on write, but "Check Player Attributes" flags players whose weight falls outside the realistic range for their position:

| Position(s) | Valid weight range |
|---|---|
| SS, FS, QB, RB, WR | 170–260 |
| CB, P, K | 150–240 |
| ILB, OLB, FB | 210–280 |
| TE | 220–280 |
| G, T | 260–390 |
| C | 240–380 |
| DE | 220–320 |
| DT | 260–390 |

## Height

Raw total inches (displayed as `feet'inches"`). Not range-checked by the validator,
but the GUI's dropdown only offers a realistic **5'6"–7'0"** range (66–84 raw
inches), going outside that range requires the raw text-paste workflow.

## BodyType

One of `Skinny`, `Normal`, `Large`, `ExtraLarge`. Not enforced on write, but "Check Player Attributes" flags body types retail wouldn't generate for a given position:

| Position(s) | Valid body types |
|---|---|
| CB, SS, FS, QB, RB, P, K, WR | Skinny, Normal |
| ILB, OLB, FB, TE | Normal, Large |
| G, T, C, DE, DT | Normal, Large, ExtraLarge |

## Summary table

| Field | Type | Valid range / rule | Enforced on write? |
|---|---|---|---|
| Core ratings | int | 0–99 | No |
| Position | enum | 17 named positions | Yes (parse fails otherwise) |
| PowerRunStyle | enum | Finesse / Balanced / Power | Yes |
| DevelopmentArchetype | int | 1–12 (position-specific 1–6 or 1–12) | Clamped to 1–12; position rule is advisory only |
| JerseyNumber | int | 0–99 | No |
| Weight | int (raw+150) | Position-specific (see table) | No — advisory only |
| Height | int (raw inches) | 66–84 (GUI dropdown) | No — advisory only, raw text has no limit |
| BodyType | enum | Position-specific (see table) | No — advisory only |