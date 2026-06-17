# 🎵 My Singing Monsters (web clone)

A browser-based tribute to *My Singing Monsters* — collect elemental monsters, place them on islands, and they sing together to build a song. Everything is in a **single self-contained HTML file** with **no assets and no dependencies**: all sound is synthesized live with the Web Audio API and all monsters are drawn with CSS.

## ▶ Play

Just open [`my-singing-monsters.html`](my-singing-monsters.html) in any modern browser (Chrome, Edge, Firefox, Safari). Click **Start Singing** — audio needs one click before it can play.

## How to play

- **Buy** monsters from the shop, then tap a glowing spot to place them on the island.
- Each monster sings its own looping part; together they make a song. Tap a monster to **mute** it.
- **Breed** two monsters to combine their elements into rarer creatures.
- Earn coins over time to **unlock more islands** and grow your band.
- Complete **quests** for coin rewards.

## Features

- **5 elements** — Plant 🌱, Cold ❄️, Water 💧, Air 💨, Earth ⛰️
- **25 monsters** — 5 single-element, 10 dual-element, and 10 triple-element creatures, each with its own synth voice
- **Breeding** — combine two monsters' elements to discover 2- and 3-element monsters
- **8 islands** — Natural islands host every element; special islands exclude their opposite element. Unlock each with coins.
- **Quests** with coin rewards
- **Auto-save** to `localStorage`

## Tech

- Single HTML file, vanilla JavaScript
- Web Audio API for all instruments (oscillators, envelopes, filters, noise percussion) synced by a lookahead scheduler
- All artwork is pure CSS

## License

MIT — do whatever you like. Not affiliated with Big Blue Bubble or the official *My Singing Monsters*.
