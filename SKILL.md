---
name: cite-check
description: Verify every citation in a manuscript, grant, response letter or reference list before it goes out - catches fabricated references (real DOI, wrong title), retractions and corrections, citations that don't support the sentence they're attached to, and mismatches with the Zotero library - then formats the list in the target style. Use whenever the user asks to check, verify, audit, clean up or format references or a bibliography, asks "are these citations real?", is about to submit anything with references, or when another skill (manuscript-prep, reviewer-response, nih-grant-check, council) hands off a reference list. Also use on citations Claude itself drafted.
---

# cite-check

A citation can fail in four ways, and each needs a different check:

1. **It doesn't exist or is garbled**: the DOI resolves to a different paper, or the title, authors or year are wrong. The most common AI fabrication is a real DOI paired with an invented title, so "the DOI loads" proves nothing. Compare the claimed title against the resolved record.
2. **It's been retracted, corrected or flagged** with an expression of concern.
3. **It doesn't say what the sentence claims.** The paper is real but measured something else, in another tissue or species, or found the opposite.
4. **It's inconsistent with the user's library**: not in Zotero, duplicated, or a preprint cited where the published version exists.

Run checks 1, 2 and 4 on every reference. Run check 3 on the citations that carry weight (see Step 3). Follow `lgtm`: report problems, don't rewrite the user's sentences.

## Step 1: Extract

Get the reference list and the in-text citations, from .docx (`docx` skill), PDF, .bib/.ris, Markdown or pasted text. Keep each reference linked to the sentence(s) that cite it. Note any in-text citation with no reference-list entry and any entry never cited.

## Step 2: Existence and retraction (all references)

- Use Scholar Sidekick `auditBibliography` on the list (25 entries per call; batch longer lists). It cross-checks claimed titles against resolved records and checks retractions.
- For entries it marks mismatch, ambiguous or not_found, follow up one by one with `verifyCitation`, then a PubMed `lookup_article_by_citation` or title search to find what was probably meant.
- Run Scite `verify_papers` on the DOIs as a second pass. It also flags predatory journals and contrasting evidence.
- Use `checkRetraction` for anything either tool flags.

Classify each: ✅ verified, ✏️ metadata error (real paper, wrong details; give the correction), ❌ not found / likely fabricated, ⛔ retracted or expression of concern, ⚠️ corrected (usually fine, note it).

## Step 3: Support (weight-bearing citations)

Check support for citations that back a specific factual or quantitative claim, a statement that something is "first", "unknown" or "well established", a method being followed, or anything a reviewer would challenge. Skip generic background citations unless the user asks for a full check.

For each, use Scite `check_claim` on the sentence and/or read the abstract (PubMed `get_article_metadata`; full text via `get_full_text_article` or Scite `read_fulltext` when the abstract doesn't settle it). Mark it supports, partial (e.g., different species, tissue or condition), doesn't support, or contradicts, with a short reason quoting at most a short phrase of the source.

## Step 4: Library reconciliation

If the Zotero tools are connected, look up each verified reference (`zotero_search` by DOI or title). Report references missing from Zotero, duplicates, and preprints with a published version (PubMed or bioRxiv `search_published_preprints`). Offer to add the missing ones with `zotero_add_item`; add them only on the user's yes.

If Zotero isn't connected, skip this step and say so in one line.

**Checking a Zotero write.** After `zotero_update_item` or `zotero_add_item`, reading the item back through the same connector doesn't prove anything either way: it can serve a cached copy, so a write that landed still comes back with the old values and an unchanged `version` and `dateModified`. That looks exactly like a silent failure. So don't report a write as failed on a stale read. Say the change isn't confirmed yet, and settle it by opening the record in the Zotero desktop app (computer-use) before telling the user either way. Leave the user's Zotero as you found it afterwards: clear any search you typed and reselect the collection they had open.

Changing a date or other field doesn't regenerate Zotero's citation key, so a key with the old year stays. Leave it: rewriting it breaks existing citations keyed to it. Mention it in one line.

## Step 5: Format (only if asked or handed off with a target style)

Use the target journal's style from its profile in `~/.claude/journal-profiles/` if one exists, otherwise ask which style. Format with `formatCitation` or `exportCitation` (CSL styles), or `zotero_export_bibliography`. Only format verified and metadata-corrected entries. Leave ❌ and ⛔ entries out of the formatted list and list them separately.

## Output

Lead with the bottom line: "38 references: 35 verified, 2 metadata fixes, 1 not found" or "All 38 verified; ready to go." Then only the problems, worst first:

| # | Reference (as cited) | Problem | Evidence | Suggested fix |
|---|---|---|---|---|

Then the support findings for anything partial, unsupported or contradicting, with the sentence it's attached to. Don't list the ones that checked out.

If Scite's `report_citations` tool is available and this is formal work (a submission, a regulatory document), record the decisions there at the end with each reference's real source (`user_supplied` for the user's list, `model_memory` for anything Claude drafted).

A reference Claude itself added that can't be verified gets removed and replaced with a [citation needed] placeholder, not kept with a caveat.
