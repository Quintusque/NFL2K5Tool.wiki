# Player Appearance Attributes Field Reference

This page documents the valid values for every field on the Player editor's
**Appearance** tab (`AppearanceAttributes` enum, reserved range 200–260).

## Important:

Every enum-backed field below **is enforced on write** — a different behavior from
the raw rating stats on the Skills page. Each field has its own dedicated setter
(`SetHand`, `SetBody`, `SetSkin`, etc.) that calls `Enum.Parse` against the exact
name list shown in its table. An unrecognized value throws, and that exception is
caught by the per-field `try/catch` in the text-apply loop — you get a clear
`Error setting attribute 'X' to 'Y'` message, that one field is left unchanged, and
every other field/player in the same paste keeps applying normally.

In the GUI appearance fields will show only if they are listed in the text editor

## Cosmetic enum fields

| Field | Valid values | Count |
|---|---|---|
| Hand | `Left`, `Right` | 2 |
| BodyType | `Skinny`, `Normal`, `Large`, `ExtraLarge` | 4 |
| Skin | `Skin1`...`Skin22` | 22 |
| Face | `Face1`...`Face15` | 15 |
| Dreads | `No`, `Yes` | 2 |
| Helmet | `Standard`, `Revolution` | 2 |
| FaceMask | `FaceMask1`...`FaceMask27` | 27 |
| Visor | `None`, `Dark`, `Clear` | 3 |
| EyeBlack | `No`, `Yes` | 2 |
| MouthPiece | `No`, `Yes` | 2 |
| LeftGlove / RightGlove | `None`, `Type1`...`Type4`, `Team1`...`Team4`, `Taped` | 10 |
| LeftWrist / RightWrist | `None`, `SingleWhite`, `DoubleWhite`, `SingleBlack`, `DoubleBlack`, `NeopreneSmall`, `NeopreneLarge`, `ElasticSmall`, `ElasticLarge`, `SingleTeam`, `DoubleTeam`, `TapedSmall`, `TapedLarge`, `Quarterback` | 14 |
| LeftElbow / RightElbow | `None`, `White`, `Black`, `WhiteBlackStripe`, `BlackWhiteStripe`, `BlackTeamStripe`, `Team`, `WhiteTeamStripe`, `Elastic`, `Neoprene`, `WhiteTurf`, `BlackTurf`, `Taped`, `HighWhite`, `HighBlack`, `HighTeam` | 16 |
| LeftShoe / RightShoe | `Shoe1`...`Shoe6`, `Taped` | 7 |
| Sleeves | `None`, `White`, `Black`, `Team` | 4 |
| NeckRoll | `None`, `Collar`, `Roll`, `Washboard`, `Bulging` | 5 |
| Turtleneck | `None`, `White`, `Black`, `Team` | 4 |

**BodyType note:** while any of the 4 values above is accepted for any player,
"Check Player Attributes" flags body types retail wouldn't generate for a given
position (see the Skills page's BodyType table for the position-specific advisory
breakdown) — that check is advisory only, not enforced here.

## Non-enum fields (shared with PlayerOffsets)

These six fields are exposed on the Appearance tab but are actually backed by
`PlayerOffsets`, not a dedicated enum — they're wrapped by `AppearanceAttributes`
purely for tab/dispatch grouping (the same relationship `ContractDetails` has with
its `PlayerOffsets`-backed fields):

| Field | Format | Valid range / rule |
|---|-----|---|
| DOB | `MM/DD/YYYY` | Year is auto-clamped to **1954–2050** on write (out-of-range years snap to the nearest boundary, not rejected) |
| YearsPro | raw int | No validation performed |
| PBP | 4-digit zero-padded code (e.g. `0042`) | Must be a code from the save's PBP lookup table (`DataMap.cs`) — best set via the GUI's PBP picker rather than typed by hand |
| Photo | 4-digit zero-padded code (e.g. `0042`) | Must be a code from the save's Photo lookup table (`DataMap.cs`) — best set via the GUI's Photo/Face picker rather than typed by hand |
| Weight | raw byte + 150 | See the Skills page's position-specific advisory table |
| Height | raw total inches, displayed `feet'inches"` | GUI dropdown limits to **5'6"–7'0"** (66–84 raw inches); raw text-paste has no enforced limit |
| College | string, resolved via a pointer table | Must match a known college name from the save's college string table |

## Summary table

| Field | Type | Valid range / rule | Enforced on write? |
|---|---|---|---|
| Hand, BodyType, Skin, Face, Dreads, Helmet, FaceMask, Visor, EyeBlack, MouthPiece, gloves, wrists, elbows, shoes, Sleeves, NeckRoll, Turtleneck | enum | See table above | **Yes** — invalid name throws, caught with a clear error |
| DOB | date string | Year clamped 1954–2050 | Partial (clamped, not rejected) |
| YearsPro | int | none | No |
| PBP / Photo | 4-digit code | Must exist in save's lookup table | Not directly verified here — use the GUI picker |
| Weight | int (raw+150) | Position-specific (advisory, see Skills page) | No |
| Height | int (raw inches) | 66–84 via GUI dropdown | No — advisory only |
| College | string | Must match known college name | Depends on pointer resolution |