# Ice Field Quest

English (current) · [简体中文](README.md) · 繁體可見遊戲內切換

A sliding ice-puzzle game with 100 randomly generated levels. Single-file HTML, zero dependencies, no build step — just open `index.html` in a browser.

## Screenshots

### English

![Ice Field Quest English version](screenshots/en.png)

### 简体中文

![Ice Field Quest Simplified Chinese](screenshots/zh-CN.png)

### 繁體中文

![Ice Field Quest Traditional Chinese](screenshots/zh-TW.png)

## How to Play

- **Sliding**: press an arrow key and the character slides until it hits an ice wall or the boundary. Each press counts as 1 move — **there is no move limit**.
- **Breakable ice**: hitting ice requires a run-up — start at least one empty tile away (slide ≥2 tiles); pushing from right next to it does nothing. The first hit cracks it; slide away and come back for the second hit to shatter it. Hitting the same ice twice in place is ignored.
- **Chest**: reach the chest to clear the level; some levels require a key first.
- **Traps**: send you back to the start, add a 5-second penalty and deduct points — not a game over, but you must replan.
- **Portals**: come in pairs, teleporting and stopping you instantly. In later levels the chest is walled off, so portals are the only way in.

Difficulty comes from the placement of ice, traps and portals — not from a move limit.

## Controls

| Action | Key |
|---|---|
| Slide up/down/left/right | Arrow keys or `W` `A` `S` `D` |
| Restart level | `R` |
| Pause / resume | `P` |
| Previous / next level | `[` / `]` |
| Touch / mouse | On-screen direction buttons |

Switch between **简体 / 繁體 / English** in the header; the choice is remembered. Levels are selectable and scores are saved per level in the browser.

## Running

Open `index.html` in a browser, or serve this directory with any static web server:

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

No `package.json`, no build step, no external asset requests.

## Project layout

```text
.
├── index.html          # game source (single file: HTML + CSS + JS + Canvas)
├── dist/index.html     # release copy; keep identical to root index.html
├── drafts/             # placeholder for scratch scripts (currently empty)
├── screenshots/        # three-language screenshots (zh-CN / zh-TW / en)
├── CHANGELOG.md        # Simplified Chinese changelog
├── CHANGELOG_EN.md     # English changelog
├── README.md           # Simplified Chinese readme
└── README_EN.md        # English readme
```

## Code map

`index.html` is organized into searchable blocks:

| Block / function | Search key | Responsibility |
|---|---|---|
| Level generation & solving | `LEVELS_START` | `LEVEL_COUNT=100`, `mulberry32()`, `buildGrid()`, `solve()`, `makeLevel()` |
| i18n | `const I18N` | 简体 / 繁體 / English strings with `{1}` interpolation; choice saved to `localStorage['iceRunLang']` |
| Input & movement | `function slide` | `slide()` / `advance()` / `arrive()`: sliding, ice hits, traps, portals, chest checks |
| Rendering | `function render` | Canvas frame drawing; animation time is `now` so it doesn't shadow global `t()` |
| Score storage | `BEST_KEY` | `iceRunBest_v27`; bump this when layout or rules change |

Map characters: `S` start, `C` chest, `K` key, `B` breakable ice, `~` trap, `P/Q` portal pair, `#` wall, `.` floor.

## Level generation checks

- `makeLevel(n)` is deterministic via `mulberry32(n*7919+20261212)`; all 100 levels are reproducible.
- `solve()` is a BFS whose state tracks position, key, ice HP and `locked` (the last cracked block). `locked` prevents hitting the same block twice in place. Ice hits also check the Manhattan distance from the slide origin (`slideStart` / BFS state origin) to the block; a distance under 2 counts as insufficient run-up and deals no damage.
- A candidate level is accepted only when all of these hold:
  - BFS finds a solution with reference `par >= 4`;
  - replacing ice with empty floor does not shorten the solution → ice must be part of the solution;
  - from level 8 on the chest sits in an isolated room, and disabling portals makes the level unsolvable → P→Q is mandatory;
  - traps are placed near real slide landings and a trap-free solution still exists;
  - some levels from level 3 on require a key first (`n>=3 && n%3!==1`).
- There is no move limit; `par` is reference data only, never a fail condition.

## Development checks

Extract the level block and run all 100 levels in Node:

```bash
node - <<'NODE'
const fs=require('fs');
const html=fs.readFileSync('index.html','utf8');
const block=html.match(/\/\*LEVELS_START\*\/([\s\S]*?)\/\*LEVELS_END\*\//)[1];
const api=new Function(block+';return {LEVEL_COUNT,makeLevel,solve};')();
let ok=0;
for(let n=1;n<=api.LEVEL_COUNT;n++){
  const lv=api.makeLevel(n);
  const r=api.solve(lv.map.map(s=>s.split('')),lv.needKey);
  if(r && r.d===lv.par) ok++;
}
console.log(`${ok}/${api.LEVEL_COUNT} levels solvable`);
NODE
```

Expected output: `100/100 levels solvable`.

After changing `index.html`:

1. copy it to `dist/index.html` (both SHA-256 hashes should match);
2. record the change in both `CHANGELOG.md` and `CHANGELOG_EN.md`;
3. if layout or rules changed, bump `BEST_KEY` and the visible version, then update the `?v=` cache parameter.

## Adding a language

- `LANGS` and `I18N` define the available languages; `t(key, ...args)` replaces `{1}`, `{2}`, etc.
- To add one, update `LANGS`, `I18N`, each level's `tip` object, the `levelName()` / `levelTip()` mapping and the header button labels.
- The choice is stored in `localStorage['iceRunLang']`; switching language does not reset the current level.

## Version

Current version v2.8.3. Full changelog: [简体中文](CHANGELOG.md) · [English](CHANGELOG_EN.md).
