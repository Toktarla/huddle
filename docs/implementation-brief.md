# Huddle: common brief for every implementation agent

You are one of five agents working IN PARALLEL in the same folder `/Users/toktarsultan/MyProjects/ArmanBox` (no git). Each owns separate files. The platform (rooms, sockets, timers, lobby, menu, results shell, host controls, bots) is finished and works. You build one part completely: rules, tests, content loading, TV screens, phone screens, texts, sounds, animation. Not a prototype: no TODOs, no placeholders, no stubs left.

## Read first
1. `docs/06-cursor-master-prompt.md`: THE SPEC and the only authority. Read §1 (39-131), §2 (132-156), your game's section, §8-§12 (712-776). It beats all other docs. Implement every rule and number exactly.
2. `docs/05-design-direction.md` (your game) and the end of `docs/04-prototype-spec-cursor.md` (layout rules for text and characters).
3. The design mockup of your game: picture `/tmp/ref/<game>-screens.png` (also `-c.png`, cropped) and its markup `assets/screens/<game>-screens.html` (CSS tokens, sizes; strip `<svg.*?</svg>` with Python before reading, the file is huge). Your screens must look like the mockups or better. Never edit `assets/`.
4. `content/README.md` and your content JSON (Russian field names, `{описание, items}`). Never edit content.
5. Code: `packages/shared/src/{core,protocol}.ts`, all of `packages/engine/src/core/`, `packages/engine/test/helpers.ts`, `apps/web/src/{ui,lib}/`, `apps/web/src/styles/base.css`, `apps/web/src/phone/phone.css`, `apps/web/src/games/types.ts`, `apps/web/src/tv/{PosterResults.tsx,tv.css,TvApp.tsx}`, `apps/web/src/phone/PhoneApp.tsx`.

## Hard rules of the product
- No AI, no voice, no politics/religion. Phones are SILENT: phone code never imports `lib/audio` or anything from the TV bundle, no vibration.
- Views (`tvView`, `phoneView`) must NEVER contain a secret before its reveal: right answers or order, roles, who voted for whom, other people's unpublished text, "who has not answered correctly". Everything sent can be read in the browser dev tools. A player's own secret is allowed only in their own phoneView. Do not put more in the view than is drawn.
- All randomness through `ctx.rng`, all time through phases/cues. Never `Math.random`, `Date.now` or timers in the engine. All numbers from `config/settings.json`. UI texts only in your i18n file.
- Phones open the site over plain http on the LAN: no `crypto.randomUUID`, clipboard, wakeLock, or other secure-context API.
- Phone reload or reconnect in ANY phase must restore the full state from the view alone (own answer, draft where the spec demands it, etc).
- A player may drop, return or be kicked in any phase; a match may be cut by `finishEarly` in any phase. Nothing may crash or hang.
- Reject invalid input with `rejected('<code>')`; every own code has a text in `<ns>.error.<code>`. Zod-validate every action (lengths, ranges, sizes, finite integers).

## Contracts
- Replace the placeholder types in your shared file with precise discriminated unions (per phase for views, per type for actions). Results always contain `standings` and `awards`, plus anything your results screen needs.
- `Game`: `enter({key,durationMs,collect,skipVote,video,cues})`, `markResponded`, `expectedIds`, etc. The runner ends a collecting phase early when all connected expected players responded. If a player may change an answer, follow the spec on when it counts as given.
- Content no-repeat: `ctx.pools.take(pool, items, rng, ...preferences)`; keep pool names stable.
- `botActions` must play sensibly in every phase that takes input (used by simulations and the "add bot" button).
- TV components are 1920×1080 (fixed stage, position in px). Phone: from 360×640 up, no page scroll except where unavoidable, tap targets ≥ 48 px, main action near the bottom.
- `Match` stays mounted through the whole match; switch by `view.phase`, key by `phase.seq` where animations restart.
- Ready kit: `Character`, `TimerText/TimerRing/TimerBar`, `CountUp`, `DrawPad`/`StrokeView`, `PhaseVideo`, `useSfx`, `useMusic`, `playSfx`, `t/tn/formatNumber`, `PosterResults`, `motion/react`. Sounds: ids in `assets/audio-manifest.json` with your prefix; use all that fit, at the right moment.
- CSS: one plain CSS file (or two: tv/phone) next to your components, imported by them; prefix every class with your game's short code (`rz-`, `pk-`, `pd-`, `kv-`, `kp-` for procedures) so games do not collide. Set fonts and colours from the mockup tokens. If phone theme variables need tuning, override them in your CSS.

## Design bar
You are also a senior UI/UX designer. The result must feel like a finished party game: strong hierarchy, characters present and alive, clear reveals in beats (use `cues` or timed CSS/motion inside the phase), nothing static for long. Text is readable from 3 metres on the TV (body ≥ 24 px, nothing important under 20). No overlaps, no cut-off text, no text over faces; works at the minimum, 7 and maximum number of players and with the longest strings from the content and 12-letter wide nicks. Russian texts are plain, short and human, not advertising. No emoji in the interface (except where emoji ARE the game). Avoid generic AI look: no purple gradients, no rounded-card soup, no glassmorphism.

## Code bar
Senior TypeScript: strict, no `any`, small files split by responsibility (rules / scoring / views / screens), no dead code, no new dependencies, no deprecated APIs. Comments only where the reason is not obvious. English code and comments, Russian UI.

## Files you must not touch
Anything outside your owned list. Other agents are editing theirs right now, so shared builds may break for a minute because of someone else's file: wait briefly and retry; never "fix" foreign files. If the platform has a real bug or lacks something, work around it cleanly inside your files if possible and describe it in your final report. In `config/settings.json` you may only change or add keys inside your own section, with a small targeted edit (re-read just before editing).

## Verify before you report (mandatory)
- `npm run typecheck`, `npx vitest run packages/engine/test/<yours>`; all green. Tests per §9 plus: scoring tables from the spec as cases, a full bot match at min/7/max players over several seeds, disconnect/kick/finishEarly in every phase, no secret in any view before the reveal (serialize the view with JSON.stringify and search).
- Look at your screens in real Chrome. The tool plays a real match and photographs TV and phone in every phase, and reports cut-off and overlapping text and console errors:
  `npx tsx tools/shots.ts --game <id> --players 7 --phases 14 --out .shots/<id>-7`
  Options are described at the top of the file (`--skip-to`, `--at 0.2,0.6,0.95`, `--tap <css>`, `--full`, `--results`, `--seed-nicks long`, `--size 390x844`, `--procedure <id>`). Always pass your own `--out` under `.shots/<id>…`. Run anything over a minute in the background.
  READ the pictures with the Read tool, criticise them as a designer against the mockup, fix, repeat. Cover every phase, min/7/max players, long nicks, phone at 360×640. Reported problems must be fixed or be proven false alarms.
- Never claim something you did not check.

## Final report (short)
What is done, what was verified and how (numbers), decisions where the spec was ambiguous, platform problems found, anything not done.
