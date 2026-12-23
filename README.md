# Neon Vanguard — Tower Defense

A complete tower-defense game in **one self-contained HTML file** — no build step, no dependencies, no network calls. Dark neon aesthetic, synthesized audio, and a full meta-game (achievements, codex, leaderboard, endless mode).

![Gameplay](screenshots/gameplay.png)

## Play

Open `index.html` in any modern browser — it works straight from disk, offline. Or serve it:

```bash
python3 -m http.server 8080
# → http://localhost:8080
```

## Features

- **7 towers** — Gunner, Cannon (splash), Frost (slow), Laser (beam), Tesla (chain lightning), Venom (armor-piercing poison DoT), Echo (damage/rate-of-fire aura) — each with 3 upgrade levels, sell-back, and per-tower targeting modes (first / last / strongest / closest)
- **9 hostile types** — grunts, runners, armored tanks, splitters, healers, phasers (briefly invulnerable), bosses every 5th wave — plus shielded and elite variants
- **5 maps**, 3 difficulties (Recruit / Operator / Commander), challenge modifiers (NO EMP, IRONMAN)
- **EMP overload** ability, kill-combo bounty multiplier, wave-end interest economy
- **Victory at wave 20**, then endless mode with milestone banners
- **13 achievements** with toast popups and a persistent codex (towers / hostiles / achievements)
- **Stats & history** — damage-by-tower breakdown, top-tower card, local top-5 run leaderboard, best-wave record
- **Pause menu** with live run stats, settings (SFX volume, music, screen shake, floating text), fullscreen
- **Ambient synthwave music** and all SFX generated live with WebAudio — zero audio assets
- Starfield parallax, enemy motion trails, hit flashes, build animations, screen shake, particles

## Controls

| Input | Action |
|---|---|
| `1`–`7` | Select tower |
| Click | Build / select tower |
| `T` | Cycle targeting mode (selected tower) |
| `SPACE` | Launch next wave early (bonus credits) |
| `Q` | EMP overload |
| `F` | Game speed 1× / 2× / 3× |
| `P` | Pause (opens pause menu) |
| `M` | Mute |
| `ESC` / right-click | Cancel selection |

## Notes

- Current build: **v1.21**
- Single file (~97 KB), tested in Chromium-based browsers and Safari
- Progress (best run, achievements, settings) is stored in `localStorage`