# Changelog

English (current) · [简体中文](CHANGELOG.md)

## v2.8.3 — 2026-12-14 (ice hits require a run-up)

- Added a run-up requirement for hitting ice: the slide must start at least two tiles away from the ice block (at least one empty tile between), so pushing from directly next to it no longer damages the ice and shows a "need a run-up" hint.
- Game logic: `slide()` records the origin in `G.slideStart`; `advance()` checks the Manhattan distance from the origin to the ice before applying a hit and blocks it when the distance is under 2.
- Solver `solve()` applies the same run-up constraint, so level generation filters by the new rule and every solution satisfies it.
- The v2.8.2 rule is kept: after a crack you must slide away and return for the second hit. Pushing from next to the ice and repeated in-place hits are both blocked.
- Trilingual strings synced: tagline, rules, toasts and level tips all mention the run-up; added `toastRunup` in all three languages.
- Verified: end-to-end simulation of adjacent push (no effect) → run-up crack → adjacent re-push (no effect) → slide away and return with run-up to shatter, all passed; 100/100 levels still solvable.
- Version bumped to v2.8.3; `BEST_KEY` bumped to `iceRunBest_v283` (rule change resets old scores).

## v2.8.2 — 2026-12-14 (fixed slide-away unlock)

- Fixed the lock not clearing after sliding away from cracked ice: `arrive()` updated `G.player` to the new cell before checking whether the position changed, so the condition was always false. Previously you had to crack a different ice block (or hit a trap / portal) to unlock.
- Now `arrive()` records whether the player actually changed cell before updating the position. Sliding away clears `lastCrack` immediately, so returning to the same block allows the second hit.
- Rule unchanged: repeatedly hitting the same ice in place is still blocked; you must leave and come back.
- Verified: end-to-end simulation of crack → slide away → return to the same ice → second hit shatters it; in-place repeat keeps hp at 1; solver unchanged and 100/100 levels remain solvable.
- Version bumped to v2.8.2 (trilingual strings updated); `BEST_KEY` bumped to `iceRunBest_v282` (behavior fix resets old scores).

## v2.8.1 — 2026-12-13 (fixed v2.8 control failure)

- Fixed keyboard arrows and on-screen direction buttons not moving the snowman (keys had no effect, timer stayed at 0.0).
- Root cause: v2.8 introduced a global trilingual function `t()`, while `render()` already had a local variable `const t=G.tick` (animation time). The local `t` shadowed the global function, so every frame threw `TypeError: t is not a function` at `t('lvTag',...)`. The `requestAnimationFrame` chain broke → no animation, no HUD refresh, and input appeared unresponsive.
- Fix: renamed the local `t` in `render()` to `now` (and updated `drawBackground/drawTile/drawPlayer` calls); the global `t()` stayed unchanged.
- On-screen D-pad: switched from `pointerdown` to `click` for more reliable mouse and touch input.
- Version bumped to v2.8.1 (trilingual strings updated); cache `?v=19`.
- Verified: keyboard ArrowDown and the on-screen direction buttons both move the player (moves 1→2, timer running); switching between 繁體/简体 during play works; no script errors; HTTP 200.
- Diagnostics: temporarily injected `window.onerror` to print errors into the title and status bar; the screenshot exposed `ERR … @line 594`, which led to the fix. The instrumentation was removed afterward.

## v2.8 — 2026-12-13 (ice art refresh + Simplified/Traditional/English)

- Redesigned breakable ice and trap visuals, and added Simplified Chinese, Traditional Chinese and English. Trap mechanics were unchanged; only the art changed.
- Art:
  - Breakable ice blocks changed from "pale blue rounded square with a single crack" to faceted crystals: irregular cut corners, inner facets, bubbles and cold blue glow; at `hp=1` they gain a white forked core crack and a chipped corner, making "cracked / breakable next hit" obvious at a glance.
  - Traps changed from "dark pink square with three slashes" to ice-pit spikes: dark jagged pit mouth, ice-blue rim, three ice spikes, red danger pulse and a yellow warning triangle with "!".
- Multilingual: added an `I18N` dictionary (简体/繁體/English) and `t()` interpolation; language buttons in the header, choice saved to `localStorage['iceRunLang']`. Static copy, hints, rules, buttons, HUD, toasts, clear/pause/menu dialogs, level names and level tips are all trilingual. Switching language refreshes open dialogs immediately without resetting progress.
- Level data: `name` became `nameIdx`, `tip` became a trilingual object; `BEST_KEY` stayed `iceRunBest_v27` (best scores survive the art/language change).
- Verification: stubbed the whole `<script>` in Node with no errors; 100/100 levels solvable, portals mandatory, trilingual tips complete; browser-tested Simplified/Traditional/English switching (menu and mid-game), new art and HUD copy; HTTP 200; cache `?v=15`.
- Patch scripts: `drafts/patch28.py`, `drafts/patch28b.py` (idempotent).

