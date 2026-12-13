# cite-check

A Claude skill that verifies every citation in a manuscript, grant, response letter or reference list before it goes out.

A citation can fail in four ways, and each needs a different check:

1. **It doesn't exist or is garbled.** The usual AI fabrication is a real DOI paired with an invented title, so "the DOI resolves" proves nothing. The claimed title has to be compared against the record the identifier actually resolves to.
2. **It's been retracted, corrected, or flagged** with an expression of concern.
3. **It doesn't support the sentence it's attached to.** The paper is real but measured something else, in another tissue or species, or found the opposite.
4. **It's inconsistent with the Zotero library** — missing, duplicated, or a preprint cited where the published version exists.

Checks 1, 2 and 4 run on every reference; check 3 on the citations that carry weight. It also runs on citations Claude itself drafted — those are the ones most worth checking.

## Output

The bottom line first ("38 references: 35 verified, 2 metadata fixes, 1 not found"), then only the problems, worst first, each with its evidence and a suggested fix. References that checked out aren't listed.

## Requirements

- Scite (`verify_papers`, `check_claim`) and PubMed — the working combination
- Scholar Sidekick (`auditBibliography`, `verifyCitation`) if you have a subscription; without one it returns "not subscribed"
- Zotero connector for the library step, optional
- Companion skill, not bundled: `lgtm`

## Notes from use

- PubMed's connector requires attribution and DOI links in anything that quotes it.
- A Zotero write can report success and still read back stale through the same connector, which looks exactly like a silent failure. The skill says to treat that as unconfirmed and check the desktop app rather than reporting the write as failed.

## Install

```bash
git clone <this repo> ~/.claude/skills/cite-check
```

## Status

Tested on a real manuscript's reference list. Found a stale ahead-of-print citation, 14 in-text citations with no reference entries, three claims attached to references that don't carry them, and an outdated novelty claim.

## License

Copyright (C) 2026 Stephen Decker

Licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).

You may use, modify and redistribute this, including commercially. Derivative
works must carry the same license and keep this notice, so the credit and the
freedoms travel together.
