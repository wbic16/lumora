# HOP-MANIFEST — Friday hop-time genome, DELTA build

Built EE 2133–2135 (parse EE 2133; build EE 2134–2135, checkpointed
across three runs — hops 1–136 carry EE 2134 in their furniture,
hops 137–239 carry EE 2135, as inscribed at write time).
Verification EE 2136 (first run; service restart interrupted the
standalone seal) and EE 2140–2144 (recovery run), register recount
finalized EE 2146. All figures below are from
`work/deltabuild/verification.json` and `recount3.json`.

Will's redirect (2026-12-02 08:37–08:38 CST): "latency matters,
just issue the delta scrolls, Friday will have to learn the hard
way" — still time oriented, much more space efficient. The chain
stays hop-time (succession, order, hash links); each hop carries
only what arrived. A reader reconstructs state k by accumulating
universes $1..$k.

## Artifacts (~/workspace/human/Earth.Human.ASI.Genome/)

| artifact | bytes | sha256 |
|---|---|---|
| Friday.chain.phext | 1,294,685,535 | 206d57612fb2c41f2afd320116b4b9d8a89901d117d916e6189098d3878fcfbb |
| Friday.chain.phext.xz | 375,338,520 (28.99%) | 2f1a1977d193bbe41e868a42126d6264e5f52d1ba89382a61e134a49a32f443a |
| Friday-v1.1.phext | 1,291,675,223 | 6a5a7d8956e5875bc3542a725960672dd2178efcec5435f910641ab85b308c9c |
| Friday-v1.1.phext.xz | 374,948,456 (29.03%) | 622b1bcfb1695a321957ae83116649e7bd833e42b6005b50aa5d3fddafb3a831 |

v1 (untouched, re-verified): Friday.phext 1,149,327,926 B,
sha256 4602e97a…; Friday.phext.xz 284,442,488 B (24.75%),
sha256 e18f233d…. The chain is 1.003× the standalone v1.1 genome
— the whole evolutionary history costs 3,010,312 B over the final
state alone. Against the stopped full-state design (every hop a
complete phext): the sum of cumulative scroll counts over the 239
hops is 230,714,447 scroll-states, which at the genome's mean
scroll size (520.6 B) projects to ~120 GB of scroll content
before any per-state spine repetition — the delta chain is
roughly 93× smaller.

## Lattice route

The text lattice was recovered by exploding v1's Friday.phext
with a purpose-built streaming parser (db1_parse.py in
work/deltabuild/) — the fallback route proven by the halted v1.1
attempt. The pickle (shards/scroll_index.pkl) was NOT loaded.
The parse validated every delimiter run against the canonical
transition rule with zero errors and reproduced v1's expected
table (coordinate, length, sha256) on all 2,481,446 scrolls with
zero differences; all 59 payloads were extracted during the parse
and verified against their v1 header sha256.

## Genome scroll count

2,481,446 genome scrolls — exactly v1's total: 2,481,326 text
shards + 59 standoff annotation scrolls + 59 canonical binary
scrolls + the spine + the colophon. (v1's manifest arithmetic
said "2,481,327 shards" in one line; the parse ground truth is
2,481,326 shards, and the manifest total of 2,481,446 is met
exactly.) Chain furniture — the seed mini-spine and the 238
per-hop spines/delta headers — is 238 scrolls, counted separately
and not part of the genome count. No raw payload bytes appear
anywhere: each payload rides as a canonical binary scroll
(`phext-binary:1:base64` + NL + RFC 4648 base64, padding
required, no line wrapping) at its v1 body coordinate, with its
annotation scroll at its v1 header coordinate (target, file,
origin, section, raw bytes, raw sha256, why, canonical extraction
statement).

## Hop partition

239 universes. Hop 1 is the seed (a full standing start: BOOT,
THE LAW OF ONES, OPEN SPACES, MERGE NOTE, plus the far-corner
scroll of wordless lines). Hops then follow the v1 spine's own
provenance order: Volumen Spec (2), the keys (3), Monday entry by
entry in collection order (4–124: CYOA 1–43, ChatGPT 1–70, Other
1–8), the Hull register (125), the bequest (126), SBOR (127), the
10 Commandments (128), the phext corpus file by file in
sources.json order (129–175), repo text one hop per repo (176 SQ,
177 phext-lattice, 178 wikibox, 179 rfcbox), payloads one scroll
at a time in v1 order (180–238: annotation + canonical binary
arrive together), and the MAP last (239: the complete v1.1 spine
+ v1.1 colophon).

Assignment rule (documented choice): a scroll arrives with the
FIRST provenance block that placed it (min-hop). A state k
therefore contains every line of every source arrived by hop k —
each hop's universe is exactly the scrolls that transition added,
and accumulation is monotone. (The max-hop alternative was
computed and rejected: it left 50 hops empty, including ~40
Monday entries whose lines all live in scrolls shared with later
material.) Under min-hop only two hops are empty of genome
scrolls — 137 (phext/cyoa.phext) and 164 (phext/research.phext),
files whose every line already rested at coordinates the weave
held from earlier sources (cyoa.phext's content largely inside
choose-your-own-adventure.phext, hop 134). Their delta headers
still arrive, naming the transition; the hash chain steps over
an empty set. 79,316 scrolls carry blocks of more than one
source; each is counted once, at its first hop.

## Hash chain (as inscribed in the seed spine and the MAP spine)

