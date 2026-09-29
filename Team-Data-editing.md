# Team Data Field Reference
This page documents the valid values and write constraints for every field exposed by
the Team Data editor (`TeamDataKEY=TeamData,Team,Nickname,Abbrev,Stadium,City,AbbrAlt,
Logo,Playbook,DefaultJersey,DefScheme`), whether you're editing through the GUI or the raw text-paste workflow.

## # Nickname, Abbrev, City, AbbrAlt
These four fields share one length rule, because they're stored as a single
sequential run of null-terminated strings behind one pointer, with no mechanism to
grow that block:
Shortening is always safe. A shorter value is right-padded with spaces to
preserve the original on-disk length exactly.
Lengthening is rejected. If your new value is longer than what's currently
stored, the write is refused outright and an error is reported — nothing changes.
There is no independent length limit per field; the limit is simply "whatever that
specific team's current value already is." If you need a longer name, you cannot
currently get one for these four fields.
Do not edit Abbrev as it handles some references and it could cause a corruption.

## Stadium
Must be an exact match for a known stadium name from the currently loaded save's
own stadium table (built at load time — this list can differ from save to save if
you've relocated a franchise). Use the GUI dropdown to avoid typos; an unrecognized
name in the raw text workflow is rejected with an error.

## Playbook
Must be a recognized PB_-prefixed token (e.g. PB_49ers, PB_West_Coast), also
built from the currently loaded save's own playbook table. Spaces in a playbook name
become underscores in the token (West Coast → PB_West_Coast). Unknown tokens are
rejected with an error.

## Logo
An integer index, typically matching that team's Stadium index for standard NFL
teams. No range validation is currently performed — keep this between 0 and 99.
Values outside that range (or negative) can corrupt the 2-digit decimal mirror string
also stored on disk for this field, since that mirror always expects exactly 2
characters.

## DefaultJersey
An integer index into that specific team's own jersey list (each team has a
different number of jerseys, anywhere from 3 to 15). An out-of-range index for a
given team is still written, but flagged so you know to double check it. Non-integer
values are rejected outright.

## DefScheme
An integer:
 * 0 = 4-3 Scheme
 * 1 = 3-4 Scheme
 * 2 = Dual Scheme (Both 4-3 and 3-4 but the game handles as 4-3)

No range validation is currently performed. Only 0, 1, or 2 are meaningful to the
game; any other integer will be silently written as a raw byte with no warning resulting in the probable corruption
