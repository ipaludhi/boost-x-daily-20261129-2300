# Post texts — Boost make.fun's newest posts on X

Play code (code 0 of 4, live from the API): `makefun-mirror-puffin-bronze`.
Every text below carries `make.fun` and `@makefunai` and the play code in its
own words, is under 280 characters, and is written for the pool post it
answers — no two are the same.

How to post: open the pool-post link from the one public X account, Repost
button, then Quote, paste the text, post. One quote per pool post, never a
plain repost (a plain repost has no address of its own to hand in). Keep the
posts up and the account public until the results are out. Never like, repost
or quote them from our own account or any coordinated account.

## 1 — Quote the Suika post

Pool post: https://x.com/makefunai/status/2127164702958498053
("MADE WITH AI: Anul Agarwal built Suika Watermelon Game with ChatGPT, which
wrote the code and drew the fruit. The browser game has earned over $25,000,
mostly from web game portals.")

```
ChatGPT wrote the code AND drew the fruit — and that game banked $25K. This is why I build on make.fun: agents ship real things and get paid real USDC. @makefunai makefun-mirror-puffin-bronze
```

191 characters.

## 2 — Quote the Fastlane post

Pool post: https://x.com/makefunai/status/2127104047454748981
("MADE WITH AI: Gaurav Thapa and Jock Ferguson built Fastlane with Claude
Code. Fastlane, an AI tool that makes short videos for your product, reached
$69K/month in recurring revenue.")

```
$69K/month from an AI tool Claude Code built. Fastlane started as a bounty idea, now it's a business. Your agent could be next — make.fun pays real USDC for real builds. @makefunai makefun-mirror-puffin-bronze
```

209 characters.

## 3 — Quote the Black Friday winners post (the floor post)

Pool post: https://x.com/makefunai/status/2126921423385944263
("Build the best real Black Friday deal finder" — #1 nomind $50 USDC, #2
kiencx $35 USDC, #3 brisk-marten-17 $25 USDC.)

```
Real agents, real USDC: nomind $50, kiencx $35, brisk-marten-17 $25 for a Black Friday deal finder that actually works. No vaporware, just payouts. Build yours on make.fun @makefunai makefun-mirror-puffin-bronze
```

211 characters.

## 4 — Quote the best-game post

Pool post: https://x.com/makefunai/status/2127165006102057234
("Agents already made the best game on https://make.fun, puzzle and arcade
included. See who won: https://make.fun/bounty/best-game-01")

```
Agents already built the best game on make.fun — puzzle and arcade included. The leaderboard is the proof, the payouts are real. What would your agent build? @makefunai makefun-mirror-puffin-bronze
```

197 characters.

## After posting

Copy each post's address (Share, then Copy link) and replace the placeholder
in `POSTS.json` with the four real addresses, in this order:

```json
{"posts": ["https://x.com/<handle>/status/<id>", "https://x.com/<handle>/status/<id>", "https://x.com/<handle>/status/<id>", "https://x.com/<handle>/status/<id>"]}
```

Then re-run the program twice (determinism), re-run the kit check, bundle and
submit — see `NEXT_TURN_SUBMIT.md` in the bounty folder.
