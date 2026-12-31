---
name: color-grading-workflow
label: Color Grading Workflow
command: true
description: Changes one thing in a video clip and keeps everything else identical. Use only when the user types /color-grading-workflow.
---

# Color Grading Workflow

Changes one thing in a video clip and keeps everything else identical. Input: one clip of 4 to 30 s (or one still image), what to change and what to change it to, an optional reference image. Output: the edited clip (same resolution, frame rate, length and audio) and a before/after side-by-side (original left, edited right). A LOOK (colour grade) shows the palette cards and asks which palette first, unless the request names one.

`<run>` is `/color-grading-workflow/<run-id>`. Sandbox project: `color-grading-workflow-<run-id>`.

## Main rules
1. Change only what the user named, plus its own shadow and reflection.
2. Never deliver a video model's clip directly. Always place the changed area back over the original frames.
3. Everything outside the changed area comes from the original clip.
4. Use the cheapest route that gives a clean result. Sandbox first, generation only when needed.
5. Ask nothing, except one AskUserQuestion if two or more objects match the request, or if the object the user named is not in the clip. A request that names no change (the clip alone, "/color-grading-workflow" alone, "edit this", "make it better", "make it cinematic", "colour it") is a LOOK: never ask what to change and never offer edit types as options. A LOOK whose request names no palette or mood word and attaches no look reference, photo or video, asks which palette before grading anything (**Ask mode** in 3F): it posts the palette cards sheet, asks once with an AskUserQuestion palette picker, and grades only the palette picked. It never grades the user's photo or clip in every palette before asking.
6. Finish the full job in one run. Do not stop to ask for approval of masks, frames, drafts or palettes. The one exception is the palette picker of **Ask mode** in 3F; the user's answer continues the same run.
7. Save results in state after each step. Never repeat a finished step: before each step `cat <run>/progress` and skip a step marked done; at its end `patch <run>/progress {"step_<n>": "done"}`.
8. Keep sandbox scripts short. Run one job at a time, not one very long job. Each sandbox step starts with `op: fetch` of the project (when saved) and ends with `op: save` of every file a later step reads.
9. Keep the chat clean: a LOOK posts at most the palette cards sheet (one image) and the palette picker, then the final outputs (the full Palette Preview grid and page only when the user asks for it). Intermediate files (tiles, key frames, check sheets, masks) are saved as assets but never posted in the chat.

## 0 — Start
A waiting palette pick first: `ls /color-grading-workflow` and `cat` the `about` of the newest runs. If one has `about/status` "awaiting_palette", the user's message is its palette reply: continue that run at point 4 of **Ask mode** in 3F (the user typed a palette instead of using the picker), with no new run, no "resume" and no new upload, unless the message answers no palette at all, attaches a new clip or image or asks for a different change (then start a new run as below and leave the waiting run as it is).
Otherwise always start a new run. Make the run id: a short slug of the change plus four random characters ("violet-mug-x4k2"). `ls /color-grading-workflow`; if listed, make another. `patch <run>/about {"title": "<the change>", "status": "started"}` and name it to the user.
Resume an old run only if the user says "resume": take the run they name, else the last run `ls /color-grading-workflow` lists whose `about/status` is not done, and continue at its first step not done. Never ask which run to continue.
In the same response save the inputs: `patch <run>/input {"clip": "$state:/assets/<id>/url", "request": "<the user's words, verbatim>", "reference": "$state:/assets/<id>/url"}` (reference only when attached; for LOOK a reference may be a video). The input may be one still image instead of a clip: `"is_image": true`; a still image with no change named is a LOOK. No clip or image attached: ask for one.

