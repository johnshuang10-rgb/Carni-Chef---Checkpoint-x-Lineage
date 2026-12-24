# Carni-Chef revival patch notes (draft, awaiting Johnson check)
- Restored 3D Italy terrace outside, busy kitchen inside, swinging door with bell and physics.
- Cutscene restored, skippable, Nonna/customer voice blips + subtitles.
- Horror dreamcore original eye-plant regulars inspired by Johnson references, eyes blink/track.
- Compact kitchen line: cistern, bug terrarium (glass, visible bugs, lid), chop, blender, caramel pan, sap, compost, pantry.
- Physics/animation: collision, toss arcs, squash, carried bob, chefs chop/stir/carry, steam, sway.
- Checklist in order, guided first order, chop timing, blender sequence, caramel burn, Water matters, tips/upgrades, minimap.
- Honest eligibility note: started Dec 11, no git commit before Dec 14 found, do not backdate.
AI disclosure: Jarvis/Codex-style build help, Gemini composition idea, Claude API unavailable (credit low), original code-drawn models/textures, references style only.

## Town square update (Dec 24)
- Spacious Italian piazza: continuous cobblestone ground under every building, stone foundations/plinths, no floating houses.
- Side/back houses rebuilt Italy-accurate: warm stucco, terracotta pitched roofs with tile ribs and chimneys, arched lit windows, green shutters, balconies with flower boxes, corner quoins, arched doors, shop awnings/signs (Panetteria, Fiori).
- Whole town: church bell tower, fountain, market stalls, benches, laundry lines, extra lamps.
- 21 regular townspeople (not story): 10 walking the square with leg/arm swing and stepping around Sprout, 5 sitting on benches, 6 chatting in pairs with gestures.
- Player bounds and camera widened so the square is explorable; kitchen cannot be entered from behind.

## Background, town, voice, animation, stations update
- Sunset background: warm peach/rose/olive sky dome, low sun with glow, layered hills, far mountains, cypress trees, distant hill village with church tower, drifting warm clouds, flapping birds, olive fields to the horizon, warm haze fog. No void edge, nothing floating.
- Vast town: streets and blocks in every direction, rows of Italian stucco houses and shops (Gelateria, Caffe, Enoteca, Pasticceria and more), second church with clock tower, lamps, plane trees, market, fountain, piazza. Zoom-out proof: qa/town-zoomout.png (open index.html?zoomout=1).
- Cutscene voice: original Italian lines generated for Carni-Chef with ElevenLabs on Dec 20 (Nonna, Petal the waiter, Sprout), reused from the original project files in voice/. Subtitles, Skip Intro, Mute stops voice and music.
- Music: original Italian cafe waltz composed in WebAudio code (accordion chords, mandolin plucks, bass), ducks under voice. No copyrighted track, no audio file.
- Plant animation: distance-based root-feet stepping (no sliding), leaf-arm swing, reach/grab pose, vine fingers wrap the tray, both arms carry, trap snap reaction, eyes blink and track.
- Stations are mini-interactions now: bug net timing in the terrarium, 3 rhythm chop slices with pieces flying, cistern pumping, sap squeezing, blender pulsing, caramel stirring for temperature, tray-balance serve. E key or mobile USE tap for all.
- Three.js is vendored locally (three.module.js, MIT) so the game loads without a CDN.

## Weather + day cycle (Dec 24)
- Italy day arc tied to the shift: guided order starts late afternoon, a 90-second shift runs tramonto into notte. Sky dome, fog, sun disc and hemisphere light follow alba/giorno/tramonto/crepuscolo/notte keyframes.
- Real sun orbit east -> south -> west: directional-light position, shadow direction and length change with sun angle (wider shadow frustum, soft PCF, normal bias). Moonlight, stars and fireflies take over at night; birds retire.
- Night life: string lights, street lamps, windows, facade arches, restaurant sign and fountain glow warm (capped additive glow sprites + emissive boost + terrace/kitchen point lights ramp up).
- Weather rotates by shift: sereno, nuvoloso, pioggia leggera. Clouds darken/thicken and lower, fog closes in, sun dims. Rain is capped streak points with splash rings; cobblestone/piazza/street go wet (roughness drop, darkening) with reflective puddles that dry slowly after.
- Cozy grade: ACES tone mapping with time-of-day exposure plus a warm vignette overlay that deepens at golden hour and night. No purple/blue gradient slop.
- HUD shows Italian time + weather (e.g. 18:33 · Tramonto · Sereno). Sky button cycles Auto/Alba/Giorno/Tramonto/Notte/Pioggia/Nuvoloso; URL presets ?env=notte etc. for demo/QA. Inspector shows sky, sun elevation and wetness.


