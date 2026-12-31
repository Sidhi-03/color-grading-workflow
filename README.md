# Miracle Edit

My personal project: an AI editing skill that changes one thing in a photo or video clip and keeps everything else the same. It can also colour grade the whole shot with one of ten cinematic palettes.

The full workflow is in [`skill/miracle-sidhi.md`](skill/miracle-sidhi.md). The eight runs in this repo are all colour grades.

## What it can do

| Edit | What changes |
|---|---|
| Recolour | The colour of one object, keeping its texture and shading |
| Swap | One object for another |
| Remove | An object, with its shadow and reflection |
| Background | Everything behind the people and foreground |
| Light | Brightness, warmth, colour or direction of the light |
| Look | A colour grade of the whole photo or clip |

## How it works

1. **Input:** type `/miracle-sidhi` with one still image or one clip of 4 to 30 seconds, and say what to change. A reference image is optional.
2. **Read:** the skill checks the scene, the light and the target, then chooses the edit type.
3. **Mask:** for object edits, only the part that changes is masked. A look covers the whole frame.
4. **Change:** simple edits run in the sandbox. A video model is used only when needed, and only the changed area is placed back over the original frames.
5. **Check:** the result is compared with the original for movement, flicker, edges and skin tones.
6. **Deliver:** the edited file and a before/after side-by-side, at the original size. Clips keep their frame rate, length and audio.

If no change or palette is named, it treats the request as a look. It suggests a palette that suits the scene, shows the palette cards and asks which one to use.

## Using the skill

The skill is a single Markdown file of instructions for an AI agent. The agent needs a code sandbox, plus image and video editing tools. Looks also need a set of palette scripts and reference images, which are not included in this repo.

## Palettes

| # | Palette | Look | Best for |
|---|---|---|---|
| 1 | Teal & Orange | Warm skin, cool shadows, blockbuster look | Action, drama, people outdoors, city |
| 2 | Bleach Bypass | Silvery, harsh and gritty | War, sport, crime, rough streets |
| 3 | Golden Hour Travel | Warm golden sunlight, glowing skin, soft teal shadows | Travel, landscapes, nature, beaches, sunsets |
| 4 | Travel Reel | Teal skies, lush yellow-green land, crisp punchy colour | Daytime travel, mountains, forests, lakes, road trips |
| 5 | Blue Sunset | Cool blue dusk with a warm glowing sun | Evening beaches, city skylines at dusk, calm or romantic endings |
| 6 | Moody Noir | Dark, quiet and mysterious | Low-light interiors, night talks, suspense |
| 7 | Pastel Dream | Soft, airy and dreamy | Weddings, babies, flowers, food, fashion |
| 8 | Cold Thriller | Cold, tense and uneasy | Thrillers, rain, winter, night streets, offices |
| 9 | Vintage Film | Warm, faded and nostalgic | Family moments, vlogs, retro, memories |
| 10 | Neon Night | Electric, glowing city nights | Nightlife, city lights, music, gaming |

<details>
<summary>See the palette cards</summary>

![Example look of each palette](docs/palettes.jpg)

</details>

## Before and after

The original is on the left and the graded version is on the right.

| Run | Type | Result |
|---|---|---|
| [Diner portrait, Neon Night](runs/01_diner_neon_night) | Photo | <img src="docs/01.jpg" width="420" alt="Diner portrait before and after"> |
| [Wheat field walk, Golden Hour Travel](runs/02_golden_hour_travel_video) | Video | <img src="docs/02.jpg" width="420" alt="Wheat field before and after"> |
| [Hazy beach, preview test](runs/03_hazy_beach_photo) | Photo | <img src="docs/03.jpg" width="420" alt="Hazy beach before and after"> |
| [Beach photo, colour look](runs/04_beach_photo_look) | Photo | <img src="docs/04.jpg" width="420" alt="Beach photo before and after"> |
| [Wheat field walk, matched to a beach reference](runs/05_beach_reference_match) | Video | <img src="docs/05.jpg" width="420" alt="Wheat field matched to a beach reference, before and after"> |
| [Hill clip with people, Travel Reel](runs/06_hill_people_travel_reel) | Video | <img src="docs/06.jpg" width="420" alt="Hill clip in Travel Reel, before and after"> |
| [Hill clip, Teal & Orange](runs/07_hill_teal_orange) | Video | <img src="docs/07.jpg" width="420" alt="Hill clip in Teal and Orange, before and after"> |
| [Beach sunset, colour look](runs/08_beach_sunset_photo) | Photo | <img src="docs/08.jpg" width="420" alt="Beach sunset before and after"> |

## View the gallery

Download or clone the repo and open `index.html` in a browser. Photos have a drag slider, and videos sit side by side.

## Folder layout

```
skill/               the Miracle Edit skill file
index.html           before/after gallery
docs/                thumbnails used in this README
runs/<run name>/
  before/            original photo or clip
  after/             graded result
  side_by_side/      both in one frame (not in runs 07 and 08)
  preview/           palette grid, cards or check frames (not in run 07)
```