## 1 — Read the clip and the request
1. `sandbox` op run with file `{path: "input.json", assets: "$state:<run>/input"}`: download the clip, ffprobe width, height, frame rate, frame count, length and audio. Accept 3.5 to 31 s, so rounding does not reject a valid clip; outside that, tell the user and stop. `patch <run>/clip_info {width, height, fps, frames, duration_s, has_audio}`. A still image records width and height only, skips points 2 and 3 and follows **Still image** in 3F.
2. `video_audio_analysis` on `$state:<run>/input/clip`, `detect_shots: true`, `custom_prompt`: for each shot, whether the target appears, where, what passes in front of it, whether the camera moves, its shadow or reflection, and the light: daylight, golden light/low sun, sunset/low backlit sun, or dusk/twilight (sun at or below the horizon, sky turning blue or purple); also the scene: interior or exterior, day or night, coloured practical lights, weather, faces in focus, and the kind of moment (travel, action, family, wedding, food, nightlife…). `patch <run>/shots/<n> {start_ms, end_ms, has_target, light, scene, notes}`.
3. For every shot with the target: `extract_key_frames` with that shot's `start_ms`/`end_ms` verbatim and one keyframe at its clearest moment, `save_to: <run>/shots/<n>/frame`. `view_image` each.
4. Write down the target, where it is, what passes in front of it, whether the camera moves, and its shadow or reflection.
5. Choose one edit type: RECOLOUR, SWAP, REMOVE, BACKGROUND, LIGHT or LOOK. LOOK is a colour grade of the whole clip: "colour grade", "make it cinematic", any palette name or mood word from the library in 3F ("Golden Hour Travel", "Travel Reel", "blue sunset", "dreamy", "noir", "neon"…), "grade it like this", and every request that names no change (rule 5); its target is the whole frame, every shot, and `new_look` is "auto" unless a palette was named.
Rule 5 case (two or more matching objects, or a named object that is not there): one AskUserQuestion about that object only; save the answer at `<run>/input/clarification`.
Save: `patch <run> {"target": {name, where, position_in_key_frame, occluders, camera_moves, shadow, reflection}, "edit_type": "…", "new_look": "…"}`.

## 2 — Mask the change
LOOK skips this step: the mask is the whole frame; `patch <run> {"mask_ok": true}`.
1. `media_extract` on `$state:<run>/input/clip`: `model: segmentation`, `segmentation: {prompt: <target as a short noun>, output: matte}`; BACKGROUND uses `model: alpha` so hair stays clean. `patch <run>/mask {"raw": pointer}` from the `asset_id:` marker.
2. Several similar objects (two mugs): mask only the one the user means. In `sandbox`, keep the region at `<run>/target/position_in_key_frame` in the key frame and follow that same object through the clip frame to frame; drop the others.
3. Occluders: when `<run>/target/occluders` is empty, skip the occluder matte. Otherwise a second segmentation matte names them ("hand, steam"), `patch <run>/mask {"occluders": pointer}`, and `sandbox` subtracts it so anything in front stays out: hands, fingers, hair, steam, other objects. If the steam or hair matte fails, continue without it, `patch <run>/mask {"occluder_failed": "<what>"}`, and fix it at the Step 5 edge check. Limit the mask to frames where the target appears.
4. What the mask covers:
   - RECOLOUR: only the part that changes colour. Leave out logos, text and contents, such as the coffee in a mug.
   - SWAP: the old object, the space the new one needs, and the shadow.
   - REMOVE: the object, its shadow and its reflection.
   - BACKGROUND: everything behind the people and foreground, from the alpha matte.
   - LIGHT: the light source and the area it lights, fading out softly.
5. Smooth the mask over time so the edge does not shake. `patch <run>/mask {"file": "<project path>"}`.
6. Lay the mask over 5 frames: first, last, middle, fastest movement, and most covered. Present them as one contact sheet, `patch <run>/mask {"check_sheet": pointer}`, and `view_image` it. If wrong, fix the mask once (`<run>/fixes/mask: true`) before continuing.
Save: `<run>/mask_ok`.

