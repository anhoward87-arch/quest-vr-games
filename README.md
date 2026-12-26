# Quest VR Games

Original, family-friendly browser VR games for the Meta Quest 2. Each game is one self-contained HTML file
using WebXR and plain WebGL, so it runs in Meta Quest Browser with no install and works offline once cached.

| File | Game | Status |
|---|---|---|
| `index.html` | Launcher | New (the old ChatGPT-hosted launcher's source wasn't recoverable) |
| `chop-shop.html` | Chop Shop VR, rhythm food-chopping | Recovered from the original build |
| `australind.html` | Australind Adventures VR, creature care on the estuary | New VR version of the iPad game (iPad build stays in `australind-adventures`) |
| `duel.html` | Sword Trial VR | Rebuilt from scratch (12 levels, 10 swords, red hit flash, no blood) |
| `race.html` | Coastline Circuit cockpit racer | Rebuilt from scratch (two-hand wheel, power-ups, 5 rivals, time trial) |
| `twill.html` | Twill and the Tumbledown Town, creature-trick adventure | New original game (hub, 4 worlds, 5 tricks, 4 bosses, 24 mice, 12 keepsakes; no violence) |

## Old ChatGPT versions

The earlier Sword Trial and racing builds were never recovered; both were rebuilt from scratch in Dec 2026.

## Running it on the Quest

WebXR only starts on a secure page (HTTPS, or `localhost` on the headset). A plain `http://192.168.x.x`
address is why **Enter VR** shows greyed out. It is hosted with GitHub Pages from the `main` branch.

Local desktop test: `python3 -m http.server 8000` in this folder, then open `http://localhost:8000/`.

## Rendering quality

See `docs/rendering.md` for the settings that control sharpness on the headset.
