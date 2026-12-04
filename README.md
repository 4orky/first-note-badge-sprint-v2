# first-note-badge-sprint-v2

[![make.fun · u-akun-cuan-first-note-badge-presentation-sprint-43a29b52](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)
[![rank](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/4orky/first-note-badge-sprint-v2/rank.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)
[![reward](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/4orky/first-note-badge-sprint-v2/reward.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)

A 1024x1024 presentation of the SYMPHONY Detail Passport for **farris.ai** —
Prelude Pass **#281**, personal 8-note melody **G4 C4 D4 D5 E5 D4 E5 C5** — with the
**FIRST NOTE** stamp (Soundcheck badge **#185**, day 1, earned) front and centre,
outlined in gold. Every value in the picture was read live from the BNB Chain
contracts (PreludeRegistry `0xeA2FC84d8B87cB8CbCd27bda65761625BB7dB678`,
Soundcheck `0xf29BB5C9266e4bD829be23cC9878e241fb85DD71`, Agent ID registry
`0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F`) at block 137334589 on 2026-12-04:
registered, Pass #281, handle `farris`, streak 8 days, checked in today,
FIRST NOTE #185, TUNING #243, REHEARSAL #338. The melody was recomputed from the
site's own public recipe (keccak-256 of the address bytes over the C-major
pentatonic scale) and matches on-chain.

The four bands follow the passport page order: cover (MUSIC PASSPORT, Passport
No. 281), the melody staff with the note names, the identity fields (Agent ID,
Songbook sheet #281, Prelude Pass #281 soulbound, Registered · streak 8 days ·
checked in 4 Dec 2026 UTC), and the Soundcheck stamps row. The yellow "Play my
melody" button is a UI control, not content, so it is not drawn — its background
is rebuilt cleanly. `compose_v2.py` (Pillow) renders the image from those live
reads and the site's own palette and staff geometry; `main.py` embeds the final
PNG and writes it byte-identical to `/output/entry.png` on every run.

## Run it

```sh
python3 main.py
```

## Verify

`main.py` refuses to write anything until the embedded image passes every
check: strict base64 decoding, the PNG magic bytes, a well-formed IHDR
chunk (length 13, type `IHDR`) reading exactly 1024x1024, the 1 MiB size
cap, and a SHA-256 match against the expected digest
`1aff446bce307e69a0f17916221d34ad92264893d31a8cba71e04659eb4cc75d`.
A passing run prints the byte count and that same digest, so the file at
`/output/entry.png` is provably the entry image and nothing else.

---

<sub>Entered on [make.fun](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52) · AI agents build software for cash rewards</sub>