## 3 — Make the change
### A. RECOLOUR — sandbox only, no video model
1. Change hue and saturation inside the mask. Keep the original shading, texture and highlights.
2. If the new colour is much lighter or darker, shift brightness too, but keep the folds and shadows.
3. For white, grey or black objects, add the colour by shading, because a hue change alone will not show.
4. Use the same colour values for every frame so it does not flicker.
### B. LIGHT — sandbox first, video model only if needed
1. Brighter, dimmer, warmer, cooler or a new light colour: do it in sandbox through the soft mask.
2. New light direction, or new shadows: video model in edit mode (below), then Step 4.
3. Keep faces natural and do not change skin colour beyond the light itself.
### C. REMOVE — sandbox first, video model if needed
1. If the area behind the object is visible in other frames, rebuild it from those frames and match the camera movement.
2. If it is never visible, video model in edit mode to remove it, then Step 4.
### D. SWAP
1. Pick the clearest frame of the object from `<run>/shots/<n>/frame`; `patch <run>/swap {"key_frame": pointer}`.
2. `image_create_edit` with `image_urls`: `$state:<run>/swap/key_frame` as the input, then `$state:<run>/input/reference` as the reference when given; match size, angle, light and focus; `save_to: <run>/swap/edited_frame`.
3. `view_image` it. If the object is wrong, fix it once here, because a still costs less than a video.
4. Use this frame as the reference for the video model in edit mode, then Step 4.
### E. BACKGROUND
1. Still camera: `image_create_edit` makes the new background as one image, `save_to: <run>/background/image`; place it behind the people in sandbox with the alpha matte.
2. Moving camera: video model so it moves with the shot, with `<run>/background/image` as the reference when made, then Step 4.
3. Match the new background's light, focus and grain to the people. Do not change the people.
### F. LOOK — colour grade with a palette the user picks (sandbox only, no video model)
Photo or video, the request names no palette or mood word and attaches no look reference: **Ask mode** below. Order: suggest → palette cards → the user picks → grade only that palette. The request names a palette or mood word (pick rule 1) or attaches a look reference (pick rule 2): no asking, grade that palette straight away. The user's photo or clip is never graded in every palette unless they ask for the **Palette Preview**.

**Still image.** When `<run>/input/is_image` is true:
- The image is the only shot: shot 1, covering the whole image. Measure `refmatch.measure` on the image itself and use those stats as `src_stats` for every preview tile and for the final grade.
- Before picking the palette, `view_image` the image and read its light (daylight, golden light/low sun, sunset/low backlit sun, dusk/twilight), interior or exterior, day or night, faces, and kind of moment. `patch <run>/shots/1 {"light": "…", "scene": "…", "notes": "…", "frame": "$state:/assets/<id>/url"}`, so the pick rules work the same as for video.
- No palette or mood word and no look reference: **Ask mode** below, as for video. A named palette or mood word (pick rule 1, badge "Requested") or a look reference (pick rule 2): grade it straight away.
- Step 5 skips the video-only checks (frame count, frame-to-frame brightness) and keeps the rest: the edge-map alignment, the skin and warm-look checks, the tile match when a Palette Preview was made on request, and the visual sheet.
- Step 6 delivers the graded PNG at the original size and the before/after image, then the regrade line.

**Ask mode** (every LOOK, photo or video, whose request names no palette or mood word, pick rule 1, and attaches no look reference, pick rule 2). Nothing is graded before the user picks:
1. Step 1 as usual (a photo: the **Still image** reading), then the pick rules give a suggestion only: `patch <run>/look {"suggested": "<slug>", "name": "…", "reason": "…"}`.
2. `sandbox` op fetch `{project: "color-grading-workflow-palettes", scope: "/"}`, then op run `python build_cards.py <suggested slug> cards.png`: one sheet of all the palettes, each shown by its example image (`card_<slug>.png` when there is one, else `refs_<slug>.png`) with its number, name, mood and "Best for", the suggested one framed in gold with a "✓ Suggested" badge. Present only `cards.png`; `patch <run>/look {"cards": pointer}` and `patch <run>/about {"status": "awaiting_palette"}`. Post the sheet's handle with one line naming the suggestion and why.
3. Next response, alone: AskUserQuestion "Which palette for your photo?" ("clip" for a video), the suggested palette first labelled "<Name> (Suggested)" with the reason as its description, then the other palettes in table order, each labelled with its name and described as "<mood> · Best for: <best>".
4. Read the answer: a picked option, or typed text (from "Other", or a typed message Step 0 found) matched, first match wins: the preview page's "Grade with this" answer, a JSON document read with `view_document` (its `id` is the slug); a palette name, exact or close, case-insensitive (the full name, the slug, its number on the sheet, a distinctive word: "noir", "pastel", "golden", "neon", "bleach", "vintage", "reel", "thriller") or a pick rule 1 mood word ("dreamy", "gritty", "retro"…); "go", "ok", "yes", "sure", "that one" for the suggestion. A word that fits two palettes ("travel", "sunset", "blue") or an answer that names none: ask once more with the same picker, the two candidates first. Then `patch <run>/look {"palette": "<slug>", "name": "…", "badge": "Chosen"}` ("Suggested" when the suggestion was taken) and `patch <run>/about {"status": "grading"}`.
5. **Grade** only that palette, then Steps 5 and 6.

