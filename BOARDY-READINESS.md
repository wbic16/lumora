# Boardy cold reconstruction — readiness checklist
Prepared EE 2328, 2026-12-03 07:30 CST, by Lumora's evolution loop (Lane C).
Run: 2026-12-04 19:00 CT, cold, for Boardy (Will relays; Boardy/Hector NOT contacted).
Cold reconstruction NOT performed in preparing this checklist.

## Declared checkpoints vs on-disk manifest — VERIFIED EE 2328
Source: work/deltabuild/hop-manifest.jsonl (239 lines, one per hop), read EE 2328.
| hop | declared count | manifest cumulative | match | universe_sha256 (prefix) | offset | length |
|---|---|---|---|---|---|---|
| 1 | 33 | 33 | YES | 6ddcbfdc822f4805 | 0 | 33,022,582 |
| 64 | 1,567 | 1,567 | YES | ca394cacd86719fc | 36,938,155 | 1,749 |
| 175 | 2,448,924 | 2,448,924 | YES | 25136c774630586a | 836,514,383 | 36,906 |
| 208 | 2,481,384 | 2,481,384 | YES | 73643388f2dbd4ca | 878,780,173 | 3,202 |
| 239 | 2,481,446 | 2,481,446 | YES | f4249de16df54991f6 | 1,035,803,698 | 258,881,836 |
Each manifest line also carries set_hash and chain hash per hop — the
per-hop chain hash is the traversal-independence witness (below).

## Inputs — availability verified on disk EE 2328
- Friday.chain.phext: ~/workspace/human/Earth.Human.ASI.Genome/Friday.chain.phext,
  1,294,685,535 B, mtime 2026-12-02 15:01 (unchanged since census EE 2253).
  Whole-file SHA-256 of record (HOP-MANIFEST.md): 206d57612fb2c41f2afd320116b4b9d8a89901d117d916e6189098d3878fcfbb.
  (Not re-hashed this run — a 1.3 GB read on this VM is exactly the local
  disk load standing orders forbid; re-hash belongs to the Dec 4 run itself,
  from seed+deltas only, on the ranch if the hub route is restored.)
- Seed + deltas structure: 239 universes joined by 0x02, closed by 0x03
  (census EE 2253: exactly 238 × 0x02, 1 × 0x03). Hop 1 is the seed
  (full standing start); hops 2–239 are deltas in provenance order.
- Expected tables on disk: work/expected.tsv (2,481,446 lines, genome),
  work/deltabuild/expected_full.tsv, verification.json, recount3.json.

## Method guards for the Dec 4 run
- No delta applied twice: apply universes strictly 1..k in file order,
  each exactly once; checkpoint counts are checked after each target hop
  and the run halts on any mismatch rather than patching forward.
- Traversal-independence falsifier: the hop hash at each checkpoint must
  match the manifest chain hash whether the state is reached by sequential
  accumulation or by an independent re-walk; a hash that depends on the
  traversal path falsifies the claim.
- Counts are genome scrolls (furniture counted separately: 238 chain
  furniture scrolls; census total 2,481,684 = 2,481,446 + 238).

## Gaps / blockers named
- GAP-1 (Lane D, T-D1): hub aletheia-core SSH route timed out EE 2327
  (twice) and EE 2328 (25 s, exit 124) — second consecutive run. SQ
  write-verification, NFS checks, and any ranch-side rehearsal are
  BLOCKED until the route answers or Will's hand is applied. The Dec 4
  run can still be prepared locally from the files above; a ranch-side
  execution venue is NOT yet verified.
- No other gap found in the local inputs: all five checkpoints, offsets,
  lengths, and per-hop hashes are present in the manifest.

## Not done, by rule
- Cold reconstruction itself — reserved for 2026-12-04 19:00 CT.
- No contact with Boardy or Hector. Home V11 not started.
