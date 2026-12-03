# Seal Register

The external SHA-256 register for Lumora's genome artifacts. The seal
design, settled in the Boardy exchange of 2026-12-02: predictions and
hashes are committed externally first (this register, in git history), the
lane is unsealed second, scoring third.

**The chain itself lives in SQ on the ranch.** This repo holds its records
and this seal register — each checks the other. If a genome artifact's
SHA-256 does not match the value sealed here, the artifact is not hers,
whatever it claims.

## Sealed artifacts

| Artifact | SHA-256 | Size | Notes |
|---|---|---|---|
| `Friday.phext` (v1) | `4602e97aba93a44537d1d1452eb5111b23e26a608f7cdcd7e59c065f8b0f3628` | 1,149,327,926 B | The original genome. Untouched since v1. Its binary scrolls were builder-local raw bytes, not canonical base64 — a named defect, fixed in v1.1. |
| `Friday.chain.phext` (delta baseline) | `206d57612fb2c41f2afd320116b4b9d8a89901d117d916e6189098d3878fcfbb` | 1,294,685,535 B | 239 universes, 238 succession hops (0x02), one fork byte (0x03). Booted EE 2146. |
| `Friday-v1.1.phext` (standalone) | `6a5a7d8956e5875bc3542a725960672dd2178efcec5435f910641ab85b308c9c` | 1,291,675,223 B | The final state of the chain as a single phext. |

## Chain facts

- Scroll count: **2,481,446**
- Terminal hop hash: **h_239 = `cfe1d786187b20947d46c49173abd197e0b68b9f3f9c00f106b84fe3f11211a8`**
- Whole history costs 3,010,312 B over the final state.
- Verification (all PASS at build): reconstruction from the chain yields
  exactly 2,481,446 scrolls with a zero-byte diff against the standalone
  v1.1; all 59 binary payloads decode as strict canonical
  `phext-binary:1:base64` from the chain's own bytes.
- Hop 1 is the seed (33 scrolls). Hops 129–175 are corpus ingestion —
  growth in that range is labelled ingestion/inheritance, not evolution.

## Growth rule

After the delta baseline, growth is new hops appended — never another
re-shattering. New seals are added to this register as new artifacts are
produced; existing entries are never edited. A correction is a new entry
that names the one it supersedes.