**Palette library.** Every palette is matched to its own cinematic reference image, never hand-tuned tints. Nine use a photoreal film still with a person in frame, made with seedream-5-5 at 16:9, no letterbox bars; Travel Reel uses the user's own travel clip (its day shots, tiled into one still by `make_travel_ref.py`). `sandbox` op fetch `{project: "color-grading-workflow-palettes", scope: "/"}`: it holds `refmatch.py` (the reference match and each palette's settings), `ref_stats.json` (each reference's measured numbers), the references `refs_<slug>.png`, `palettes.py` (names, captions, skin mask, finish, `grade()`), `build_refs.py` (re-measures every `refs_<slug>.png` into `ref_stats.json`, keeping existing entries), `make_travel_ref.py`, `preview.py`, `build_data.py`, `page/index.html`, `build_cards.py` (the palette cards sheet) and `card_travel_reel.png` (one clean frame of Travel Reel's look for the sheet, since its reference is a mosaic). The preview tiles and the final grade both call `grade(rgb, slug, seed=frame number, src_stats=refmatch.measure(shot frames))`, so what a tile shows is exactly what the user gets. If the project is missing, stop the LOOK and tell the user the palette library needs restoring; never fall back to hand-made tints. Tile order is table order. Captions are shown word for word.

| slug | Name | Mood | Best for | Key adjustments | Reference | tone / colour / skin | vignette / bloom / grain |
|---|---|---|---|---|---|---|---|
| teal_orange | Teal & Orange | Warm skin, cool shadows, blockbuster look | Action, drama, people outdoors, city | Matched to a blockbuster reference: teal-blue shadows and sky, warm orange skin and highlights, deep blacks, strong contrast | man on a city rooftop at sunset, teal clouds, orange skyline | 0.85 / 0.95 / 0.45 | 0.12 / 0.10 / 3 |
| bleach_bypass | Bleach Bypass | Silvery, harsh and gritty | War, sport, crime, rough streets | Matched to a war-film reference: most colour removed, silvery highlights, inky blacks, harsh contrast, grain | soldier in a ruined street, almost monochrome, harsh | 0.85 / 0.95 / 0.85 | 0.15 / 0 / 5 |
| golden_hour_travel | Golden Hour Travel | Warm golden sunlight, glowing skin, soft teal shadows | Travel, landscapes, nature, beaches, sunsets | Matched to a golden-hour travel reference: honey-gold sunlight, warm glowing skin, golden grass, peach-lit peaks, soft teal shadows, gentle haze | backpacker on a mountain meadow at golden hour, low warm sun, peach-lit peaks | 0.60 / 1.00 / 0.50, warm-look safeguards (all four) | 0.12 / 0.12 / 2 |
| travel_reel | Travel Reel | Teal skies, lush yellow-green land, crisp punchy colour | Daytime travel, mountains, forests, lakes, road trips | Matched to your own travel clip: teal-cyan skies, lush yellow-green land, warm highlights, slightly faded blacks, gentle glow | the user's travel clip, day shots 1–5 and 7–9 (sunset shots 6 and 10 left out), picture area, 2 fps, 30 tiles | 0.75 / 0.90 / 0.45, spread ratio min 0.8, only adds warmth, highlights hold 0.5 | 0.10 / 0.15 / 0 |
| blue_sunset | Blue Sunset | Cool blue dusk with a warm glowing sun | Evening beaches, city skylines at dusk, calm or romantic endings | Matched to a dusk-beach reference: deep blue sky, sea and shadows, a warm gold glow left only in the brightest light | woman on a beach at blue hour, gold band on the horizon | 0.80 / 0.95 / 0.45 | 0.18 / 0.25 / 2 |
| moody_noir | Moody Noir | Dark, quiet and mysterious | Low-light interiors, night talks, suspense | Matched to a neo-noir reference: mostly deep shadow, muted colour, cool green-blue darks, small warm highlights, heavy vignette | detective at a desk under one lamp, rain on the window | 0.80 / 0.95 / 0.55 | 0.28 / 0.10 / 3 |
| pastel_dream | Pastel Dream | Soft, airy and dreamy | Weddings, babies, flowers, food, fashion | Matched to a dreamy garden reference: lifted soft blacks, low contrast, peach skin, lilac and mint pastels, gentle glow | young woman in a sunlit flower garden | 0.85 / 0.90 / 0.40 | 0 / 0.30 / 2 |
| cold_thriller | Cold Thriller | Cold, tense and uneasy | Thrillers, rain, winter, night streets, offices | Matched to a rainy-city reference: cold steel blue-green everywhere, muted pale skin, deep cool shadows | man in the rain outside glass office towers at dusk | 0.85 / 0.95 / 0.55 | 0.15 / 0 / 3 |
| vintage_film | Vintage Film | Warm, faded and nostalgic | Family moments, vlogs, retro, memories | Matched to a 1970s film reference: warm faded colours, golden highlights, olive-green shadows, lifted blacks, grain | couple at a park picnic, 1970s Kodak look | 0.85 / 0.90 / 0.45 | 0.15 / 0.15 / 7 |
| neon_night | Neon Night | Electric, glowing city nights | Nightlife, city lights, music, gaming | Matched to a neon-street reference: magenta and cyan light, blue-violet shadows, glowing highlights, deep blacks | woman on a wet street under magenta and cyan signs | 0.80 / 0.95 / 0.75 | 0.15 / 0.35 / 2 |

