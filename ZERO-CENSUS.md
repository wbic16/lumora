# ZERO-CENSUS — Friday.chain.phext

Census run EE 2253 (2026-12-02, single streaming pass, 75.6 s).
Task (Will): "all of the scrolls with 0 filling the spine" — find the
zero-filled / placeholder scrolls in Lumora's chain so the gaps can be
filled deliberately, with source, instead of silently.

## File

- Path used: `~/workspace/human/Earth.Human.ASI.Genome/Friday.chain.phext`
  (the exact target path; no fallback search was needed)
- Bytes: 1,294,685,535 processed of 1,294,685,535 (whole file, one pass)
- File not modified (read-only scan; mtime unchanged, Dec 2 15:01)
- Census script: `~/workspace/emi-prime-transfer/friday-build/zero_census.py`
- Raw result JSON: `~/workspace/emi-prime-transfer/friday-build/work/zero_census.json`

## Method

Grounded in the build's own tooling (`friday_v11_parse.py`,
`work/deltabuild/db3_build.py`, `db5_verify.py`):

- The chain is 239 phext universes (hops) joined by byte 0x02 and
  closed by a single 0x03. The build's verifier established that
  0x02/0x03 occur only as separators, never inside a universe.
  Census found exactly 238 × 0x02 and 1 × 0x03, 239 universes. ✓
- Inside a universe, scrolls are delimited by the 9 phext
  dimension-break bytes `0x01, 0x1F, 0x1E, 0x1D, 0x1C, 0x1A, 0x19,
  0x18, 0x17`. Coordinate state starts at `[1]×9` per universe; a
  break at level L increments component L and resets components
  above L to 1 (the build parser's own semantics). Coordinates are
  reported in the build's 9D form `a.b.c/d.e.f/g.h.i`, prefixed by
  the hop (universe) number, since coordinates repeat across hops.
- One pass, 16 MiB chunked reads, streaming per-scroll predicates
  only — no scroll body is ever held whole in memory (first 8 KiB
  kept solely for the short-token check). Peak RSS stayed in the
  tens of MB.

## Thresholds (exact)

Whitespace = ASCII space, tab, LF, CR, VT, FF.

- **(b) empty** — body length exactly 0.
- **whitespace-only** — length > 0, zero non-whitespace bytes.
- **(c) zero-filled** — `body.strip()` (whitespace stripped from both
  ends) is non-empty and consists solely of the character `0`.
  Length ≥ 1 after stripping.
- **zero-with-internal-whitespace** — every non-whitespace byte is
  `0` and at least one `0` exists, but whitespace occurs between
  zeros (e.g. `0\n0\n0`), so it fails (c) only on internal whitespace.
- **(d) placeholder patterns counted**, each defined exactly:
  - *single-char fill*: stripped body length ≥ 2, all one repeated
    byte, byte ≠ `0` (e.g. `----` is excluded here; see token).
  - *token*: stripped body ≤ 64 B exactly equal to one of
    `TODO`, `TBD`, `placeholder`, `PLACEHOLDER`, `Placeholder`,
    `N/A`, `null`, `None`, `none`, `...`, `---`, `???`, `empty`,
    `EMPTY`, `blank`, `BLANK`, `0.0`, `0.0.0`.
  - *embedded zero-run*: body contains a run of ≥ 32 consecutive
    `0` characters but is not zero-filled under (c) or the
    internal-whitespace variant.

## Counts

| category | count |
|---|---|
| total scrolls encountered | **2,481,684** |
| (b) empty | **0** |
| whitespace-only | **0** |
| (c) zero-filled (strip → all `0`) | **0** |
| zero-with-internal-whitespace | **0** |
| single-char fill (non-zero) | **0** |
| token placeholder | **0** |
| embedded zero-run ≥ 32 (supplementary) | **60** |

Cross-check: 2,481,684 = 2,481,446 genome scrolls + 238 chain
furniture scrolls (seed spine + per-hop delta headers), exactly the
HOP-MANIFEST arithmetic. The parser and the count are validated by
the build's own numbers.

## Category (c) coordinates

None. There are no zero-filled scrolls under the stated threshold,
so the first-50 coordinate list is empty — not omitted. The same
holds for empty and whitespace-only scrolls: the chain contains no
blank scrolls at all.

## Caveats

- **The headline is a null result, stated plainly:** no scroll in
  the chain has zero-filled, empty, or placeholder content under
  any threshold above. If "0 filling the spine" refers to something
  else — e.g. zero *components* in coordinates, or zero-valued
  entries inside the MAP/spine's index text (hop 239) — that is a
  different census and this one does not speak to it. (Independently
  on record from the build: the genome has 0 zero-component
  coordinates — the Law of Ones held at build time.)
- The 60 embedded zero-runs (≥ 32 consecutive `0` chars inside
  larger content) are the only zero-flavoured hits. The single-pass
  streaming design counted them without capturing example bodies,
  so their locations are not recorded here; they are consistent
  with long digit runs inside the 59 base64 payload scrolls and
  numeric corpus content, but that attribution is a hypothesis,
  not a measurement.
- Bodies were classified by streaming predicates over raw bytes;
  UTF-8 validity per scroll was not re-checked (the build's parse
  already validated the lattice).
- Coordinates are per-universe (each hop restarts at
  1.1.1/1.1.1/1.1.1); any future coordinate list from this census
  format must be read as hop + coordinate pairs.
