# Handling protocol for the NFI plot extract

**Decision:** Amin uploads the extract for analysis. These are the constraints I apply.

## Where it goes
`/tmp/nfi_raw/` — outside the workspace. **Step 0:** an attachment lands in `uploads/`, which *is*
inside the workspace snapshot. The transfer is moved to `/tmp/nfi_raw/` and removed from `uploads/`
in the same turn it arrives, then the removal is verified, so the raw extract is never captured in a
turn-end snapshot. `/tmp` is **not** captured in workspace snapshots,
so the raw extract does not persist in the project record. Amin keeps the master copy locally:
nothing is lost if the sandbox resets, and nothing sensitive enters the repo.

## What I will not do
1. **Never write raw rows into any workspace file.** Aggregates only: one CSV of national and
   ecozone stock/change with uncertainty, plus a validation log of counts and checks.
2. **Never push raw data.** Pushes use explicit file lists via the contents API — there is no
   `git add -A` in any workflow I run — so nothing is swept in by accident.
3. **Never serve it.** Not `public_downloads/`, not any bound port.
4. **Drop direct identifiers before analysis.** Plot and tree IDs are replaced with salted hashes
   so records remain linkable across measurements without carrying real IDs; latitude/longitude
   are read only to assign ecozone, then discarded. Raw coordinates never appear in an output.
5. **Delete `/tmp/nfi_raw/` when the analysis is done** and say so.

## What I need from the upload
- The extract as delivered, unmodified — do not pre-clean it, since the audit trail matters.
- If there is a data dictionary or readme in the bundle, include it.
- If several files, keep the delivered directory structure.

## What the paper may contain
Derived aggregates at national and terrestrial ecozone level, with uncertainty, plus the script
that produces them from a local extract. No plot-level records, no coordinates, no raw files.
This is what the agreement calls a derived product, and what R1's Deliverables already promised.

## Open item
Michael has not been asked about AI-assisted processing. A compiler script operating on the data
is not redistribution, but the agreement's confidentiality clause is broad. If he asks, the answer
is: raw data stay local, only code and aggregates are shared, identifiers are hashed.

## Bundle facts (from README.TXT, download 2026-12-02 10:46 PST)

- Jurisdiction: ALL. Eleven ground-plot layers requested.
- **`all_gp_trees.zip` could not be retrieved.** The tree layer is the only one carrying the per-tree
  component biomass needed for AGB. Without it the bundle cannot support the measurement claim.
- **Alberta:** "exact plot coordinates are not available ... while plot coordinates in Alberta may
  appear exact, they have been modified to protect the true plot location." Therefore a
  non-`0000` easting/northing is **not** evidence of a precision leak for AB records, and AB
  coordinates are masked regardless of appearance. Exclude AB from the rounding test.
- README's dictionary list stops at v5.3 (2023); Michael's agreement prescribes v5.3.2. Cite v5.3.2
  as instructed and note the mismatch only if asked.
- README's GP data citation list stops at v4.0; the accompanying email and agreement both give
  **version 5.0** for requests fulfilled November 2026 or later. Cite 5.0.
