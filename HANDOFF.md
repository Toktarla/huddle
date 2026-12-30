# Huddle — session handoff

Updated: 2026-12-30, about 15:45 (UTC+5). Integration green; balance decision and local playtest are next. Purpose: if this session stops for any
reason (token limit, smart-router limit, or a manual stop), the next session
resumes from this file instead of redoing work. Keep this file current at every
milestone; do not wait until the limit is imminent.

## What this is

One TV/laptop screen, phones as controllers in the browser. Four games:
Ранжир, Прикинь, Подмена, Ковчег-7. Stack: TypeScript, npm workspaces,
Socket.IO, Zod, React + Vite, Motion, Vitest, Playwright (Chrome channel).
Spec authority: `docs/06-cursor-master-prompt.md` (beats every other doc).
Section map: §1 platform 39-131, §2 common 132-156, §3 Ранжир 157-245,
§4 Прикинь 246-333, §5 Подмена 334-445, §6 Ковчег 446-701, §7 702, §8 712,
§9 tests 718, §10 hooks 729, §11 design 737, §12 acceptance 760.

Hard product rules: no AI deciding anything; no voice (Опекун lines are
typewriter text with a line id); phones silent (phone code never imports
`lib/audio`); no politics/religion in content; no spectators and no latecomers
mid-match; no human moderation (simple banned-word list only); content does
not repeat within a room over an evening; all numbers in
`config/settings.json`, UI texts in `apps/web/src/i18n/ru/*.json`, all
randomness/timers on the server. Views must never leak secrets before the reveal.

## State right now

- **Platform: done and smoke-verified in a real browser** before the games
  landed (room create, join, lobby, menu, match start, results at 7 and 10
  players; 19 platform tests passed then). Fixed along the way: menu covers
  running off-screen, TV hyphenation, long nicks cut off, a path typo in
  `assets/characters/ranzhir/06.svg` + `chars.js`, favicon 404.
- **Ранжир: reported done by its agent.** 39 tests, typecheck, Chrome at
  4/7/10 players with long nicks, CDP touch test (drag, arrows, reload,
  reconnect, pause). Draft syncs live; only `ready` counts as responded.
- **Прикинь: reported done by its agent.** 77 tests, typecheck, Chrome at
  4/7/10 players. Custom phone keypad, spoken-form preview, leader lines for
  clustered answers.
- **Подмена: reported done by its agent.** 129 tests, typecheck, Chrome at
  4/7/8 players. All 4 modes, secrecy hardening (identical neutral role cards,
  hold-to-peek reminders), drawing drafts per stroke.
- **Ковчег-7 core: reported done by its agent.** Plays rollcall-to-results
  with the real Procedures; 426 Ковчег tests (core + procedures), Chrome
  full matches at 5, 7, 10 players. Balance: at default bot accuracy the
  human escape rate is in the 61-84% target (69-77%), but at 90% accuracy
  it is 90-95% and takeovers nearly vanish. Whether to harden the escape
  for strong groups is the user's pending decision; spec numbers unchanged.
- **Ковчег-7 procedures: reported done by its agent.** All 18 procedures from the
  current §6.6 (the spec file lists 18, not the 16 in the launch prompt; the
  agent followed the file and replaced the old placeholder IDs/settings),
  254 tests, typecheck, Chrome live-match check of `bomb` only. Minor
  deviation: in `horseRace` any participant may press start (`ProcedureContext`
  has no `hostId`). Interface between core and procedures is fixed in
  `packages/engine/src/games/kovcheg/procedure.ts` and
  `apps/web/src/games/kovcheg/procedures/types.ts`; screenshots via
  `npx tsx tools/shots.ts --game kovcheg --procedure <id> ...`.
- **Main-agent integration: DONE 2026-12-30 ~15:41.** `npm run typecheck`
  clean, `npm run build` ok, `npm test` 690/690 passed (18 files), and a
  Ковчег browser smoke run (7 players, first 10 phases) reported 0 layout
  or console problems. Each game agent also ran its own Chrome checks.
  Still owed during the local playtest: reconnect in every phase, host
  controls inside games, "Ещё раз" / "Другая игра", results with real
  (non-skipped) scores, sound/video playback, real-phone LAN join.

Swarm brief given to every agent: `docs/implementation-brief.md`
(copy of the original `/tmp/huddle-brief.md`).

## Git

- Local repo initialized; branch `main`; remote
  `https://github.com/Toktarla/huddle.git`.