## v2.7 — 2026-12-13 (cracked ice can't be hit in place)

- Changed the breakable-ice rule: after a crack, the player must slide away and come back before the second hit; repeated hits in place are ignored.
- Game logic: `G.lastCrack` records the last cracked block; hitting that same block in place shows "Slide away and come back first" and deals no damage. The lock clears only after the player actually slides to another tile, hits a trap or uses a portal.
- Solver: state gained `locked` (coordinates of the last cracked block); in-place hits are not enqueued. Ice HP semantics unchanged (0 untouched / 1 cracked / 2 shattered).
- Generator rebuilt: random wall layouts + BFS filtering; rejected levels where ice is not part of the solution (treating ice as empty keeps `par` unchanged) instead of the old "treat ice as a wall and require no solution" test. The isolated P→Q room for mandatory portals was kept. Slowest level: 177 ms.
- Verified: 100/100 levels solvable with ice required and portals mandatory; end-to-end solution sequences cleared 100/100 with **zero in-place ice hits**; par 6–26 (avg 11.5), 1–4 breakable blocks (avg 3.3).
- Browser-tested v2.7 first screen, menu, rules and level 100 rendering; no script errors; cache `?v=13`.
- `BEST_KEY` changed to `iceRunBest_v27`.

## v2.6 — 2026-12-13 (difficulty now layout-driven; move limit removed)

- Made difficulty layout-driven and removed the move limit.
- Removed: `maxMoves` field, move-limit loss condition, `failLevel()`, HUD "limit" display and limit wording in rules. Move count is now statistics only.
- Generator rebuilt (`drafts/gen.js`):
  - Solution paths use consecutive same-direction segments, with an ice block at every turn → solver verifies that treating ice blocks as walls makes the level unsolvable; 100/100 levels require breaking ice.
  - Traps are placed only on real slide landings from `collectLandings()`, so 100% are reachable (v2.5: only 37%); each level is rechecked for a solution that avoids traps.
  - Portals restored for real: from level 8 on, the lower-right corner is an isolated room containing the chest; disabling portal use makes the level unsolvable, so P→Q is mandatory. 93/100 levels have portals.
  - Traps changed from instant failure to a penalty: return to start + 5-second time penalty + score deduction, no game over.
- Verified (same solver in Node and browser): 100/100 levels solvable, ice mandatory, portals mandatory, solution sequences actually clear the levels; par 7–25 (avg 15.2), 1–8 ice blocks (avg 5.6), 1–10 traps (avg 7.4).
- `BEST_KEY` changed to `iceRunBest_v26`; browser-tested first screen, rules, start, movement and move counting; HTTP 200.
- Cache: if the preview still shows the old version, force refresh with `?v=12`.

## v2.5 — 2026-12-12 (patrol removed; route puzzles requiring ice-breaking)

- Removed patrol ice blocks and rebuilt the generator so solution path endpoints force breakable ice, increasing route-planning depth.
- Removed: patrolling ice blocks, wait turns, turn counter, related buttons and rule copy.
- Generator rebuilt:
  - The endpoints of solution path segments are forced to hold ice blocks that need two hits to shatter, scaling from 1 to 6 with level number.
  - Solver upgraded to track each block's HP (untouched / cracked / shattered) and compute the true shortest path.
  - Added a "mandatory" check: treating ice blocks as walls must make the level unsolvable.
  - Move limit stayed at `par+1`; ice pits and ice-block hints added to level info.
- Verified: 100/100 levels matched shortest step count and limit, 100/100 required ice-breaking; average par 18.5, average 4.3 blocks shattered; L30 `15/16`, L75 `25/26`.
- 800 random input trials: 0% clear rate on L1/L30/L75/L100.
- 7 interaction tests passed; browser-tested menu, rules and rendering.
- `BEST_KEY` changed to `iceRunBest_v25`.

## v2.4 — 2026-12-12 (patrolling ice blocks: route puzzle → timing puzzle)

- Added moving patrol ice blocks, expanding route puzzles into timing puzzles.
- New mechanics:
  - Red diamond patrol ice blocks move one tile back and forth each turn; a pale shadow shows the next tile.
  - Patrol blocks obstruct but don't kill; when blocked you wait a turn or reroute, avoiding unsolvable narrow corridors.
  - Added "wait one turn": Space or button, stay in place while patrols advance one tile, counts as 1 move.
  - HUD canvas shows the current turn; rules and hints updated.
- Generator: added time-dimension BFS (state includes position, key, turn phase) and accepted only patrol layouts that genuinely raise the shortest step count; move limit still `par+1`.
- Verified: 100/100 levels passed; patrols present in 94/100 (first 5 intentionally none); average 2.05 patrol blocks, average par 21.1; L100 rose from 22 to 25 steps.
- 8 interaction tests passed; browser-tested menu, level 100 rendering, patrol blocks and shadows.
- `BEST_KEY` changed to `iceRunBest_v24`.

