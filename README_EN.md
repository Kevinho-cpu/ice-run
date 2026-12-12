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
- **Breakable ice**: the first hit cracks it; slide away and come back for the second hit to shatter it. Hitting the same ice twice in place is ignored.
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

Open `index.html` in a browser, or serve this directory with any static web server.

## Version

Current version v2.8.1. Full changelog: [简体中文](CHANGELOG.md) · [English](CHANGELOG_EN.md).