- Pushed so far: README, this handoff, and the swarm brief (docs commits).
- All code and assets (~104 MB, largest file a 19 MB video, well under
  GitHub's 100 MB/file limit) are committed locally only, on top of the
  pushed docs commits. Do not push them until the repo is private.
- No secret-like filenames found. Repo visibility confirmed PUBLIC on
  2026-12-30: an unauthenticated request to api.github.com/repos/Toktarla/huddle
  returned 200. The user was told to make it private before the code push
  (it contains question banks with answers and planning docs).

## Model quota and fallback

- User report, 2026-12-30 14:39 (UTC+5): about $20/month plan, renews and
  resets 18 Jan 2027 (UTC); Grok Models quota at 14% remaining.
- Policy: default (non-Grok) models first. Only if a non-Grok model or agent
  hits its limit, fall back to Grok for the remaining critical work:
  subagents launched with model `grok-4.7-high` (small fixes:
  `grok-4.7-high-fast`).
- The Grok quota is scarce: reserve it for finishing blocked work,
  integration fixes, and the final handoff. Defer optional polish and
  extra QA rounds until it resets on 18 Jan 2027 or the primary quota
  is back.
- The main session's own model cannot be switched by the agent mid-session;
  the fallback applies to subagent launches and to the user's/smart-router's
  model choice for the main session.

## Decisions already taken (do not relitigate silently)

- No-repeat content pool: when exhausted, only the older half is released.
- "Enough players" counts connected players.
- Results stay on screen while new players can still join the room.
- Ранжир: folk-order screen skipped when nobody answered; award ties go to
  the higher-ranked player; moving a card sends `draft` immediately so a
  timeout or reload scores what is on screen.
- Подмена: kicking the last impostor mid-mode ends the mode with no
  group-win or survivor bonus; both role cards look identical on purpose.
- Прикинь: average deviation is the geometric mean of error factors;
  kick during the reveal passes the closest bonus to the next player.
- Ковчег: `settings.kovcheg.forceProcedure` forces one procedure (testing
  aid); core tolerates an empty procedure list during development.

## Resume steps, in order

1. All five agents have reported done and integration passed (step 2).
   If code changed since, re-run step 2 before continuing.
2. `npm run typecheck`, `npm test`, `npm run build`. (Done 2026-12-30 ~15:41: clean, 690/690 tests, build ok.) Fix integration errors:
   platform files belong to the main agent; game files to their owners.
3. Browser QA per game:
   `npx tsx tools/shots.ts --game <id> --players 7 --phases 14 --out .shots/<id>-7`
   then 4 and 10 players, `--seed-nicks long`, phone 360x640, and for
   Ковчег each `--procedure <id>`. Read the PNGs; fix every reported overlap
   or cut-off text. Options are documented at the top of `tools/shots.ts`.
4. Verify by hand-simulation: full bot matches of all four games, reconnect
   in each phase, host controls (pause, skip, kick, bots, shortage),
   "Ещё раз" / "Другая игра", sound unlock after click, videos, and joining
   from a real phone over LAN Wi-Fi if available.
5. User plays locally: `npm run dev` (server :3000, Vite :5173, TV at
   `/tv`) or `npm start`. Fix feedback in small commits.
6. Only then: `git add` everything, commit, push to `origin main`.

## Ownership map (for any re-launched agent)

| Part | Files |
|---|---|
| Ранжир | `packages/shared/src/games/ranzhir.ts`, `packages/engine/src/games/ranzhir/**`, `packages/engine/test/ranzhir/**`, `apps/web/src/games/ranzhir/**`, `apps/web/src/i18n/ru/ranzhir.json`, `ranzhir` in `config/settings.json` |
| Прикинь | same pattern with `prikin` |
| Подмена | same pattern with `podmena` |
| Ковчег core | `packages/shared/src/games/kovcheg.ts`, `packages/engine/src/games/kovcheg/**` except `procedures/`, matching tests and web files except `procedures/`, `kovcheg.json`, `kovcheg` settings except `procedures` |
| Ковчег procedures | `packages/shared/src/games/kovcheg-procedures.ts`, `packages/engine/src/games/kovcheg/procedures/**`, its tests, `apps/web/src/games/kovcheg/procedures/**`, `kovcheg-procedures.json`, `kovcheg.procedures` settings |

## Open risks

- Reconnect mid-match in every phase, host controls inside games, TV audio
  and video playback: coded and partly exercised, not yet finally verified.
- Ковчег in a browser: phone reload mid-match and Опекун pause lines not
  yet tested. Repeated pauses inside one phase repeat the same Опекун line
  (the platform does not notify the game about pauses).
- `horseRace` procedure: any participant may press the start button
  (`ProcedureContext` has no `hostId`), not only the host.
- Platform: first place receives an evening star even when nobody escapes
  in Ковчег. Confirm this is intended.
- Tech debt: the Ковчег engine `game.ts` is about 524 lines; split the
  escape logic into its own module when next touching it.
- `tools/shots.ts` hung once during a run (the match kept going); add an
  overall timeout. `.shots/` is gitignored but had grown to about 1.3 GB
  of regenerable screenshots by 2026-12-30; safe to delete.
- Balance decision pending (see Ковчег core bullet): default bots are in
  target, expert bots escape too easily at 90-95%.
- `docs/plan.md` and `docs/tz.*` are partly superseded by
  `docs/06-cursor-master-prompt.md`; delete or archive them when convenient.
- Generated `*.g.dart` files must never be edited (standing user rule; none
  exist in this project).