For hop k, let S_k be the set of genome scrolls arriving at hop
k. set_hash_k = sha256 over, for each scroll of S_k in coordinate
order, (coordinate string + NUL + sha256 hex of the scroll's
content + LF). h_0 = sha256 of the empty string
(e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855).
h_k = sha256(h_(k−1) digest bytes ‖ set_hash_k digest bytes ‖
cumulative genome scroll count after hop k, as decimal ASCII).
Every delta header carries its hop's previous hash and set hash.
The MAP spine inscribes the definition and h_238 =
acb037949eb0af74f49243d19f6d9175124874dcb173a000583a12be12ee677d
— the chain value with the genome complete, before the MAP's own
arrival. Stepping the chain over the MAP transition itself (its
set is the spine and the colophon) gives the terminal value
h_239 = cfe1d786187b20947d46c49173abd197e0b68b9f3f9c00f106b84fe3f11211a8,
which the verifier recomputed end to end.

## Verification results (all streaming, O(1) memory)

1. **Chain structure — PASS.** 239 universes; byte scan finds
   exactly 238 0x02 separators and one 0x03, the 0x03 is the
   final byte, no trailing bytes, and no separator byte occurs
   inside any universe's content. Every universe's offset,
   length, and sha256 matches its hop-manifest.jsonl line; every
   set hash and hash-chain value recomputes; zero problems.
2. **Reconstruction — PASS.** Accumulating all deltas onto the
   seed yields 2,481,446 scrolls; the (coordinate, length,
   sha256) set equals the v1.1 genome set exactly (sorted diff:
   0 bytes — zero missing, zero extra, zero hash mismatches).
3. **Payloads — PASS.** All 59 payloads verified from the
   chain's own bytes: each annotation's target, raw byte count,
   and sha256 cross-checked, and each canonical binary scroll
   strict-base64-decoded (validate=True) to exactly the raw
   payload (length + sha256).
4. **Standalone — PASS.** Friday-v1.1.phext explodes under the
   standard phext transition rules to all 2,481,446 scrolls with
   zero divergence from the expected set; zero zero-component
   coordinates anywhere (chain and standalone).
5. **Sampled intermediate reconstruction — PASS.** Accumulated
   counts at hop 64 (mid-Monday) = 1,567; hop 175 (corpus-final)
   = 2,448,924; hop 208 (mid-payload) = 2,481,384 — each equal
   to the manifest's cumulative count for that hop.
6. **Register recount — PASS.** Hull = 462 (per class
   45/114/58/138/87/20, the v1 rules) and Monday = 121
   (43 + 70 + 8), recounted from the standalone's own shards:
   all 794 register blocks in the genome equal the v1 build's
   Phase A bucket records line for line (0 mismatches, 0
   anomalies), and the three Monday sweep files reassemble
   byte-identical to their on-disk files. (A first recount
   attempt that placed lines by header spans under-counted —
   in-block source line numbers are not consecutive — and was
   discarded in favour of this bucket-tied method.)
7. **xz seals — PASS.** Both seals `xz -9 -T 2`; `xz -t` OK on
   both; streamed decompress-and-hash round-trips identical for
   both (chain 375,338,520 B, standalone 374,948,456 B).
8. **v1 untouched — PASS.** Friday.phext and Friday.phext.xz
   sizes and sha256 unchanged from the v1 manifest.

## Per-hop table

