# Quest VR Games

Original, family-friendly browser VR games for the Meta Quest 2. Each game is one self-contained HTML file
using WebXR and plain WebGL, so it runs in Meta Quest Browser with no install and works offline once cached.

| File | Game | Status |
|---|---|---|
| `index.html` | Launcher | New (the old ChatGPT-hosted launcher's source wasn't recoverable) |
| `chop-shop.html` | Chop Shop VR, rhythm food-chopping | Recovered from OneDrive `Chop_Shop_VR.html` |
| `australind.html` | Australind Adventures VR, creature care on the estuary | New VR version of the iPad game (iPad build stays in `australind-adventures`) |
| `duel.html` | Sword Trial VR | Rebuilt from scratch (12 levels, 10 swords, red hit flash, no blood) |
| `race.html` | Coastline Circuit cockpit racer | **Not recovered** |

## Recovering the missing games

`duel.html` and `race.html` only exist inside the ChatGPT conversation "Accessing URLs on Quest 2" and on the
ChatGPT-hosted launcher, which sits behind a ChatGPT login. Download the newest copy of each from that chat into
OneDrive `Documents/ChatGPT/Quest 2 VR games`, and they can be added here.

## Running it on the Quest

WebXR only starts on a secure page (HTTPS, or `localhost` on the headset). A plain `http://192.168.x.x`
address is why **Enter VR** shows greyed out. Hosting options (GitHub Pages, Cloudflare Pages) are not set up yet.

Local desktop test: `python3 -m http.server 8000` in this folder, then open `http://localhost:8000/`.

## Rendering quality

See `docs/rendering.md` for the settings that control sharpness on the headset.