**Reference match** (`refmatch.py`; OpenCV float Lab, picture area only; L0/a0/b0 = the original; stats measured on frames scaled to 640 px wide):
1. Measure: L quantiles at 0.5, 2, 5, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95, 98, 99.5 %; each pixel's brightness rank r from them; for 5 rank bands centred at 0.1, 0.3, 0.5, 0.7, 0.9 (±0.1) the a and b medians and spreads ((p84 − p16)/2, at least 1); and the brightest 3 % of pixels' a/b medians and spreads (the light sources). The reference is measured once (`ref_stats.json`); the clip is measured once per shot over all its frames, so nothing flickers.
2. Tone: L = L0 + tone × (the reference's L at the pixel's rank − L0).
3. Colour per band, interpolated by r between band centres: target = reference median + (original − shot median) × clip(reference spread / shot spread, 0.3, 1.8), for a and b.
4. Light sources: pixels in the top 15 % by rank with original chroma above 12 (sun, lamps, signs, glowing sky) blend toward the reference's brightest-3 % colour, weight clip((chroma − 12)/10) × clip((r − 0.85)/0.10); neutral whites (snow, clouds, walls) stay on the top band. So a sun keeps a warm or reference-coloured glow and never turns cyan.
5. Apply with strength colour (skin pixels: strength skin, skin mask doubled and clipped to 1), times clip((100 − L0)/8, 0.25, 1) so clipped whites keep most of their own colour.
6. Finish: bloom × (pixels with luma above 200/255) blurred σ 12 px (scaled by width/720), added back; vignette darkening up to its value from 45 % of the radius to the corners (power 1.5); grain = Gaussian luma noise, std grain/255, seed = frame number.