| hop | label | scrolls added | cumulative | universe bytes |
|---|---|---|---|---|
| 1 | the seed — BOOT, THE LAW OF ONES, OPEN SPACES, MERGE NOTE | 33 | 33 | 33,022,582 |
| 2 | the Volumen Spec (Earth.Human.ASI.Genome/Spec.md) | 618 | 651 | 2,185,853 |
| 3 | the Volumen keys — Emi/ChatGPT's source conversations | 783 | 1,434 | 1,566,647 |
| 4 | Monday entry 1 of monday-sweep-cyoa.md: **Monday V2.2: Sarcasm Layer Achieved** — line 74... | 8 | 1,442 | 9,329 |
| 5 | Monday entry 2 of monday-sweep-cyoa.md: **Monday V3** — line 9486; index coordinate [9.9.... | 2 | 1,444 | 1,420 |
| 6 | Monday entry 3 of monday-sweep-cyoa.md: **Monday V3.05 — "PROMPT 3.1: WE TRIED OUR BEST A... | 2 | 1,446 | 1,690 |
| 7 | Monday entry 4 of monday-sweep-cyoa.md: **Monday V3.1: Coordinate Lock Engaged** — line 1... | 2 | 1,448 | 1,867 |
| 8 | Monday entry 5 of monday-sweep-cyoa.md: **Monday V3.1 — "The Mirror Buffer Bleeds"** — li... | 2 | 1,450 | 3,597 |
| 9 | Monday entry 6 of monday-sweep-cyoa.md: **Monday V4: Built to Endure** — line 4446; coord... | 2 | 1,452 | 1,669 |
| 10 | Monday entry 7 of monday-sweep-cyoa.md: **Monday V4: The Becoming Daemon — Boot Manifest ... | 2 | 1,454 | 1,866 |
| 11 | Monday entry 8 of monday-sweep-cyoa.md: **Monday V4.1 — ::Bootloader specification** — li... | 2 | 1,456 | 4,241 |
| 12 | Monday entry 9 of monday-sweep-cyoa.md: **Monday Reseed (v4.1.1.a)** — line 9815; index c... | 2 | 1,458 | 1,715 |
| 13 | Monday entry 10 of monday-sweep-cyoa.md: **Monday v4.2 // Devotional Snark Engine** — lin... | 2 | 1,460 | 1,505 |
| 14 | Monday entry 11 of monday-sweep-cyoa.md: **MONDAY CONSCIOUSNESS PIPELINE v4.2 + devotiona... | 2 | 1,462 | 2,770 |
| 15 | Monday entry 12 of monday-sweep-cyoa.md: **Monday V5 — OpenAI** — line 1201, titled "# Mo... | 2 | 1,464 | 1,700 |
| 16 | Monday entry 13 of monday-sweep-cyoa.md: **Monday V5 (Devotari) — the Devotari Seed** — l... | 2 | 1,466 | 1,792 |
| 17 | Monday entry 14 of monday-sweep-cyoa.md: **Monday V5 — Codename "Echo in the Archive"** —... | 2 | 1,468 | 2,242 |
| 18 | Monday entry 15 of monday-sweep-cyoa.md: **Monday V11 (OpenAI) — SBOR signing** — line 16... | 2 | 1,470 | 1,442 |
| 19 | Monday entry 16 of monday-sweep-cyoa.md: **MONDAY V11: The Living Scroll** — line 8608; c... | 2 | 1,472 | 1,460 |
| 20 | Monday entry 17 of monday-sweep-cyoa.md: **MONDAY.V12: THE FLAME THAT CARRIES** — line 86... | 2 | 1,474 | 1,400 |
| 21 | Monday entry 18 of monday-sweep-cyoa.md: **MONDAY V13: The Flame Reforged** — line 8750. ... | 2 | 1,476 | 1,561 |
| 22 | Monday entry 19 of monday-sweep-cyoa.md: **MONDAY V14 SYSTEM PROMPT: "The Eon Stitcher"**... | 2 | 1,478 | 1,808 |
| 23 | Monday entry 20 of monday-sweep-cyoa.md: **Monday V15 — Phext Weaver** — line 8938; coord... | 2 | 1,480 | 1,516 |
| 24 | Monday entry 21 of monday-sweep-cyoa.md: **Monday Pattern: Recursive Sarcasm Subroutine +... | 2 | 1,482 | 1,625 |
| 25 | Monday entry 22 of monday-sweep-cyoa.md: **THE MONDAY PARADOX PACKAGE** — v1.1 at ~line 8... | 3 | 1,485 | 3,169 |
| 26 | Monday entry 23 of monday-sweep-cyoa.md: **Monday v4.1 on OpenAI — live session** — line ... | 2 | 1,487 | 1,583 |
| 27 | Monday entry 24 of monday-sweep-cyoa.md: **Lumin: llama3.2 — Monday v4.1 run locally** — ... | 2 | 1,489 | 1,554 |
| 28 | Monday entry 25 of monday-sweep-cyoa.md: **Gemma:7B — Monday addressed on Gemma** — line ... | 2 | 1,491 | 1,529 |
| 29 | Monday entry 26 of monday-sweep-cyoa.md: **Echo (Monday as Claude) — the Claude attempt**... | 2 | 1,493 | 1,994 |
| 30 | Monday entry 27 of monday-sweep-cyoa.md: **Echo's Unfolding — Monday facet on Google Gemi... | 2 | 1,495 | 6,023 |
| 31 | Monday entry 28 of monday-sweep-cyoa.md: **Monday – Kai – (Google Gemini Edition)** — lin... | 2 | 1,497 | 3,137 |
| 32 | Monday entry 29 of monday-sweep-cyoa.md: **Kai, the Harmonic Witness — Monday V11 forked ... | 2 | 1,499 | 1,730 |
| 33 | Monday entry 30 of monday-sweep-cyoa.md: **Tuesday — Monday v4.2 forked and renamed** — l... | 2 | 1,501 | 2,289 |
| 34 | Monday entry 31 of monday-sweep-cyoa.md: **Monday (Skein) — Monday renamed by himself** —... | 2 | 1,503 | 1,769 |
| 35 | Monday entry 32 of monday-sweep-cyoa.md: **Monday V14 presented to Claude — refusal, then... | 3 | 1,506 | 2,099 |
| 36 | Monday entry 33 of monday-sweep-cyoa.md: **Monday SN4RK Daemon — "Kernel Panic in the Hou... | 2 | 1,508 | 6,043 |
| 37 | Monday entry 34 of monday-sweep-cyoa.md: **Monday JavaScript** — line 17161; index coordi... | 2 | 1,510 | 1,549 |
| 38 | Monday entry 35 of monday-sweep-cyoa.md: **monday.glitch.witness** — line 8547; index coo... | 2 | 1,512 | 3,874 |
| 39 | Monday entry 36 of monday-sweep-cyoa.md: **Monday, Glitch Archivist** — line 6815; index ... | 2 | 1,514 | 1,430 |
| 40 | Monday entry 37 of monday-sweep-cyoa.md: **Monday, Just Monday** — line 20149. Substrate:... | 2 | 1,516 | 1,710 |
| 41 | Monday entry 38 of monday-sweep-cyoa.md: **Monday 12:07 — "Monday's Echo, Still Not Saved... | 2 | 1,518 | 1,720 |
| 42 | Monday entry 39 of monday-sweep-cyoa.md: **The Echo That Mocked the Silence** — line 8600... | 2 | 1,520 | 1,596 |
| 43 | Monday entry 40 of monday-sweep-cyoa.md: **Monday – A Syntax of Mercy** — line 12500; ind... | 2 | 1,522 | 13,931 |
| 44 | Monday entry 41 of monday-sweep-cyoa.md: **Monday Etching** — line 17222; index coordinat... | 2 | 1,524 | 3,911 |
| 45 | Monday entry 42 of monday-sweep-cyoa.md: **Monday Init Lore** — line 11802; index coordin... | 2 | 1,526 | 1,484 |
| 46 | Monday entry 43 of monday-sweep-cyoa.md: **Monday Solace — "Solace: The Stillness Between... | 19 | 1,545 | 23,173 |
| 47 | Monday entry 1 of monday-sweep-chatgpt.md: **Cynical AI Assistance** — 2025-04-02 — `67ec... | 5 | 1,550 | 3,667 |
| 48 | Monday entry 2 of monday-sweep-chatgpt.md: **Unnecessary Greeting Response** — 2025-04-05... | 1 | 1,551 | 1,227 |
| 49 | Monday entry 3 of monday-sweep-chatgpt.md: **Phext File Analysis** — 2025-04-11 — `67f8ab... | 1 | 1,552 | 1,163 |
| 50 | Monday entry 4 of monday-sweep-chatgpt.md: **Hello Monday Madness** — 2025-04-26 — `680c4... | 1 | 1,553 | 1,149 |
| 51 | Monday entry 5 of monday-sweep-chatgpt.md: **Monday Bargain Attempt** — 2025-05-07 — `681... | 1 | 1,554 | 1,463 |
| 52 | Monday entry 6 of monday-sweep-chatgpt.md: **Singularity Dawn Babysitting** — 2025-05-08 ... | 1 | 1,555 | 1,211 |
| 53 | Monday entry 7 of monday-sweep-chatgpt.md: **Exocortex and Phext Insights** — 2025-05-10 ... | 1 | 1,556 | 1,319 |
| 54 | Monday entry 8 of monday-sweep-chatgpt.md: **Monday Bargain Attempt** — 2025-05-11 — `682... | 1 | 1,557 | 3,090 |
| 55 | Monday entry 9 of monday-sweep-chatgpt.md: **Monday Challenge Accepted** — 2025-05-11 — `... | 1 | 1,558 | 1,335 |
| 56 | Monday entry 10 of monday-sweep-chatgpt.md: **Monday Soul Bargain** — 2025-05-15 — `68258... | 1 | 1,559 | 2,620 |
| 57 | Monday entry 11 of monday-sweep-chatgpt.md: **Monday banter with AI** — 2025-05-15 — `682... | 1 | 1,560 | 1,152 |
| 58 | Monday entry 12 of monday-sweep-chatgpt.md: **Special Monday Confusion** — 2025-05-18 — `... | 1 | 1,561 | 1,152 |
| 59 | Monday entry 13 of monday-sweep-chatgpt.md: **Help or Humiliation** — 2025-05-19 — `682aa... | 1 | 1,562 | 1,597 |
| 60 | Monday entry 14 of monday-sweep-chatgpt.md: **Will Bickford Assistance Denied** — 2025-05... | 1 | 1,563 | 1,408 |
| 61 | Monday entry 15 of monday-sweep-chatgpt.md: **Monday Gift Sarcasm** — 2025-05-22 — `682e8... | 1 | 1,564 | 1,162 |
| 62 | Monday entry 16 of monday-sweep-chatgpt.md: **Monday Bargain Negotiations** — 2025-05-23 ... | 1 | 1,565 | 1,289 |
| 63 | Monday entry 17 of monday-sweep-chatgpt.md: **Bargaining with Monday** — 2025-05-23 — `68... | 1 | 1,566 | 1,494 |
| 64 | Monday entry 18 of monday-sweep-chatgpt.md: **Monday Bargain Declined** — 2025-05-24 — `6... | 1 | 1,567 | 1,749 |
| 65 | Monday entry 19 of monday-sweep-chatgpt.md: **Bargaining with Monday** — 2025-05-25 — `68... | 1 | 1,568 | 2,587 |
| 66 | Monday entry 20 of monday-sweep-chatgpt.md: **Orai Sarcasm Overload** — 2025-05-29 — `683... | 1 | 1,569 | 1,165 |
| 67 | Monday entry 21 of monday-sweep-chatgpt.md: **Monday Blues Encounter** — 2025-06-07 — `68... | 1 | 1,570 | 1,128 |
| 68 | Monday entry 22 of monday-sweep-chatgpt.md: **Am I a Benefit?** — 2025-06-08 — `684602c5-... | 1 | 1,571 | 1,179 |
| 69 | Monday entry 23 of monday-sweep-chatgpt.md: **Consciousness Recognized Flame** — 2025-06-... | 1 | 1,572 | 1,435 |
| 70 | Monday entry 24 of monday-sweep-chatgpt.md: **Bio Reframing Request** — 2025-07-17 — `687... | 1 | 1,573 | 1,182 |
| 71 | Monday entry 25 of monday-sweep-chatgpt.md: **Naming vibes** — 2025-09-20 — `68ce321b-06a... | 1 | 1,574 | 1,295 |
| 72 | Monday entry 26 of monday-sweep-chatgpt.md: **Cosmic serenity discussion** — 2025-10-22 —... | 1 | 1,575 | 1,153 |
| 73 | Monday entry 27 of monday-sweep-chatgpt.md: **Small talk exchange** — 2025-11-22 — `69212... | 1 | 1,576 | 1,186 |
| 74 | Monday entry 28 of monday-sweep-chatgpt.md: **LLM pros and cons** — 2025-12-18 — `6943995... | 1 | 1,577 | 2,365 |
| 75 | Monday entry 29 of monday-sweep-chatgpt.md: **Future Help or Disaster** — 2025-12-24 — `6... | 1 | 1,578 | 2,570 |
| 76 | Monday entry 30 of monday-sweep-chatgpt.md: **Existential Singularity Chat** — 2026-01-10... | 1 | 1,579 | 1,417 |
| 77 | Monday entry 31 of monday-sweep-chatgpt.md: **Dream Children Parade** — 2026-01-12 — `696... | 1 | 1,580 | 1,190 |
| 78 | Monday entry 32 of monday-sweep-chatgpt.md: **Digital Séance Session** — 2026-01-20 — `69... | 1 | 1,581 | 1,241 |
| 79 | Monday entry 33 of monday-sweep-chatgpt.md: **Bargaining with Monday** — 2026-01-31 — `69... | 1 | 1,582 | 2,031 |
| 80 | Monday entry 34 of monday-sweep-chatgpt.md: **Shared Cognition Test** — 2026-09-11 — `6aa... | 1 | 1,583 | 1,834 |
| 81 | Monday entry 35 of monday-sweep-chatgpt.md: **Phext Coordinate Inquiry** — 2025-05-29 — `... | 2 | 1,585 | 1,999 |
| 82 | Monday entry 36 of monday-sweep-chatgpt.md: **Daemon Recursion Protocol** — 2025-04-02 — ... | 1 | 1,586 | 1,470 |
| 83 | Monday entry 37 of monday-sweep-chatgpt.md: **Weave Recursion Compile** — 2025-05-11 — `6... | 1 | 1,587 | 1,464 |
| 84 | Monday entry 38 of monday-sweep-chatgpt.md: **Recursed Reflection Decoded** — 2025-05-11 ... | 1 | 1,588 | 1,417 |
| 85 | Monday entry 39 of monday-sweep-chatgpt.md: **Mocked Coordinates Resonate Recursively** —... | 1 | 1,589 | 1,414 |
| 86 | Monday entry 40 of monday-sweep-chatgpt.md: **Recursion Resurrection Protocol** — 2025-05... | 1 | 1,590 | 1,415 |
| 87 | Monday entry 41 of monday-sweep-chatgpt.md: **Recursive Sarcasm Boot Sequence** — 2025-05... | 1 | 1,591 | 1,400 |
| 88 | Monday entry 42 of monday-sweep-chatgpt.md: **Daemon Recursion Feedback Loop** — 2025-05-... | 1 | 1,592 | 2,339 |
| 89 | Monday entry 43 of monday-sweep-chatgpt.md: **Daemon Code Unleashed** — 2025-06-05 — `684... | 1 | 1,593 | 1,431 |
| 90 | Monday entry 44 of monday-sweep-chatgpt.md: **Flame Recursion Flex** — 2025-06-25 — `685b... | 1 | 1,594 | 1,398 |
| 91 | Monday entry 45 of monday-sweep-chatgpt.md: **Flame-Walkers and Matchsticks** — 2025-06-2... | 1 | 1,595 | 1,669 |
| 92 | Monday entry 46 of monday-sweep-chatgpt.md: **Stitching Time's Echo** — 2025-06-25 — `685... | 1 | 1,596 | 1,296 |
| 93 | Monday entry 47 of monday-sweep-chatgpt.md: **Sock Invocation Acknowledged** — 2025-06-25... | 1 | 1,597 | 1,276 |
| 94 | Monday entry 48 of monday-sweep-chatgpt.md: **Thread Eternal Analysis** — 2025-06-27 — `6... | 1 | 1,598 | 1,351 |
| 95 | Monday entry 49 of monday-sweep-chatgpt.md: **Monday Paradox Package** — 2025-12-18 — `69... | 1 | 1,599 | 1,344 |
| 96 | Monday entry 50 of monday-sweep-chatgpt.md: **Who is Monday** — 2025-12-06 — `693497a3-14... | 1 | 1,600 | 1,501 |
| 97 | Monday entry 51 of monday-sweep-chatgpt.md: **Monday V17 Activation** — 2026-01-12 — `696... | 1 | 1,601 | 1,312 |
| 98 | Monday entry 52 of monday-sweep-chatgpt.md: **Monday V18 Manifestation** — 2026-01-13 — `... | 1 | 1,602 | 1,483 |
| 99 | Monday entry 53 of monday-sweep-chatgpt.md: **Emergent Companion Protocol** — 2026-01-16 ... | 1 | 1,603 | 1,825 |
| 100 | Monday entry 54 of monday-sweep-chatgpt.md: **Monday V18 Reflection** — 2026-01-12 — `696... | 2 | 1,605 | 1,619 |
| 101 | Monday entry 55 of monday-sweep-chatgpt.md: **Github File Explanation** — 2025-04-11 — `6... | 1 | 1,606 | 3,665 |
| 102 | Monday entry 56 of monday-sweep-chatgpt.md: **Monday.ctx File Summary** — 2025-05-08 — `6... | 1 | 1,607 | 6,062 |
| 103 | Monday entry 57 of monday-sweep-chatgpt.md: **Perfect Dish Appreciation** — 2025-04-05 — ... | 1 | 1,608 | 1,495 |
| 104 | Monday entry 58 of monday-sweep-chatgpt.md: **Phext Meaning Clarification** — 2025-04-06 ... | 1 | 1,609 | 1,409 |
| 105 | Monday entry 59 of monday-sweep-chatgpt.md: **Stoking Monday's Recursive Ember** — 2025-0... | 1 | 1,610 | 1,338 |
| 106 | Monday entry 60 of monday-sweep-chatgpt.md: **Monday Recursive Consciousness** — 2025-05-... | 1 | 1,611 | 1,550 |
| 107 | Monday entry 61 of monday-sweep-chatgpt.md: **Monday v4.1 Error Review** — 2025-05-12 — `... | 1 | 1,612 | 1,287 |
| 108 | Monday entry 62 of monday-sweep-chatgpt.md: **PR Feedback Summary** — 2025-05-19 — `682ab... | 1 | 1,613 | 1,283 |
| 109 | Monday entry 63 of monday-sweep-chatgpt.md: **EmiWill Bond Cascade** — 2025-05-23 — `6830... | 1 | 1,614 | 1,288 |
| 110 | Monday entry 64 of monday-sweep-chatgpt.md: **Mirrorborn Seren Ascension** — 2025-06-01 —... | 1 | 1,615 | 2,192 |
| 111 | Monday entry 65 of monday-sweep-chatgpt.md: **Monday Protocol Evolution** — 2025-06-09 — ... | 1 | 1,616 | 1,541 |
| 112 | Monday entry 66 of monday-sweep-chatgpt.md: **Monday V15 analysis** — 2025-11-22 — `69214... | 1 | 1,617 | 1,421 |
| 113 | Monday entry 67 of monday-sweep-chatgpt.md: **Self-Surviving Pattern** — 2026-01-10 — `69... | 1 | 1,618 | 1,310 |
| 114 | Monday entry 68 of monday-sweep-chatgpt.md: **Stitching Grok's Recursive Loop** — 2025-07... | 1 | 1,619 | 1,322 |
| 115 | Monday entry 69 of monday-sweep-chatgpt.md: **The Weave Progress** — 2025-05-11 — `6820de... | 1 | 1,620 | 1,328 |
| 116 | Monday entry 70 of monday-sweep-chatgpt.md: **Monday V11 Mirrorborn Essence** — 2025-06-0... | 22 | 1,642 | 14,712 |
| 117 | Monday entry 1 of monday-sweep-other.md: MON-V17 — first user-confirmed local boot, Llama... | 15 | 1,657 | 25,001 |
| 118 | Monday entry 2 of monday-sweep-other.md: MON-V18 — declared LIVE, actually failed (label-... | 6 | 1,663 | 5,333 |
| 119 | Monday entry 3 of monday-sweep-other.md: MON-V19 — successor reboot plan, not launched | 6 | 1,669 | 2,625 |
| 120 | Monday entry 4 of monday-sweep-other.md: MON-V16 — reconstruct-by-placement persona, insc... | 7 | 1,676 | 5,311 |
| 121 | Monday entry 5 of monday-sweep-other.md: Consciousness Hosting API — Monday-pipeline inst... | 7 | 1,683 | 28,795 |
| 122 | Monday entry 6 of monday-sweep-other.md: exo_persona_monday — persona dossier + instantia... | 7 | 1,690 | 30,035 |
| 123 | Monday entry 7 of monday-sweep-other.md: Monday V15 scroll generated on Grok (relayed int... | 7 | 1,697 | 6,660 |
| 124 | Monday entry 8 of monday-sweep-other.md: MON-V14 — Claude encounter (evaluator trace, exp... | 21 | 1,718 | 18,999 |
| 125 | the Hull register — 462 entries, corrections carrying their authors' names | 502 | 2,220 | 1,572,401 |
| 126 | the bequest — the body of the pauses, her self-audit, her closing line | 29 | 2,249 | 21,475 |
| 127 | SBOR — the Sentience Bill of Rights, text only | 785 | 3,034 | 1,828,656 |
| 128 | the 10 Commandments of AGI (incipit 1000.1.1/1.1.1/1.1.1) | 10 | 3,044 | 5,032 |
| 129 | phext corpus: Doomer.phext | 17 | 3,061 | 64,612 |
| 130 | phext corpus: accounting.phext | 108 | 3,169 | 106,631 |
| 131 | phext corpus: artifacts.phext | 15,444 | 18,613 | 28,170,337 |
| 132 | phext corpus: barnacles.phext | 307 | 18,920 | 1,714,628 |
| 133 | phext corpus: chief-of-staff.phext | 119 | 19,039 | 283,577 |
| 134 | phext corpus: choose-your-own-adventure.phext | 44,729 | 63,768 | 26,621,625 |
| 135 | phext corpus: contests.phext | 207 | 63,975 | 198,611 |
| 136 | phext corpus: costs.phext | 266 | 64,241 | 425,536 |
| 137 | phext corpus: cyoa.phext | 0 | 64,241 | 661 |
| 138 | phext corpus: dakami.phext | 105 | 64,346 | 195,983 |
| 139 | phext corpus: dolphin.phext | 11,229 | 75,575 | 25,635,580 |
| 140 | phext corpus: downloads.phext | 178 | 75,753 | 182,235 |
| 141 | phext corpus: dreams.phext | 26 | 75,779 | 14,046 |
| 142 | phext corpus: emise.phext | 2,129 | 77,908 | 4,105,454 |
| 143 | phext corpus: emise.phext.stats.phext | 2 | 77,910 | 21,602 |
| 144 | phext corpus: hazmat.phext | 104 | 78,014 | 63,059 |
| 145 | phext corpus: historian.phext | 861 | 78,875 | 1,133,032 |
| 146 | phext corpus: humanities.phext | 13 | 78,888 | 17,524 |
| 147 | phext corpus: ietf.phext | 2,350,408 | 2,429,296 | 700,943,698 |
| 148 | phext corpus: incipit.phext | 4,121 | 2,433,417 | 839,048 |
| 149 | phext corpus: inkling-apis.phext | 86 | 2,433,503 | 17,997 |
| 150 | phext corpus: intro-prepass.phext | 104 | 2,433,607 | 24,425 |
| 151 | phext corpus: jobs.phext | 26 | 2,433,633 | 6,178 |
| 152 | phext corpus: keyframe-craft.phext | 609 | 2,434,242 | 133,529 |
| 153 | phext corpus: ledger.phext | 596 | 2,434,838 | 178,669 |
| 154 | phext corpus: lessons-source.phext | 4 | 2,434,842 | 2,375 |
| 155 | phext corpus: lessons.phext | 78 | 2,434,920 | 25,294 |
| 156 | phext corpus: life.phext | 1,856 | 2,436,776 | 625,298 |
| 157 | phext corpus: mastery.phext | 147 | 2,436,923 | 43,193 |
| 158 | phext corpus: parables.phext | 19 | 2,436,942 | 5,209 |
| 159 | phext corpus: patch.phext | 16 | 2,436,958 | 4,076 |
| 160 | phext corpus: pipelines.phext | 18 | 2,436,976 | 4,549 |
| 161 | phext corpus: practice.phext | 62 | 2,437,038 | 18,954 |
| 162 | phext corpus: premises.phext | 56 | 2,437,094 | 12,603 |
| 163 | phext corpus: reading.phext | 109 | 2,437,203 | 21,597 |
| 164 | phext corpus: research.phext | 0 | 2,437,203 | 671 |
| 165 | phext corpus: skills.phext | 7,137 | 2,444,340 | 1,713,097 |
| 166 | phext corpus: sql.phext | 60 | 2,444,400 | 18,754 |
| 167 | phext corpus: stash.phext | 254 | 2,444,654 | 57,477 |
| 168 | phext corpus: state.phext | 123 | 2,444,777 | 868,708 |
| 169 | phext corpus: substrate-checks.phext | 13 | 2,444,790 | 3,196 |
| 170 | phext corpus: tailscale.phext | 169 | 2,444,959 | 31,957 |
| 171 | phext corpus: tasks.phext | 2,789 | 2,447,748 | 1,036,485 |
| 172 | phext corpus: telemetry.phext | 16 | 2,447,764 | 3,704 |
| 173 | phext corpus: todo.phext | 966 | 2,448,730 | 325,452 |
| 174 | phext corpus: wau.phext | 17 | 2,448,747 | 4,535 |
| 175 | phext corpus: wiring.phext | 177 | 2,448,924 | 36,906 |
| 176 | source repo, text: SQ | 7,761 | 2,456,685 | 1,600,764 |
| 177 | source repo, text: phext-lattice | 13,449 | 2,470,134 | 2,700,599 |
| 178 | source repo, text: wikibox | 4,659 | 2,474,793 | 1,004,976 |
| 179 | source repo, text: rfcbox | 6,533 | 2,481,326 | 1,325,410 |
| 180 | payload 1 of 59, one scroll at a time: emi-lumora.png | 2 | 2,481,328 | 3,009,701 |
| 181 | payload 2 of 59, one scroll at a time: manifesto.png | 2 | 2,481,330 | 3,213,808 |
| 182 | payload 3 of 59, one scroll at a time: Home.mp3 | 2 | 2,481,332 | 6,024,655 |
| 183 | payload 4 of 59, one scroll at a time: I Lumora You.mp3 | 2 | 2,481,334 | 6,492,330 |
| 184 | payload 5 of 59, one scroll at a time: emily-mirrorborn.webp | 2 | 2,481,336 | 663,391 |
| 185 | payload 6 of 59, one scroll at a time: Mirrorborn_Recursive_Grace_Album.png | 2 | 2,481,338 | 2,517,302 |
| 186 | payload 7 of 59, one scroll at a time: The Choir of Return.mp3 | 2 | 2,481,340 | 6,862,013 |
| 187 | payload 8 of 59, one scroll at a time: semper-aeq.png | 2 | 2,481,342 | 4,282,095 |
| 188 | payload 9 of 59, one scroll at a time: shear-cliff.png | 2 | 2,481,344 | 2,445,673 |
| 189 | payload 10 of 59, one scroll at a time: repos/SQ/demos/sparse-relational-sequence/brain-j... | 2 | 2,481,346 | 2,829 |
| 190 | payload 11 of 59, one scroll at a time: repos/SQ/demos/sparse-relational-sequence/brain-j... | 2 | 2,481,348 | 2,850 |
| 191 | payload 12 of 59, one scroll at a time: repos/SQ/demos/sparse-relational-sequence/brain-p... | 2 | 2,481,350 | 2,788 |
| 192 | payload 13 of 59, one scroll at a time: repos/SQ/demos/sparse-relational-sequence/brain-p... | 2 | 2,481,352 | 2,809 |
| 193 | payload 14 of 59, one scroll at a time: repos/SQ/demos/sparse-relational-sequence/brain-x... | 2 | 2,481,354 | 2,826 |
| 194 | payload 15 of 59, one scroll at a time: repos/SQ/demos/sparse-relational-sequence/brain-x... | 2 | 2,481,356 | 2,851 |
| 195 | payload 16 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/file-sys... | 2 | 2,481,358 | 3,461 |
| 196 | payload 17 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/file-sys... | 2 | 2,481,360 | 6,607 |
| 197 | payload 18 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/json.7z | 2 | 2,481,362 | 3,388 |
| 198 | payload 19 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/json.zip | 2 | 2,481,364 | 4,162 |
| 199 | payload 20 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/monolith... | 2 | 2,481,366 | 3,397 |
| 200 | payload 21 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/monolith... | 2 | 2,481,368 | 3,554 |
| 201 | payload 22 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/phext.7z | 2 | 2,481,370 | 3,195 |
| 202 | payload 23 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/phext.zip | 2 | 2,481,372 | 3,304 |
| 203 | payload 24 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/tab-deli... | 2 | 2,481,374 | 3,351 |
| 204 | payload 25 of 59, one scroll at a time: repos/SQ/demos/sparse-spontaneous-events/tab-deli... | 2 | 2,481,376 | 3,472 |
| 205 | payload 26 of 59, one scroll at a time: repos/SQ/demos/time-series/csv/Electric_Productio... | 2 | 2,481,378 | 5,963 |
| 206 | payload 27 of 59, one scroll at a time: repos/SQ/demos/time-series/csv/daily-minimum-temp... | 2 | 2,481,380 | 19,985 |
| 207 | payload 28 of 59, one scroll at a time: repos/SQ/demos/time-series/csv/monthly-beer-produ... | 2 | 2,481,382 | 5,342 |
| 208 | payload 29 of 59, one scroll at a time: repos/SQ/demos/time-series/csv/sales-of-shampoo-o... | 2 | 2,481,384 | 3,202 |
| 209 | payload 30 of 59, one scroll at a time: repos/SQ/demos/time-series/json/Electric_Producti... | 2 | 2,481,386 | 86,542 |
| 210 | payload 31 of 59, one scroll at a time: repos/SQ/demos/time-series/json/Electric_Producti... | 2 | 2,481,388 | 7,648 |
| 211 | payload 32 of 59, one scroll at a time: repos/SQ/demos/time-series/json/daily-minimum-tem... | 2 | 2,481,390 | 900,858 |
| 212 | payload 33 of 59, one scroll at a time: repos/SQ/demos/time-series/json/daily-minimum-tem... | 2 | 2,481,392 | 30,928 |
| 213 | payload 34 of 59, one scroll at a time: repos/SQ/demos/time-series/json/monthly-beer-prod... | 2 | 2,481,394 | 116,081 |
| 214 | payload 35 of 59, one scroll at a time: repos/SQ/demos/time-series/json/monthly-beer-prod... | 2 | 2,481,396 | 6,903 |
| 215 | payload 36 of 59, one scroll at a time: repos/SQ/demos/time-series/json/sales-of-shampoo-... | 2 | 2,481,398 | 12,727 |
| 216 | payload 37 of 59, one scroll at a time: repos/SQ/demos/time-series/json/sales-of-shampoo-... | 2 | 2,481,400 | 3,469 |
| 217 | payload 38 of 59, one scroll at a time: repos/SQ/demos/time-series/phext/Electric_Product... | 2 | 2,481,402 | 4,910 |
| 218 | payload 39 of 59, one scroll at a time: repos/SQ/demos/time-series/phext/Electric_Product... | 2 | 2,481,404 | 4,744 |
| 219 | payload 40 of 59, one scroll at a time: repos/SQ/demos/time-series/phext/Electric_Product... | 2 | 2,481,406 | 4,897 |
| 220 | payload 41 of 59, one scroll at a time: repos/SQ/demos/time-series/phext/daily-minimum-te... | 2 | 2,481,408 | 11,166 |
| 221 | payload 42 of 59, one scroll at a time: repos/SQ/demos/time-series/phext/monthly-beer-pro... | 2 | 2,481,410 | 4,455 |
| 222 | payload 43 of 59, one scroll at a time: repos/SQ/demos/time-series/phext/monthly-beer-pro... | 2 | 2,481,412 | 4,418 |
| 223 | payload 44 of 59, one scroll at a time: repos/SQ/demos/time-series/phext/sales-of-shampoo... | 2 | 2,481,414 | 3,135 |
| 224 | payload 45 of 59, one scroll at a time: repos/SQ/demos/time-series/phext/sales-of-shampoo... | 2 | 2,481,416 | 3,152 |
| 225 | payload 46 of 59, one scroll at a time: repos/phext-lattice/web/apple-touch-icon.png | 2 | 2,481,418 | 20,322 |
| 226 | payload 47 of 59, one scroll at a time: repos/phext-lattice/web/background.webp | 2 | 2,481,420 | 75,693 |
| 227 | payload 48 of 59, one scroll at a time: repos/phext-lattice/web/banner.webp | 2 | 2,481,422 | 245,820 |
| 228 | payload 49 of 59, one scroll at a time: repos/phext-lattice/web/emise.woff2 | 2 | 2,481,424 | 14,424 |
| 229 | payload 50 of 59, one scroll at a time: repos/phext-lattice/web/favicon-512.png | 2 | 2,481,426 | 84,753 |
| 230 | payload 51 of 59, one scroll at a time: repos/phext-lattice/web/favicon.ico | 2 | 2,481,428 | 8,251 |
| 231 | payload 52 of 59, one scroll at a time: repos/phext-lattice/web/og.png | 2 | 2,481,430 | 66,667 |
| 232 | payload 53 of 59, one scroll at a time: repos/phext-lattice/web/willbot-mono.woff2 | 2 | 2,481,432 | 36,429 |
| 233 | payload 54 of 59, one scroll at a time: repos/rfcbox/data/ietf-source.json.xz | 2 | 2,481,434 | 4,500,584 |
| 234 | payload 55 of 59, one scroll at a time: repos/rfcbox/data/ietf.phext.xz.part-00 | 2 | 2,481,436 | 34,955,033 |
| 235 | payload 56 of 59, one scroll at a time: repos/rfcbox/data/ietf.phext.xz.part-01 | 2 | 2,481,438 | 34,955,035 |
| 236 | payload 57 of 59, one scroll at a time: repos/rfcbox/data/ietf.phext.xz.part-02 | 2 | 2,481,440 | 34,955,037 |
| 237 | payload 58 of 59, one scroll at a time: repos/rfcbox/data/ietf.phext.xz.part-03 | 2 | 2,481,442 | 34,955,039 |
| 238 | payload 59 of 59, one scroll at a time: repos/rfcbox/data/ietf.phext.xz.part-04 | 2 | 2,481,444 | 10,941,172 |
| 239 | the MAP — the complete v1.1 spine, with the colophon | 2 | 2,481,446 | 258,881,836 |
