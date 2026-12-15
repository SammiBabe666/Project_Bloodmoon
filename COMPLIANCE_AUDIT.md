# Compliance note: self-audit, 14 December 2026

This repository was part of a self-audit of every Nola Drift repository on GitHub for intellectual property, licensing, trademark and security issues. The full report is [NOLA_DRIFT_GITHUB_COMPLIANCE_AUDIT.md](https://github.com/SammiBabe666/NolaDrift.com/blob/main/NOLA_DRIFT_GITHUB_COMPLIANCE_AUDIT.md).

## What was checked

- Source code, docs and assets compared against what Teenage Engineering publishes (code, manuals, artwork, logos, product photos, firmware).
- Licence files, copyright notices and attribution for everything that came from someone else.
- Fonts, images, audio and samples: where each came from and whether it may be shared.
- Trademark use: product names only to say what something works with; no implied endorsement.
- Credentials: the working tree and the full Git history were scanned for keys and tokens.

## Findings

| Class | Finding |
| --- | --- |
| CLEAR | Original synth plugin, GPL-3.0-or-later; NOTICE carries op1r-src's terms and credits the MIT-licensed Mutable Instruments and op1hacks parts. |
| CLEAR | Contains no Teenage Engineering firmware, firmware image, keys, fonts or artwork. Builds against the GPL-3.0 kennel / Opus plugin interfaces, which carry the GPL section 7 permission to combine with the OP-1 firmware. |
| CLEAR | Built plugin files in the repository are accompanied by their complete source, as the GPL requires. |
| CLEAR | Pirata One font (test renders only) is SIL Open Font License, with OFL.txt beside it. |
| LOW | 'Bloodmoon' is a common phrase; the project uses no game or film artwork. |

Classes: CRITICAL, HIGH, MEDIUM, LOW, CLEAR (no issue found), INFO. "→ RESOLVED" means it was fixed in this audit.

## Changes made in this audit

- Added this note (COMPLIANCE_AUDIT.md) and a pointer to it in the README.

## Still open

- Nothing in scope.

## Limits

This is a self-audit, not legal advice. It confirms only what was checked above. Anything marked for review should go to someone qualified if it matters commercially. Hardware behaviour was not tested.

*Independent community-developed project. Not affiliated with, endorsed by, sponsored by, or officially connected to Teenage Engineering AB. Teenage Engineering and its product names are trademarks of their respective owners. Product names are referenced solely to identify compatibility and intended use.*