## v2.3.1 — 2026-12-12

- Visible version `v2.3.1` added to the header so it's easy to tell you're not seeing a cached old page. Gameplay identical to v2.3.

## v2.3 — 2026-12-12 (one mistake only + instant-death traps)

- Tightened difficulty: v2.2 was too forgiving (early +8 moves, late +2); changed to allow only 1 mistake per run.
- Changes:
  - Every level's move limit unified to `par + 1` — only 1 mistake allowed in the whole run.
  - Traps changed from "back to start +3 seconds" to **instant failure**, no retry.
  - Failure dialog distinguishes "out of moves" from "hit a trap"; HUD turns red on the last move.
  - Best-score key changed to `iceRunBest_v23`.
- Verified: 100/100 levels had `maxMoves=par+1` (L1 7/8, L30 14/15, L50 19/20, L75 24/25, L100 22/23); 8 interaction tests passed; browser-tested menu showing "reference 7 steps · limit 8 steps", rule copy and HUD; HTTP 200.
- Cache: if the preview still shows the old version, force refresh with `?v=7`.

## v2.2 — 2026-12-12 (real difficulty: move limit + failure state)

- Added a failure state and move limits: v2.1 lengthened the shortest solution but still allowed unlimited trial and error.
- Added:
  - Per-level move limit: `maxMoves = par + max(2, 8-⌊n/15⌋)` — generous early, only +2 late.
  - Every arrow press (including hitting a wall or ice block) counts as 1 move; running out before opening the chest loses the level, with an "out of moves" dialog offering restart / previous level.
  - HUD gained "moves / limit", turning red within 2 moves; clear screen shows move count.
  - Opening the chest on the last allowed move still counts as a clear; traps and ice hits also cost a move.
  - Best-score key changed to `iceRunBest_v22`.
- Verified: 100/100 limits exceeded BFS shortest path (L30 14/20, L50 19/24, L75 24/27, L100 22/24); 8 interaction tests passed; browser-tested menu, move counting and the 15/15 loss dialog; HTTP 200.

## v2.1.1 — 2026-12-12

- Best-score key changed from `iceRunBest_v2` to `iceRunBest_v21` so v2.0 layout records don't leak into v2.1.

## v2.1 — 2026-12-12 (late-game difficulty fix: forced shortest path + guardrails)

- Problem (measured): v2.0 levels 10/90/100 had shortest solutions of only 1/5/6 moves — late-game shortcuts made difficulty flat.
- Generator changes:
  - Shortest-move floor by level: `min(4+⌊n×0.3⌋, 22)`; a candidate level is accepted only after BFS confirms it meets the floor.
  - Path segments raised to `min(7+⌊n/4⌋, 24)`; guardrails added along both sides of the solution path to block segment-skipping shortcuts.
  - Start/chest clearance no longer erases existing blocks; portals only placed when they don't shorten the solution.
  - Ice pits / ice blocks / walls allocated by level number: late-game averages 13.8 pits and 18.0 blocks (first 20 levels: 3.0 / 4.4).
  - Level info gained "reference N moves", visible on entry.
- Because layouts changed, the best-score key changed from `iceRunBest_v2` to `iceRunBest_v21` to avoid misleading old records.
- Verified: 100/100 levels met the measured shortest-move floor (first 20 average ~6–9 moves, 22-move cap reached after level 60); structure/solver checks all passed; 7 interaction tests passed; browser-tested level 100 load and render.
- Note: layouts changed with the generator, so v2.0 level codes / memorized move counts no longer apply.

## v2.0 — 2026-12-12 (gameplay rebuilt: sliding + key/chest + mechanisms)

- Rebuilt per the new spec: one keypress = keep sliding in that direction until an ice block or the boundary stops you.
- Goal changed to reaching the chest; levels (level ≥3 and `n%3!==1`) require picking up a key first.
- New elements:
  - Ice blocks: first hit cracks, second shatters; every hit stops you.
  - Traps: back to start, key dropped, +3 seconds on the clock.
  - Portals: P/Q pairs, instant transfer to the other end and stop.
- Levels: 100, deterministically generated by level number; higher levels mean more path segments, ice pits, ice blocks and key levels.
- Generation uses "path + endpoint block" construction with a built-in conservative solver verifying key→chest reachability; 100/100 passed.
- Controls: WASD/arrows (single trigger), on-screen D-pad, `[`/`]` level switch, number-box jump, `R` restart, `P` pause.
- Scoring: 1000 − time×18 − mistakes×70 + 100 for key clears; best scores saved as `iceRunBest_v2`.
- Verified: `drafts/validate_generator.js` passed structure and solver checks on all 100 levels; `drafts/test_logic.js` passed 7 interaction tests; browser-tested menu, sliding and level switching.

## v1.0 — 2026-12-12 (initial release, superseded by v2.0)

- Three fixed maps + free-sliding inertia physics + ice crystal collection + snowball dodging.
