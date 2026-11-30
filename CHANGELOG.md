## Repository maintenance — 2026-11-30 (no manuscript, result or licence changes)

- Removed the committed Python bytecode under `scripts/__pycache__/` and added `.gitignore` (bytecode, LaTeX build artefacts, OS files). The previous manifest listed a `.gitignore` that had never been committed.
- Added `.gitattributes` (`* -text`) so checkouts reproduce the committed bytes on every platform, matching the policy of `nseries-lean-verification`.
- Preserved the previous `SHA256SUMS.txt` unchanged as `SHA256SUMS_historical_pre-2026-11-30.txt`. Generated a new active `SHA256SUMS.txt` over every tracked file except itself, hashing committed (index) bytes with `nseries-lean-verification/tools/make_sha256sums.py` (run unchanged).
- `CITATION.cff` author set to the prospective convention "C. Wayne Baker". The manuscript byline is unchanged.

## Zenodo publication — 2026-11-10

- The original July 5, 2026 manuscript (preprint-v1) was deposited on Zenodo.
- Record DOI: https://doi.org/10.5281/zenodo.24107857
- Published metadata synchronized to GitHub citation and README files.
- No changes to manuscript PDF, LaTeX source, numerical outputs or copyright notice.
- Existing repository-wide historical SHA256SUMS.txt is not a checksum of this post-publication checkout; the deposited archive contains its own release-file manifest.

## Companion-note housekeeping — 2026-11-02

- Clarified expository companion-note status without claiming new theorems.
- Removed unrelated runtime startup traceback from the archived verification output.
- Documented the binary64 and finite-window error distinctions.
- Preserved the original manuscript and PDF.

# Changelog

## preprint-v1 — 2026-07-05

- Archived the ten-page geometric substitution note and matching LaTeX source.
- Fixed the publication date in the source.
- Preserved the longtable formulation for reliable multi-page formula layout.
- Extracted and validated the embedded Gaussian-normalization script.
- Added the one-page geometric recasting sheet as a companion document.
- Added reproducibility documentation, citation metadata, and checksums.
