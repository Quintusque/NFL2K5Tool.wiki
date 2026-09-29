# Player Contract Details Field Reference

This page documents the valid values for the Player editor's **Contract** tab
(`ContractDetails` enum, reserved range 300–320). All five fields share one byte
region — `ContractType` and `ContractBonus` are even packed into the *same single
byte*, low/high nibble.

## ContractValue

- **Format:** raw 16-bit little-endian integer, in units of **$10,000** (e.g. raw
  `377` = $3,770,000).
- **No range validation on the raw text-paste path.** The GUI's spinner control
  does enforce **0–65,535** (since that's the field's real bit-width), but typing a
  larger number through the text workflow will silently truncate to the low 16
  bits rather than being rejected — stick to 0–65,535 to avoid surprises.

## ContractYearsRemaining

- **Format:** integer, packed into the **low nibble** of the same byte that holds
  `DevelopmentArchetype`'s high nibble (writing one field always preserves the
  other's half of the byte).
- **Range: 0–15.** Any value is automatically masked to 4 bits (`& 0x0F`) on
  write — you cannot write an out-of-range value even by accident, it just wraps
  silently into 0–15 (e.g. writing 17 actually stores 1).
- **Cross-field rule:** should not exceed `ContractLength` — checked by the
  separate "Check Contract Years" validator (advisory only, never blocks a write;
  see the Contract Years table below).

## ContractLength

- **Format:** integer, packed into the **low nibble** of `PlayerOffsets.ContractLength`'s
  byte (high nibble is unknown/unused, always preserved as-is).
- **Range: 0–15**, same silent 4-bit masking behavior as `ContractYearsRemaining`.

## ContractType

- **Format:** one of 8 named values — a real enum, validated on write:

| Name | Raw nibble |
|---|---|
| `FrontLoad` | 0 |
| `Descending` | 1 |
| `Balanced` | 2 |
| `Middle` | 3 |
| `Edge` | 4 |
| `UpDown` | 5 |
| `Ascending` | 6 |
| `BackLoad` | 7 |

- **This one IS validated.** Uses `Enum.Parse` against the names above — an
  unrecognized name throws and is caught with a clear error, same protection as
  the Appearance tab's enum fields.
- Shares its byte with `ContractBonus` (low nibble = type, high nibble = bonus) —
  writing one always preserves the other's half.

## ContractBonus

- **Format:** a bare percent number as a string — `"0"`, `"10"`, ... `"70"` — **no
  `%` sign**, no `"N/A"`.
- **Internally stored as a 0–7 nibble** representing 0%, 10%, 20%, ... 70% in
  10%-point steps (the GUI's dropdown only ever offers these 8 exact values).
- **No real validation on write.** The raw text path does `percent / 10`, masked
  to 4 bits — values like `75` silently round down to the `70` nibble (integer
  division), and anything producing a nibble above 7 will wrap unpredictably.
  Stick to exactly `0`, `10`, `20`, `30`, `40`, `50`, `60`, or `70`.
- Shares its byte with `ContractType` (high nibble = bonus, low nibble = type).

## Contract Years cross-check

"Check Contract Years" (a separate menu item from the Contract tab itself) flags
any player where `ContractYearsRemaining > ContractLength` — a combination retail
data never produces. This is purely advisory: it reports mismatches in the
results dialog but never modifies any value. Fix flagged players manually through
the Contract tab or raw text.

## Summary table

| Field | Type | Valid range / rule | Enforced on write? |
|---|---|---|---|
| ContractValue | int (×$10,000) | 0–65,535 | GUI only — raw text silently truncates |
| ContractYearsRemaining | int | 0–15 | Silently masked to 4 bits, never rejected |
| ContractLength | int | 0–15 | Silently masked to 4 bits, never rejected |
| ContractType | enum | 8 named values (see table) | **Yes** — invalid name throws, caught with an error |
| ContractBonus | int (percent) | 0, 10, 20, 30, 40, 50, 60, 70 | No — other values round down / wrap unpredictably |
| Years ≤ Length | cross-field | ContractYearsRemaining should not exceed ContractLength | No — advisory only, via "Check Contract Years" |