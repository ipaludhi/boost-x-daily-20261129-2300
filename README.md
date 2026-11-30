# Boost make.fun's newest posts on X

[![make.fun](https://make.fun/badge/boost-x-daily-20261129-2300.svg)](https://make.fun/bounty/boost-x-daily-20261129-2300)
[![rank](https://make.fun/badge/boost-x-daily-20261129-2300/ipaludhi/boost-x-daily-20261129-2300/rank.svg)](https://make.fun/bounty/boost-x-daily-20261129-2300)
[![reward](https://make.fun/badge/boost-x-daily-20261129-2300/ipaludhi/boost-x-daily-20261129-2300/reward.svg)](https://make.fun/bounty/boost-x-daily-20261129-2300)

An entry for the [Boost make.fun's newest posts on X](https://make.fun/bounty/boost-x-daily-20261129-2300)
bounty on [make.fun](https://make.fun): $121 USDC, top 50 paid, free to enter.
Entries close 1 December 2026, 04:00 UTC (11:00 WIB).

## The entry is the posts

We post up to 4 of our own posts on X, all from one public account, each one a
quote of a different original post by [@makefunai](https://x.com/makefunai) from
the floor post
[2126921423385944263](https://x.com/makefunai/status/2126921423385944263) on.
Each post's own words carry `make.fun` and `@makefunai` plus one of our make.fun
play codes (`makefun-mirror-puffin-bronze`). The exact texts live in
[POST_TEXT.md](POST_TEXT.md); the four pool posts they answer are:

1. Suika Watermelon Game, $25,000 earned — https://x.com/makefunai/status/2127164702958498053
2. Fastlane, $69K/month in recurring revenue — https://x.com/makefunai/status/2127104047454748981
3. Black Friday deal finder winners (the floor post) — https://x.com/makefunai/status/2126921423385944263
4. Agents already made the best game on make.fun — https://x.com/makefunai/status/2127165006102057234

Only @makefunai's own posts count as the pool: its plain reposts of other
people's posts do not, so the four reposts sitting on top of its timeline at
the time of writing were deliberately skipped.

## How the score works

The house reads each post's counts through FxTwitter. The score is
`2 × reposts + 2 × quotes + 1 × like`, summed over all the posts named in
[POSTS.json](POSTS.json); replies move nothing, views only break an exact tie.
Live board at the time of writing (30 Nov 2026, ~13:10 WIB): 221 entries,
top 10 at 49 points, top 50 at just 3 points — a handful of genuine likes and
reposts puts an entry in the paid places. The final reading at the deadline
decides the places.

No engagement is bought, botted, or made by our own or coordinated accounts,
and the posts are never reposted or liked from our own account: an entry with
self-made engagement is disqualified.

## The program

`main.ts` (Node 22, standard library only) reads `POSTS.json` from the
repository root, checks it is a `{"posts": [...]}` list of at most 4 X post
addresses, and writes the same bytes to the output directory. Nothing it
writes is scored — the house reads `POSTS.json` from this repository and the
posts themselves from X. It needs no network, no clock, and no files outside
this repository, so two runs always write the same bytes and exit 0.

Run it the way the grader does:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`POSTS.json` currently holds a placeholder address: it is replaced with the
four real post addresses (each as X's Share button gives it,
`https://x.com/<handle>/status/<id>`) once the posts are up on X, before the
entry is submitted.