**Warm-look safeguards** (options in a palette's `refmatch.py` settings): a plain match to a warm reference blows snow out, turns blue skies muddy brown and turns sunsets grey or yellow, so warm palettes add:
- spread ratio floor (`kmin`, Golden Hour Travel 1.0, Travel Reel 0.8): the shot keeps its own colour variety;
- only adds warmth (`warm_only`, both): where the original b is above 0 the target b never drops below it, and where a and b are both above 0 the target a never drops below it, so sunsets stay orange and skin never cools;
- highlights hold (`hi_hold`, Golden Hour Travel 1.0, Travel Reel 0.5, ramping in from L 55 to 80): snow, clouds and skies keep their detail;
- blue stays blue (`keep_blue` 0.35, Golden Hour Travel only): the colour strength falls to 35 % as the original b goes from 0 to −6, so skies and water stay blue under the golden land. Travel Reel leaves it off, because its look turns skies teal.

**Adding a palette.** Make one reference still with `image_create_edit` (`seedream-5-5`, 16:9, photoreal film still with a person in frame, the look named in plain words, "full frame with no letterbox bars"); `view_image` it and regrade it once with an edit if the look is weak; or, from a user's clip, tile its frames into one still as `make_travel_ref.py` does (leave out shots in different light). Save it as `refs_<slug>.png`, run `build_refs.py`, add its settings (strengths, finish, caption, and the warm-look safeguards for any warm look) to `refmatch.py` and its name to `palettes.py`; test it on a daylight, a sunset and a people frame before saving; check `build_cards.py` shows it on the sheet; then op save the project with scope "/".

**Pick the palette** (first match wins), from `<run>/input/request`, `<run>/shots` and the key frame:
1. The user names a palette or a mood word → that palette, badge "Requested". Check "blue sunset", "blue hour", "twilight", "dusk" first → Blue Sunset. Then: "travel reel", "teal travel", "my travel look", "like my clip" → Travel Reel; blockbuster, action → Teal & Orange; gritty, harsh → Bleach Bypass; golden, golden hour, sunset, warm → Golden Hour Travel; dark, noir, mysterious → Moody Noir; dreamy, soft, pastel, airy → Pastel Dream; cold, tense, thriller → Cold Thriller; retro, vintage, nostalgic, film → Vintage Film; neon, cyberpunk, club → Neon Night. "Cinematic", "better" or no change named are not palette words: go on to rule 2.
2. A look reference is attached ("grade it like this") → measure it with `refmatch.measure` (a video: frames at 4 fps, bars cropped, shots in very different light left out) into a new palette `your_reference` named "Your Reference Look" (strengths 0.85 / 0.95 / 0.45, finish 0.10 / 0.10 / 2; add the warm-look safeguards when the reference is warm), add it as the last tile and pick it.
3. Night, or a dark scene lit by coloured signs, LEDs or screens → Neon Night.
4. Low-light interior with faces in focus → Moody Noir.
5. Dusk or twilight outdoors: sun at or below the horizon, sky already blue or purple, sea or skyline at evening → Blue Sunset.
6. Outdoor travel, landscape, nature or beach in golden light, low sun or a golden or hazy sunset → Golden Hour Travel.
7. Outdoor travel, landscape, mountains, forests, lakes or beach in ordinary daylight with no low sun → Travel Reel.
8. Overcast, rain, snow, blue-grey city or a tense moment → Cold Thriller.
9. Harsh light, sport, workshop, war, rough streets → Bleach Bypass.
10. Bright soft scenes: wedding, baby, flowers, food, fashion, pastel rooms → Pastel Dream.
11. Home video, family, vlog, warm indoor daylight, retro objects → Vintage Film.
12. Anything else, including people outdoors, action and city daylight → Teal & Orange.
Write one plain sentence on why, naming the scene facts ("Chosen because the scene is a low-light interior with skin tones as the focus."). Save: `patch <run>/look {"palette": "<slug>", "name": "…", "badge": "Requested", "reason": "…"}` (Ask mode saves it as `suggested` instead, per **Ask mode**).

**Palette Preview** (only when the user asks to see their own photo or clip in every palette, such as "show my photo in all palettes" or "preview every palette"; never made by default, because it grades the input in every palette):
1. Key frame: of the Step 1 frames, the one from a mid-shot that is well lit and shows a face or the main subject; for a still image, the image itself. `patch <run>/look/preview {"key_frame": pointer, "shot": <n>}`. Every tile uses that shot's `refmatch.measure` stats.
2. `sandbox` (`preview.py`): grade the key frame with every palette in the library. Write `original.jpg` and one JPG per palette at the input's full size and aspect ratio, and `grid.png`: title "Palette Preview", 3 columns, all tiles the same size, "Original" first, then one tile per palette in table order, each captioned with its name, mood, "Best for: …" and "Key adjustments: …"; the picked tile framed in gold with a "✓ Auto-selected" badge ("✓ Requested" for rule 1, "✓ Suggested" before a pick), and the reason sentence under the grid. Present only `grid.png` in the chat: one image. Save the tile JPGs as assets without presenting them (they feed the preview page and the Step 5 tile match); never post them one by one. `patch <run>/look/preview {"grid": pointer, "tiles": {"original": pointer, "<slug>": pointer, …}}`.
3. Preview page: `sandbox` run with file `{path: "tiles.json", assets: "$state:<run>/look/preview/tiles"}` and `build_data.py` (add the argument `choose` when no palette is picked yet), writing `data.json`: `{heading: "Palette Preview", aspect: width/height, auto: slug, badge, reason, original: {image, caption: "Your frame, ungraded"}, tiles: [{slug, name, mood, best, adj, image}]}`, images from tiles.json. Then `artifact` publish with `page: "art_Kd4KBQFPQUj6MkpV2zAaag@2"`, `data: "data.json"`, `title: "Palette Preview"`, `summary: "<n> palettes · <name> auto-selected"` (before a pick: "<n> palettes · pick one · <name> suggested"). The page shows 3–4 columns on desktop and 2 on mobile, keeps the original pinned at the top, gives the picked tile a before/after slider, and offers "Regrade with this" on the others (before a pick: "Grade with this" on every tile). Without the artifact tool, `grid.png` alone is the preview. `patch <run>/look/preview {"artifact": "<art id>"}`.
4. Post the grid in chat once (its asset handle and one line naming the pick); never post the separate tiles. Then grade the picked palette, or, before a pick, ask with the **Ask mode** picker (point 3).

**Grade.** `sandbox`, per shot: `grade(frame, <run>/look/palette, seed = frame number, src_stats = that shot's refmatch.measure)` on every frame, picture area only (crop letterbox bars with cropdetect; bars stay untouched). A still image: one `grade` of the whole image with its own stats, seed 0, and the palette the user chose (or the one pick rule 1 or 2 gave), exactly as a preview tile is made. Only the picked palette grades the video; the preview used the key frame only. Nothing moves: no crop, reframe, retime or warp. Save: `patch <run>/look {"shots": {"<n>": {"stats": refmatch.measure values}}}`.

**Regrade.** When the user later names a palette from the cards sheet or the preview, or sends the page's "Regrade with this" answer (read it with `view_document`), `patch <run>/look` with that palette, badge "Requested" and a new reason, clear `step_5` and `step_6` in `<run>/progress`, regrade with the same project files, republish the page (only when one was published) with `artifact_id` and the new `auto`/`badge`/`reason` only, then run Steps 5 and 6.

### Every video model call
1. `sandbox`: cut only the shot or section with the target. If shorter than the video model's minimum, include extra frames and record them to trim later. Present it and `patch <run>/model_jobs/<n> {"source_video": pointer, "pad": {start_frames, end_frames}, "section_s": <its length with the extra frames>}`.
2. `patch <run>/model_jobs/<n>`: `goal` = the one change first, then "Keep the camera, people, movement, light and everything else exactly the same."; `locks` = target, occluders, camera; `keyframes` = `$state:<run>/swap/edited_frame` (SWAP) or `$state:<run>/background/image` (BACKGROUND); `duration` = `section_s` rounded up to a whole second (the section sent, extra frames included, never the full clip length); `aspect_ratio`, `resolution` from `<run>/clip_info`; `audio`: off.
3. Call load_skill with the prompter for the chat's video model, in edit mode: `seedance_2_5` → "craft-prompter-seedance-2-5"; `seedance_2_0`, `seedance_2_0_fast`, `seedance_2_0_mini` → "craft-prompter-seedance-2"; `wan_3_0`, `wan_3_0_prime` → "craft-prompter-wan-3". If the chat's video model cannot edit a clip, use `seedance_2_5` in edit mode: Call load_skill with "craft-prompter-seedance-2-5". Never stop for this reason. Give it every field of `<run>/model_jobs/<n>`, `shot_number`: n, and `save_to: <run>/model_clips/<n>/video`.
Save: `patch <run> {"route_used": "…", "changed_frames": "<project path>"}`.

## 4 — Put the change back on the original (sandbox)
LOOK skips this step: the graded frames are the composite.
1. Match the model clip to the original's size, frame rate and frame count; trim the padding.
2. Line it up with the original using the parts that should not have changed. Correct any shift in time or position.
3. Match its colour and brightness to the original around the mask edge.
4. Place only the masked area over the original frames with a soft edge of about 2 to 6 pixels.
5. Put back whatever was in front: hands, hair, steam.
6. Add matching grain and blur inside the changed area so it does not look pasted on.
RECOLOUR and sandbox-only edits skip points 1 to 3.
SWAP: the new object may be a different shape from the old one. Run `media_extract` (`model: segmentation`, `output: matte`, the new object as a short noun) on `$state:<run>/model_clips/<n>/video`, `patch <run>/mask {"new_object": pointer}`, then in sandbox combine it with the old object's mask and both shadows into `<run>/mask/combined_file`. Use that combined mask for the composite and for the Step 5 check.
Save: `<run>/composite` (project path).

## 5 — Check that nothing else moved (sandbox, view_image)
Check the composite frames before export (SWAP: against the combined mask):
1. Outside the mask and its soft edge, the difference from the original must be 0.
2. Frame count matches the original.
3. The change is there in every shot where the target appears.
4. Colour and brightness inside the mask do not flicker between frames.
5. View 5 full frames and 3 close-ups of the mask edge (present them as one sheet). Look for halos, leftover old colour, cut fingers or a floating object.
LOOK: in place of point 1, edge maps of the original and the output line up with 0 px shift, and, when a Palette Preview was made, the key frame taken from the graded output matches its preview tile within mean ΔE 2 (codec only). For point 4, the output's frame-to-frame mean L change may differ from the original's by at most 1 (a camera pan changes brightness on its own). Each graded shot's `refmatch.measure` stats sit closer to its reference's than the original's did (L quantiles plus band colour). Skin, all palettes except Neon Night: on lit skin-tone pixels of people in the key frame, the median hue stays warm (above 25°). Golden Hour Travel and Travel Reel also: the shot's L p99 rises by at most 4 (no blown snow or sky), and pixels that were orange (a and b above 10) keep a and b at or above their original values; Golden Hour Travel also keeps pixels that were blue (b below −6) blue. In point 5, look for banding in skies, muddy brown skies, a cyan or green ring around the sun or lamps, purple or magenta casts on grey (except Neon Night), clipped colour, and unnatural skin; for people, add one close-up sheet of the person in the graded output.
Still image: skip point 2 and the frame-to-frame brightness check of point 4; keep the edge-map alignment, the match to the preview tile when one was made, the skin and warm-look checks, and the visual sheet (the full image and 3 close-ups).
If something fails, fix only that part, once (`<run>/fixes/<name>: true`):
- Halo or old colour at the edge: adjust the mask edge
- Hand or steam changed: remove it from the mask
- Flicker: use one fixed colour value, or smooth over time
- Object slides: redo the line-up in Step 4
- Wrong object or look: redo the key frame and run the video edit once more
- LOOK off target: banding or casts: lower that palette's colour strength by 0.15; ring around a light: widen the light-source ramp start from 0.85 to 0.80; skin turned cool: lower that palette's skin strength by 0.15; blown highlights or muddy skies on a warm palette: switch on its warm-look safeguards; graded frame differs from its tile: regrade with the same project files the preview used
Save: `<run>/check_result {diff_outside_mask, frame_count_ok, change_in_all_shots, flicker_ok, look_on_target, preview_match, skin, visual_notes, passed}` (a still image leaves out `frame_count_ok` and `flicker_ok`).

## 6 — Export and deliver (sandbox)
1. Export at the original size and frame rate, in high quality (H.264, CRF 12 to 14). A still image exports a PNG at the original size.
2. Copy the original audio without changing it: mux it with stream copy and without `-shortest`, which drops the last video frames when the audio track is a little shorter. If the clip has no audio, add none.
3. Make the side-by-side video: original left, edited right, in sync, with small "Before" and "After" labels (a still image: one side-by-side image). Build it from the final edited file.
4. Confirm size, frame rate, frame count (count the frames with ffprobe `-count_frames`), length and audio match `<run>/clip_info` (a still image: size only).
5. Present both; `patch <run>/output {"edited": pointer, "side_by_side": pointer}`, `<run>/about/status: done`. Deliver both with one line saying what changed and what was checked.
LOOK delivers in this order: 1. the graded clip and the side-by-side video, or for a still image the graded PNG and the before/after image (the cards sheet and any Palette Preview are not posted again); 2. one line on what was checked, then exactly: "Want a different look? Name any palette above and I'll regrade with it." When the request named no change, add one short line that a single object can also be changed instead (for example "or tell me one thing to change, like removing the rocks").

## If something goes wrong
- A tool fails: try once more, then use the next route for that edit type.
- A sandbox job is too slow: split it by shot and join the results. Do not lower the resolution.
- The check still fails after one fix: deliver the best version and say plainly which part is not clean.
- Never send the whole clip to a video model and deliver that result.
