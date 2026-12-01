# FroAnimator

[![FroAnimator promo video](media/poster.png)](media/froanimator-promo.mp4)

[Watch the 50-second promo](media/froanimator-promo.mp4)

**Status: In development — not yet released**

Planned price: $4.99 on the Creator Store

FroAnimator is a Roblox Studio plugin for keyframe animation of Motor6D rigs. The goal is a fast, affordable animation workflow inside Studio, for learners and pros: editable F-curves, in-betweening tools, layers, a pose library, IK, procedural motion, animated items such as swords, and animation events that drive VFX.

- **Rigs:** R15 and R6 are first-class. Custom Motor6D rigs can be keyed and exported and can use every generic tool, but IK, mirroring, retargeting and the procedural presets are not tuned for them.
- **Planned distribution:** Roblox Creator Store.

This repository is a preview. It contains documentation only.

## Built so far

- In-between slider plus push/relax
- Euler filter and curve cleanup
- Pose library and mirror
- Cycles and noise
- Safe saving of large clips plus crash recovery of the rest pose
- Rolling backups with a Recover list
- Unkeyed-pose guard with auto-key
- Click-to-pick parts and multi-select
- Attaching items to a limb
- Two-bone IK on R15 (R6 aim only)
- Grey stage with a stud grid
- Rig sanity check
- Publish checklist
- Rebindable shortcuts with Studio conflict warnings
- English and Turkish UI
- Editable curve editor: six tangent modes, box select, zoom/pan, exact export

## Roadmap

Everything below is planned. Nothing has shipped yet. P0 is in progress.

### P0 — Foundation (in progress)
- [ ] Split the plugin into modules, with a build step
- [ ] Test harness that runs inside Studio
- [ ] Project format v2, with migration of existing projects
- [ ] Behaviour parity with the current version (no regressions)
- [ ] Modern Studio APIs
- [ ] Unique joint ids (for example, a tool `Handle` next to an accessory `Handle`)
- [ ] Localization infrastructure and a language picker

### P1 — Core animation tools
- [x] Editable graph editor with tangent handles, zoom and pan
- [ ] Euler rotation mode and Euler filter
- [x] Tween Machine slider
- [ ] Push, Relax and a spacing in-betweener
- [ ] Dope sheet upgrades: box select, key copy/paste, duplicate, retime, stagger, ripple insert/delete, timeline zoom
- [x] Pose library and mirror
- [ ] Animation layers (additive and override, with weight, mute and solo)
- [ ] Curve operations: smooth, simplify, bake, clean
- [x] Cycles and noise modifiers
- [ ] Onion skin and motion path
- [ ] Two-bone IK and FK/IK snap
- [ ] Smart export with fewer keyframes, and better import fidelity
- [ ] Storage for large projects
- [ ] Shortcut help

### P2 — Melee items, markers and VFX in the timeline
- [ ] Item rigging (tool grip to Motor6D)
- [ ] Runtime grip helper script
- [ ] Automatic melee animation presets (one-handed, two-handed, dual wield, shield)
- [ ] Marker lane, exported as KeyframeMarkers
- [ ] VFX bindings on markers: Emit, Trail on/off, Shake, Hit, Sound
- [ ] Edit-mode preview of bound effects
- [ ] Generated runtime FX module
- [ ] Automatic weapon trail
- [ ] Item-type preset system

### P2b — Ranged items
- [ ] Guns (pistol, rifle): aim pose, hip idle, fire with recoil, reload poses
- [ ] Bow: draw, hold, release

### P3 — Auto VFX tab
- [ ] Input from an asset id or a selected texture
- [ ] Pixel reading, with a manual fallback
- [ ] Spritesheet grid, frame count and background detection
- [ ] Preset recipes: slash, impact, sparks, fire, smoke, aura, explosion
- [ ] Keyword-based preset choice (English and Turkish)
- [ ] Apply to a part and link to the animation
- [ ] Flipbook validation

### P4 — Procedural and physics
- [ ] Spring overlap bake
- [ ] Foot locking
- [ ] Procedural walk and run cycles
- [ ] LookAt constraint
- [ ] Ballistic jump check and fix
- [ ] Retarget between R6 and R15

