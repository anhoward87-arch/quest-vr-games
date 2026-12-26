# Rendering sharpness on Quest 2

Why the games looked soft, and what each page now does.

| Setting | Old Chop Shop | Now |
|---|---|---|
| `framebufferScaleFactor` | 0.9 (below the headset's recommended resolution) | 1.2, capped at `XRWebGLLayer.getNativeFramebufferScaleFactor()` |
| Antialiasing on the XR layer | default | `antialias: true` |
| Fixed foveation | not set | `layer.fixedFoveation = 0.5` (keeps the centre sharp, saves GPU at the edges) |
| Fragment precision | `mediump` | `highp` |
| Fruit mesh detail | 8 x 12 segments | 12 x 18 segments |
| Distance fog | none | soft fog so far edges don't shimmer |
| Flat-screen pixel ratio cap | 1.5 | 2 |

Australind Adventures VR uses the same settings and steps down once to scale 1.0 with full foveation
if about a quarter of frames are missed over 3 seconds.

If a game stutters on the headset, lower the 1.2 to 1.1 first.

Twill and the Tumbledown Town starts at the same settings and adds a sun shadow map that is drawn once per world
(2048 x 2048), plus a fine surface grain. If about a quarter of frames are missed over 3 seconds it steps down to
scale 1.0 with full foveation, and if that isn't enough it switches off the soft shadows and grain.

None of this has been checked on a real Quest 2 yet.