## Music + Italian voice update
- Music: The Orchard Enterprises / Dolce Nonna · Wayne Jones · Amy Hayashi-Jones / Afternoon in Tuscany / ℗ 2014 Somerset Group, Ltd. / Released 2014-01-01 / Producer Wayne Jones.
- Played only through official YouTube embed (https://www.youtube.com/watch?v=xfTjI_RJFhA), not ripped/downloaded. Original WebAudio cafe waltz remains fallback if embed is blocked.
- Rights claim: Johnson says he has rights. Unverified. Need written permission with name before submission; credit alone is not permission.
- ElevenLabs Italian lines generated Dec 24: Nonna, Sprout and Snappy, short lines, English subtitles, AI voice use disclosed. Existing Dec 20 ElevenLabs lines reused. Voice audio inlined for single-file play.
- Cinematic flashbacks are playable camera scenes: 1923 opening/first regular, empty years/recipe book, last dance to present empty chair and wooden spoon. Letterbox, sepia memory grade, slow camera, E advances beats, WASD witness movement, skippable.
- Load fix: Three.js and voice audio inlined, no module/http requirement. Facade complete walls, sign reframed, terracotta roof/front wall fade transparent when Sprout is inside.
- Customer arrival: Snappy/Gulp/Glow roll in from the street each order, Petal the waiter greets, leads them to the terrace table, pulls the chair, they sit, order ticket appears. Skippable.
- Render stability: fixed sky shader, canvas resize guard, WebGL context-loss recovery, lighter pixel ratio/shadows, auto quality drop. Headless file:// test: Judge Demo and Watch Intro enter cutscene, skip to arrival/gameplay, full Snappy loop into flashback, world visible at 10/30/60s.

## Dec 24 fixes
- All town NPCs are plant people: eye-flower, eye-fern, trap-head and glow variations, leaf arms, root feet, terracotta pots. No human skin/hats. Chefs, waiter, Nonna/Nonno already plant characters.
- Golden objective arrow with shaft, head, fletching, bobbing and pointing.
- Facade solid backing walls, no open holes around sign/door/windows.
- Tactile drag stations: first-person knife drag-down chop, cursor-as-net catch moving bug in terrarium, pump/squeeze drag, blender/caramel circular stir, tray balance drag. Mouse and touch.
- Black-screen hardening: pixel ratio capped 1, shadow 512, lighter grade, brighter night hemisphere/exposure, context-restore material refresh, closer inside camera.
- Dolce Nonna: hidden official YouTube embed with JS API play/unmute retries after Judge Demo/Watch Intro gesture. If browser autoplay blocks it, original cafe waltz fallback with clear toast. No audio ripped. Upload mp3 for guaranteed track.
- Every dialogue line mapped to ElevenLabs Italian clip, English subtitles. AI voice disclosed.

## Minigames, ghosts, arrow, map, customer cycle (Dec 24)
- Minigames redone as first-person canvas closeups: drag-down knife chopping a detailed beetle on a slate (guide line, pieces separate, cut faces, juice particles, slice sound, pips); terrarium glass/plants/soil with cursor net, swoop click/tap or hold-to-catch, sparkle trail, caught bug spirals into a jar; cistern pump + sap squeeze drag-down strokes with filling jug/vial; blender + caramel circular stir with vortex/colour change; tray-balance serve with dish physics. Mouse + touch, Esc/Back to cancel, timers pause while open.
- Fixed completion bugs: finishing a minigame re-opened its own overlay (interact gate) and the catch needle was set outside its zone; both fixed, drag completion verified headless for every station.
- Gemini help: AI Studio helper is text-only (no Nano Banana image generation in the helper, though image models are listed); got a text design critique from gemini-3.5-flash-lite after flash models returned 503. Arrow and minigame art are original code-drawn.
- Memory ghosts: young Nonna, Nonno and young regulars are translucent warm-amber figures with halo, rising motes, no shadow, fade in/out; sepia memory grade strengthened; Sprout and present Nonna stay solid.
- Objective arrow rebuilt: golden leaf blade, ridge, barbs, collar with ember gem, ringed shaft, feather fletching, halo, sparkle trail, point light; bobs, dives and smoothly points at the objective.
- Minimap removed entirely. Walkable bounds widened (x ±26, z to 24.5: piazza, alleys, fountain square), terrace slab widened, kitchen side/back walls solid from outside, camera follow widened. Kitchen line stays compact.
- Customer cycle: after serving, guest eats at the table, pays (coins + toast), stands, Petal farewells with a wave, guest walks/rolls out to the street while Petal clears the table and resets the chair, then the next guest arrives and is seated. Continuous loop; first-visit memories still play after departure.
- QA screenshots: qa/chop-minigame.png, qa/net-minigame.png, qa/arrow.png, qa/flashback-ghost.png, qa/customer-cycle.png, qa/serve-minigame.png, qa/sap-minigame.png, qa/town-walk.png. No deploy, no Devpost change.

## Final UI pass (Dec 24)
- Handmade trattoria UI: hanging carved-wood sign on chains, torn order ticket with pin, Nº 1923 stamp, hand checkboxes and wax-seal menu, chalkboard stats/menu with chalk smudges, carved-wood nail-studded buttons (Pause/Mute/Inspector/Replay Intro/Sky), stitched tablecloth hint, paper name tags, wooden tactile tray. No generic rounded SaaS panels, no pill buttons.
- Stale "E in the green" labels replaced with drag-knife / stir wording. Overlay credit link recoloured for paper readability.
- Gemini final critique applied: autoplay fallback toast, eligibility proof in patch notes, customer/minigame/flashback edge cases in QA. Claude and Codex final critique attempted, API credits exhausted, no spend.
- Demo not finalized: waiting for Johnson raw footage old + finished. Script in carni-chef-final-packet.md.