### P5 — Optional AI
- [ ] Provider client (local Ollama or a cloud provider with your own key), with cancel and timeout
- [ ] AI tab: provider settings and connection test
- [ ] Key security and data minimisation: the key is stored only locally, masked, and never in the place or exports
- [ ] AI Auto VFX
- [ ] AI pose from text
- [ ] AI intent to generator parameters

### P6 — Novel features
- [ ] Arc checker
- [ ] Silhouette checker
- [ ] Weight-feel slider
- [ ] Exaggerate against a smoothed version of the clip
- [ ] Pose diff
- [ ] Gameplay-sync preview
- [ ] Contact-aware auto tangents
- [ ] Beat markers
- [ ] Dual export for R6 and R15

### P7 — Store readiness
- [ ] Full translations
- [ ] Licence check of bundled assets
- [ ] Store page
- [ ] Claims audit

### Backlog (not planned for a phase yet)
NLA strips, root motion, property tracks, face animation and Open Cloud publishing.

## Novel features

These are planned features that the project considers new ideas for a Roblox animation plugin:

1. Spritesheet auto-detect in Auto VFX: grid, frame count and background are read from the pixels (P3).
2. Weapon trail timed from blade-tip speed, with TrailOn/TrailOff markers (P2).
3. Automatic sword combos, with a Hit marker at peak blade speed (P2).
4. Edit-mode VFX preview driven by animation markers, plus a generated runtime FX module (P2).
5. Arc checker that flags zigzags and broken arcs on motion paths (P6).
6. Silhouette checker from the current camera (P6).
7. Weight-feel slider: light-to-heavy timing in one control (P6).
8. Exaggerate the whole clip against its own smoothed version (P6).
9. Contact-aware auto tangents on foot contacts and Hit frames (P6).
10. Gameplay-sync preview with a foot-slide meter at a real WalkSpeed (P6).
11. Pose diff between two frames (P6).
12. Text intent to generator parameters through a small language model (local or the user's own provider), with an offline keyword fallback (P5).

## Languages (planned)

11 languages are planned: English (default), Turkish, Spanish, Portuguese (Brazil), French, German, Russian, Indonesian, Japanese, Korean and Chinese (Simplified).

English and Turkish are planned as complete from P0. The other languages are planned for P7. Machine translations will be marked as such in the language picker until a reviewer checks them.

## AI is optional

- FroAnimator is planned to work fully without AI. Every AI feature has a non-AI path, for example keyword matching.
- AI is off by default.
- Planned AI back ends: a local [Ollama](https://ollama.com) model on your own computer, or your own API key.
- The AI only suggests small, structured settings. It does not generate whole animations.

## Honest limits

- No automatic upload. You export a KeyframeSequence, then use "Save to Roblox" in the Explorer yourself.
- Test ids (`rbxtemp://`) work only in the current Studio session.
- Property tracks (camera, colours, transparency) are not exported. Only marker-driven events are exported.
- No telemetry. No cloud services unless you turn on AI with a cloud provider and your own key.

## Screenshots

Screenshots will be added once the first build is ready.

## Credits

Promo video: music "Little Tricks" by GreenRocketAudio and sound effects from Pixabay, used under the Pixabay Content License.

## Source code

FroAnimator is closed source. This repository is a preview only and contains no source code. See [LICENSE](LICENSE).

---

## Türkçe özet

**Durum: Geliştirme aşamasında — henüz yayınlanmadı**

FroAnimator, Roblox Studio için Motor6D rig'lerinde anahtar kare animasyonu yapan bir eklentidir. Hedef, Studio içinde öğrenenler ve profesyoneller için hızlı ve uygun fiyatlı bir animasyon iş akışıdır: düzenlenebilir eğriler, ara kare araçları, katmanlar, poz kütüphanesi, IK, prosedürel hareket, kılıç gibi eşyaların animasyonu ve VFX tetikleyen animasyon işaretleri.

- R15 ve R6 tam destekli olacak. Özel rig'ler temel araçlarla çalışacak.
- 11 dil planlanıyor. İngilizce varsayılan, Türkçe ilk aşamadan itibaren tam.
- Yapay zekâ isteğe bağlı ve varsayılan olarak kapalı: yerel Ollama ya da kendi API anahtarınız. Eklenti yapay zekâ olmadan da tam çalışacak şekilde planlanıyor.
- Planlanan dağıtım: Roblox Creator Store.
- Kaynak kodu kapalıdır. Bu depo yalnızca bir önizlemedir ve yalnızca belgeler içerir.
