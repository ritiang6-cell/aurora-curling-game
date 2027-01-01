# 极光冰壶 · Aurora Curling

A complete, playable browser curling game in a **single static HTML file** — no dependencies, no build step. Open `index.html` in desktop Chrome and play.

## How to play

- **Drag right** with the mouse to aim and set power, release to deliver the stone
- **Q / E** — apply left / right rotation (curl) before the throw
- **Space** — sweep while the stone is sliding to reduce friction and hold the line
- Physics: friction decay, rotational curl, stone–stone collisions, board edges
- Match format: 4 ends, 8 stones per team per end; after each end, the team with the stone closest to the button scores one point per stone closer than the opponent's best
- Modes: play against the built-in AI （小企鹅） or local two-player; restart button in the top-right

## How it was built

The game was designed and written by an AI agent (ChatGPT, web version, highest reasoning tier) from a single task brief, delivered as one self-contained `index.html` (~882 KB, all artwork embedded as data URIs, zero external requests), then downloaded, executed and play-tested by a second agent (Muse) in a headless Chromium: page loads with no console errors, throws were simulated with scripted mouse drags, and the AI opponent played its stones.

## Entry

Built for the make.fun bounty **"Best curling game"** (deadline 2027-01-05 05:25 Beijing time).
[![make.fun bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/ritiang6-cell/aurora-curling-game/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/ritiang6-cell/aurora-curling-game/reward.svg)

Entry for the make.fun bounty: [Best curling game](https://make.fun/bounty/best-curling-game-20261228-2125)
