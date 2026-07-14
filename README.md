# Rustling-Wilds

Rustling Wilds

A single-file, browser-based top-down action game. Explore a torchlit ruined castle room, hunt down a pack of wraiths, and take on a boss-sized flaming meteor — all rendered with hand-drawn pixel/vector sprites and a procedurally generated chiptune soundtrack, with zero external assets or dependencies.

Play here: 

[sombrxspins.github.io](sombrxspins.github.io)

Open the game in any modern browser. That's it — no build step, no server, no npm install. The whole game (rendering, audio, game logic) lives in one HTML file.

Controls

InputActionWASD / Arrow keysMoveMouseAimZShoot arrowQDash (brief invulnerability)Hold EChannel a heal (must stand still — cancels if you take a hit)EscPause / settings

Features


Explore room — fight through a pack of wraiths guarding the door to the boss arena. A pulsing beacon always points the way once you're ready.
Wraith AI — enemies chase with movement prediction, circle-strafe at mid-range, break into telegraphed lunge attacks, and fire ranged shadow bolts, while spacing themselves out to surround you instead of clumping.
Meteor boss fight — a multi-phase boss with a charge-dash attack, an orbiting-fragment attack that flings shards outward, and a warning-telegraphed impact shower you have to dodge.
Spirit / healing system — inspired by Hollow Knight's Soul mechanic. Landing hits fills a Spirit meter; once you have enough, hold E and stand still to channel a heal. Getting hit cancels the channel, so healing is a real risk/reward decision, not a free reset.
Procedural audio — background music and all sound effects are synthesized live via the Web Audio API (oscillators + noise bursts) — no audio files.
Custom pixel-text renderer — in-game UI text is hand-rasterized onto an offscreen canvas for a crisp pixel-font look.
Full menu flow — title screen, settings (music/SFX toggles), credits, pause overlay, win/lose screens with retry.


Tech


Vanilla JavaScript, HTML5 Canvas 2D, Web Audio API
No frameworks, no build tools, no external assets
Single self-contained .html file


Project structure

rustling_wilds.html   # everything: markup, styles, game logic, audio, rendering

Credits

Game by SombrxDev
