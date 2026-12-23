# THE GOAT ASCENT — first playable web build

Built 2026-12-22 from Favour's GDD v1.0 + her direction: Scene 7 startup
video with Skip, Shadow Fight-style menu, then gameplay continuing exactly
where Scene 7 ended (goat on cracked platform, gold flag behind-left,
route of separated stones ahead).

## Run it
Serve this folder over HTTP (video + modules need a server, not file://):

    cd ~/workspace/the-goat-ascent/game
    python3 -m http.server 8000
    # open http://localhost:8000

Any static host works (GitHub Pages, Vercel, Netlify). Total size ~2.3MB
excluding preview screenshots.

## Flow
Open -> Scene 7 intro video plays AUTOMATICALLY (SKIP always visible).
Browsers block autoplay with sound, so if unmuted autoplay is refused the
video autoplays muted with a small "TAP FOR SOUND" chip; first tap unmutes
(it never skips). Then main menu (START GAME / GOAT SHOP / LEADERBOARD /
SETTINGS) -> gameplay.

Landscape-first on mobile and laptop: UI scales with the viewport
(clamp/vmin) across laptop sizes and mobile landscape; portrait phones
get a "Rotate your device" overlay with gameplay auto-paused behind it,
and Start tries fullscreen + landscape orientation lock on touch devices
where the browser supports it.

Music: the main menu has an original composed theme,
assets/menu-music.mp3 (36s seamless loop, heroic sunrise mountain mood:
warm pads, plucked melody, horn line, soft bass and gentle percussion,
-16.5 LUFS, 564KB). It starts when the menu appears after the intro
ends or is skipped (never over the narration; if the intro played muted
with no tap, a TAP FOR MUSIC chip appears and the first tap starts it),
loops seamlessly, crossfades into the separate faster generated
gameplay loop on Start, and returns on menu/game over. Both respect the
Settings music volume slider (0 = mute); menu music pauses when the tab
is hidden and resumes on return.

## Swapping in the full narrated startup video
When Meecoin_Game.mp4 is added (e.g. via GitHub), change ONE line at the
top of the script in index.html:

    const INTRO_VIDEO_SRC = 'assets/intro-scene7.mp4';

Point it at the new file. Nothing else changes.

## Controls
- The goat ALWAYS faces front (up the mountain, back to camera). Jump
  direction never turns him, so every command is always available
  relative to front after every landing. (Fixed 2026-12-22: he used to
  stay facing left after a left jump and get stuck.)
- Hold-to-charge jump distance (Favour, 2026-12-22): TAP a command =
  SHORT jump (1 step); HOLD it (~0.32s+) = LONG jump (2 steps, skips a
  stone). Release to jump. While holding, the goat crouches, a charge
  meter fills, and a preview ring shows the landing stone: gold = safe
  stone, red in empty air = NO stone there. A long jump with no stone at
  the charged distance still commits and the goat falls (game over).
  A short tap toward no stone only stumbles.
  - LEFT / RIGHT: 1 lane vs 2 lanes on the next row. Example: on the left
    lane with a stone in the middle and a coin on the right, long-press
    RIGHT to skip the middle stone and land on the coin. Long LEFT/RIGHT
    from the centre lane overshoots the 3-lane route and falls.
  - MIDDLE: 1 row forward vs 2 rows, same lane.
  - UP / DOWN: nearest higher/lower stone vs a farther higher/lower
    stone beyond it.
- Desktop: hold/release Arrow keys / WASD = left / right / up (higher) /
  down (lower); SPACE, Enter or M = middle (forward); Esc = pause
  (pause/portrait overlay cancels any charge).
- Mobile: hold/release the on-screen direction pad; tap screen = middle
  short, long-press screen = middle long; swipe = short jump that way.
- Gold rings mark stones you can jump to with a short tap.

## Gameplay in this slice
- 3-lane procedural platform graph, endless generation + recycling/pooling.
- Real jump arcs (crouch, air pose, landing squash), never teleporting.
- Stones crack and collapse after you leave them; standing too long on
  one stone also cracks it. Falling = game over.
- 2 hearts (max 3), shield pickup blocks one hit, coins, heart pickups.
- Hazards: spike stones and telegraphed falling boulders.
- HUD: score, distance, hearts, coins, pause. Game over: score, distance,
  coins, personal best, Play Again / Shop / Menu.
- Shop: 6 cosmetic goats (Classic, Super, Royal, Space, Ninja, Football)
  bought with coins, equipped look applies in game. Local leaderboard of
  best runs. Settings: music/SFX volume, graphics quality, replay intro.
- All sound is generated with WebAudio (no audio assets). Coins, best,
  runs, costumes and settings persist in localStorage.
- No wallet needed to play; coins are in-game currency only.

## Honest limitations / deviations
- Three.js r160 is vendored locally in assets/ instead of loaded from a
  CDN, so the game runs offline and from GitHub Pages with no external
  dependency. (Deviation flagged per Favour's authority rule.)
- The gameplay goat is built from primitives approximating the locked
  design (golden horns, goggles, jacket, M backpack, cargo pants,
  sneakers). It will not match the cinematic model until a rigged .glb
  is supplied/built.
- Leaderboard is local-only; global Mee leaderboard needs Mee specs/API.
- One environment (summit above clouds) in this slice; snow/volcanic/
  night environments, achievements screen and keyboard remapping are
  later phases per the GDD build order.
- Deployed with Favour's approval to https://the-goat-ascent.vercel.app
  (Vercel project `the-goat-ascent`). GitHub backup still to come.
- TODO next art pass (Favour, 2026-12-22): correct the art to match the
  cinematic video look — realistic stylized rock platforms, clouds,
  lighting and goat quality. Landscape/autoplay/music came first.

## Art pass (2026-12-22, Favour: "give it a good art... more animated")
- Goat rebuilt to the character sheet: chibi proportions, huge segmented
  golden horns, goggles with strap/buckle, ears with pink inner, goatee,
  black/white/gold jacket with piping/pockets/straps, hero M backpack
  (canvas-textured back panel, rolled mat with spiral caps, side pockets),
  fingerless gloves with fingers, cargo pants with gold piping, chunky
  white/black/gold sneakers, fluffy tail. Shop costume colours still apply.
- Animation: breathing/weight-shift idle with ear twitches, tail wag,
  head look-arounds and backpack lag; charge crouch with arm swing-back
  and full-charge tremble; jump stretch, arm reach, leg scissor/kick;
  landing squash with dust/grit particles, camera dip; stumble windmill;
  fall flail; coin/heart/shield sparkle bursts; platform crack growth +
  collapse debris; boulder impact dust; ambient dust motes; drifting
  cloud sea; waving flag; swaying trees/grass; scrolling waterfalls;
  subtle FOV kick on long jumps. Movement timing she liked is unchanged.
- Environment: procedural canvas textures (rock strata, stone-slab tops
  with moss edges, fur, backpack, coin M face), irregular displaced rock
  slabs, layered textured mountain ranges with snow caps, floating
  islands, warm two-layer cloud sea, sun glow, ACES tone mapping, soft
  shadows, CSS vignette. No external assets; Three.js vendored.
- Performance: shared geometries/materials/textures, pooled particles
  (700 cap, quality-scaled), capped pixel ratio, 1024 shadow map.
  Headless SwiftShader (software rendering) runs ~1-2 fps even on the
  pre-art build, so frame rate there is not representative; draw calls
  ~1.3-1.5k in the opening view. Real-device check still recommended.
- Remaining gap vs cinematic: primitive-built goat/environment, not a
  rigged .glb model. That is the next quality jump if Favour wants it.

## Final narrated startup video (2026-12-22)
- Favour's final film Meecoin_Game.mp4 downloaded from her Google Drive
  (113,250,573 bytes, 1920x1080, 30fps, 63.8s, AAC narration, -17.2 LUFS).
  Master kept at ~/workspace/the-goat-ascent/final-video/Meecoin_Game.mp4.
- Web encodes: intro-final-720.mp4 (1280x720, 18.6MB, in game/assets as
  intro-final.mp4 for Vercel) and intro-final-480.mp4 (854x480, 8.8MB,
  in pages-mirror-v2/assets as intro-final.mp4 for GitHub Pages/mobile).
  Both H.264+AAC, faststart, full duration + narration.
- The film ends exactly on the Scene 7 final frame (verified visually),
  which is also the menu background: on end/skip the video crossfades
  ~600ms into the menu. Menu music starts only after the intro ends or
  is skipped, so it never clashes with narration. Settings > Replay
  Intro plays the final film. Old assets/intro-scene7.mp4 kept as
  unreferenced fallback.
- Live: https://the-goat-ascent.vercel.app (720p). GitHub mirror v2
  package ready at ~/workspace/the-goat-ascent/pages-mirror-v2/
  (index.html + assets/intro-final.mp4 480p + menu-bg.jpg +
  three.min.js + README, no base64 hack) for browser upload to
  EmcyZany/the-goat-ascent, then https://emcyzany.github.io/the-goat-ascent/

## Auto-landscape + perfect-fit intro (2026-12-22, Favour)
"Can we make the game to auto switch to landscape?" + perfect fit for
Tecno Spark 10 Pro (1080x2460, 20.5:9) / Spark 2 (720x1440, 18:9),
smaller video for phone loading. Three layers:
1. Real orientation lock: first tap-for-sound / Skip / Start on touch
   devices requests fullscreen + screen.orientation.lock('landscape')
   where supported (Android Chrome). Once per session, silent failure,
   laptops never forced fullscreen.
2. PWA manifest (manifest.webmanifest, orientation landscape, display
   fullscreen, 192/512 icons from menu art): Add to Home Screen opens
   fullscreen landscape.
3. Auto-rotate fallback: portrait touch device -> whole #stage
   CSS-rotated 90deg, game displays landscape filling the screen,
   playable sideways; swipe axes remapped to stage axes; turning the
   phone to real landscape removes the transform seamlessly. Portrait
   no longer auto-pauses (visibility-hidden still pauses). This covers
   iOS Safari, which has no web orientation lock/fullscreen for pages.
Intro fit: 16:9 film object-fit contain = fully visible, never cropped
or stretched, centred with blurred/darkened menu-art backdrop filling
ultrawide side bars; SKIP / TAP FOR SOUND / HUD / touch pad respect
safe-area insets (notch/punch-hole).
Smaller encodes (faststart, narration loudness ~-17.3 LUFS unchanged):
720p 18.6MB -> 11.6MB (Vercel), 480p 8.8MB -> 6.6MB (GitHub/phone).

## Difficulty progression (2026-12-22, Favour)
"We should make it tougher as players play it. From easy to medium to
hard." Implemented Easy -> Medium -> Hard -> Extreme (final tier per
GDD), by rows climbed (distance = row x 4.3m), with parameters
interpolating smoothly between anchor rows 0/25/60/110/170 so it ramps
gradually inside each tier, not a sudden spike:

| Tier | Rows | Distance | Score | Coins |
|---|---|---|---|---|
| EASY | 0-24 | 0-103 m | x1 | 1 |
| MEDIUM | 25-59 | 108-254 m | x1.5 | 1 |
| HARD | 60-109 | 258-469 m | x2 | 2 |
| EXTREME | 110+ | 473 m+ | x3 | 2 |

What toughens (Easy start -> Extreme max at row 170): side stones
80% -> 42% (fewer choices), spikes on side stones 3% -> 32% (clusters
in Hard/Extreme), cracked stones 3% -> 42%, sinking 0% -> 26% and
moving 0% -> 22% (both introduced at Medium; blue down-cone = sinking,
gold side-cones = moving, goat rides them), stand-before-collapse
8.5s -> 3.4s (cracked x0.58, sinking x0.72, moving x0.85, min 2.0s),
left-behind collapse delay 0.95s -> 0.50s, boulders none on Easy then
every ~12s -> ~6s with warning 1.15s -> 0.88s and faster fall, hearts
6% -> 1.5%, shields 5% -> 2.5%, coins 34% -> 20% but worth 2 from
Hard and sometimes sitting on spike stones (risk = reward), height
variation and guaranteed-lane changes increase, gameplay music
intensity 0.15 -> 1.0 with extra layers in Hard/Extreme, and the
sky/fog/sun mood darkens from golden morning to stormy dusk.
Feedback: colour-coded HUD tier chip with score multiplier, big
banner + sound cue + vibration on tier-up ("MEDIUM - The mountain
fights back!", "HARD - Hold on, little goat!", "EXTREME - Only
legends climb here!"), game-over screen and leaderboard show tier
reached. Fairness guarantee: every row always has a guaranteed-path
stone at most one lane from the previous path stone and never with
spikes, so a safe tap-jump route always exists; boulders are always
telegraphed by shadow + warning before falling. Verified headless:
20/20 checks (thresholds, ramp, banner/HUD, coin values, game-over
tier, safe-route BFS to row 600, hazard-rate bands, zero console
errors); screenshots preview-diff-easy.png / preview-diff-hard.png.

## Instant volume sync (2026-12-23, Favour)
"The music and sound volume adjustment isn't working. When the music is
reduced in the settings, it should sync instantly for the player, the
same with the sounds." Root causes: menu-theme volume was chased through
a 150ms fade timer restarted on every slider `input` (40ms ticks), so
while dragging the audible volume never equalled the slider; the page's
`touch-action:none` could block native range-slider dragging on touch
phones; the SFX preview click fired on every input event (spam); and
Settings was unreachable from pause. Fix: `applyVolumes()` now lands
instantly, same frame, on the menu theme element (any running fade is
cancelled; transition fades read the live slider target), the gameplay
music gain and the SFX gain, with a perceptual curve (p/100)^1.4, 0 =
true mute per channel, percentage readouts live. Sliders/panel get
`touch-action:pan-y` so touch dragging works. SFX preview tick is
throttled (140ms) during drag plus one on release. Settings added to
the pause screen: menu music keeps playing behind Settings from the
menu, and from pause the gameplay loop previews at the slider level
(suspended again on BACK, restarted on Resume). Values persist in
localStorage and apply on load. Verified headless (real clicks + slider
input events): 25/25 — music 20%->element 0.0946 instantly with Settings
open, 0->0, 100->0.9; SFX gain 0/50/100% -> 0/0.341/0.9; gameplay gain
at 35% -> 0.115; pause-preview at 10% -> 0.0199; reload restores
10%/42% sliders and volume; zero console errors.

## Fullscreen option (2026-12-23, Favour)
"Can we add a full screen option on the main menu?" Added a gold/dark
FULLSCREEN toggle (expand icon + label) at the top-right corner of the
main menu, safe-area aware, clear of START GAME and the
Shop/Leaderboard/Settings row on Spark landscape, desktop and the
portrait auto-rotated stage. The same toggle (one shared handler/state)
also sits in Pause and Settings. Tap enters fullscreen on the game
document + orientation.lock('landscape') on coarse-pointer touch
devices where supported; tap again (EXIT FULLSCREEN, compress icon)
exits + unlocks. Labels sync from the real fullscreen state on
fullscreenchange/webkitfullscreenchange, including Esc/system/back
exits, and renderer/orientation resize on every change. Respect rule:
leaving fullscreen manually (toggle, Esc, system gesture) opts out for
the session, so the automatic lock on Skip/Start never re-forces it;
tapping FULLSCREEN again clears the opt-out. Auto-lock now also
requires a coarse pointer, so touchscreen laptops are never forced.
Browsers without the Fullscreen API (iOS Safari on iPhone) show a hint
("Use Add to Home Screen to play fullscreen") instead of an error and
never block the menu. Verified headless Chromium (mocked fullscreen
API + simulated iOS): 21/23 first run (desktop auto-forced via
maxTouchPoints, fixed with the coarse-pointer guard), desktop re-run
3/3; menu/pause/settings toggles sync, manual exit not re-forced by
Start, external enter/exit sync, iOS hint + Start still works, zero
console errors; screenshots preview-fullscreen-*.png.

## Settings scroll/back fix (2026-12-23, Favour)
"While I'm not on full screen, when I go to settings... I can't go
back, no option for back... IT DOESN'T ALLOW ME TO SCROLL." Cause:
non-fullscreen landscape (browser bars visible) leaves much less
height; Settings content was ~550px tall, so at ~360px viewport the
panel showed ~331px and BACK sat at y~507-551, below the fold, and
scrolling starting on the sliders/buttons/select was unreliable.
Fix, applied to every panel (Settings, Shop, Leaderboard, Pause,
Game Over): each panel is a flex column capped at
calc(100dvh - 20px) with a scrolling .panel-scroll body
(overflow-y:auto, -webkit-overflow-scrolling:touch,
overscroll-behavior:contain, touch-action:pan-y on the panel and all
children so scroll can start anywhere; sliders keep instant drag)
and an always-visible .panel-foot holding BACK / the exit buttons,
never below the fold. Short-landscape compact layout (<=520px, extra
at <=380px, mirrored for the portrait auto-rotated stage): wider
panel, 2-column settings/shop/leaderboard grids, 3-column result
stats, 2/3-column pause/game-over buttons, smaller paddings/fonts,
so at Spark non-fullscreen sizes everything fits without scrolling
and scroll is only a fallback. Panels open scrolled to top.
Verified headless Chromium (touch emulation): 22/22, zero console
errors — Settings BACK visible + panel fits at 1230x430, 1230x360
(content fits, no scroll needed), 720x300 (all controls + BACK on
screen, screenshot preview-settings-nonfs-720x300.png), desktop
1280x720 and portrait-rotated 390x844; touch swipe scrolls Shop
(0->53) with BACK staying visible; BACK tap returns to menu, and
Pause->Settings->BACK returns to Pause; music slider still
instant-syncs (20%->0.0946, 0->mute) with menu music playing behind
Settings.

## Cosmetics test mode (2026-12-23, Favour) — TEMPORARY, ON
Favour: unlock all goat cosmetics for now to test them all; after
testing, put back the coin prices and reset the game for every player
so players must buy a goat before they can switch. Implemented as one
flag, TEST_UNLOCK_ALL_COSMETICS = true, beside COSTUMES in index.html.
While ON: all 6 goats (Classic free, Super 150, Royal 300, Space 450,
Ninja 600, Football 800 — prices preserved in data, shown struck
through) are equippable free with no coin deduction and no ownership
change; shop shows a TEST MODE badge, "Unlocked for testing" per item,
and a "Now wearing" preview bar; menu line names the equipped goat;
selection persists. Coins/progress NOT reset now. Each costume also
gained a distinct accessory so they read clearly from behind: Super =
red hero cape, Royal = purple cape + gold crown, Space = glass helmet
bubble + blue ring/antenna, Ninja = red headband with tails + mask,
Football = green headband + match ball at the hip (Classic = original).
RESTORE PLAN, only on Favour's later word: set the flag false (prices
and locks return) AND ship a versioned save reset clearing
unlocks/coins/best/runs for every player. Verified headless Chromium:
seeded 123 coins + classic-only owned, equipped all 6 free, coins
stayed 123, owned stayed [classic], each persisted across reload,
menu/preview/accessory state correct, zero console errors;
screenshots preview-testmode-shop.png, preview-costume-*-shop.png,
preview-costume-*-game.png, preview-costumes-contact-sheet.png.

## Volume slider regression fix (2026-12-23, Favour)
"Check the music and sound settings again, it's no longer working. It
should change instantly while setting it up by the players." Reproduced
with real touch-emulated drags: in portrait auto-rotated mode the slider
value froze (70 -> 71, then pointercancel) because the settings-scroll
fix set touch-action:pan-y on the panel AND all children including the
sliders — the browser stole the drag gesture for panel scrolling, worst
when the stage is rotated 90deg and the track runs vertically on screen,
so every drag read as a vertical pan. Fix: touch-action:none ONLY on
the sliders, custom pointer dragging (bindVolumeSlider: pointer capture,
value from pointer position along the track in stage axes — screen Y
when auto-rotated, screen X otherwise; tap-on-track jumps + drags;
keyboard arrows still native), big thumb + filled track, and
applyVolumes now lands on the menu theme even while it is pending/paused
so it never starts at a stale volume. Panel scroll still works starting
anywhere off the slider; always-visible BACK unchanged. Verified
headless Chromium with real touch/mouse drag sequences (not synthetic
input events): 27/27, zero console errors — landscape 720x300 music
70->20 with mid-drag 45%/label/audible volume (0.294) all in sync
same-frame, SFX 85->30 gain 0.167 + preview ticks, tap-track to 90,
mouse drag to 60, panel scrolls off-slider at 720x260 with BACK visible,
pause->settings gameplay gain at 25% = 0.0718 instantly, portrait
auto-rotated 390x844 music 70->20 (mid 49%) and SFX 85->30; screenshots
preview-volume-slider-mid-drag.png, preview-volume-slider-portrait.png.
