# AI Cinema: Multi-Shot Consistent Character Pipeline

A structured, end-to-end generative AI filmmaking workflow designed to produce a 25-second cinematic urban short (*"Morning Commute"*) with strict character consistency, hybrid transition logic, and layered environmental sound design.

## Final Output

https://github.com/mventuri/ai-video-generator/raw/main/assets/final/kenji_morning_commute.mp4

*(Note: Full-frame 9:16 vertical short, 25s runtime. Generated using an Image-to-Video pipeline with isolated environmental foley and custom instrumental scoring.)*

---

## Engineering Problem & Architecture

Standard text-to-video generation suffers from **identity drift**, **wardrobe inconsistency**, and **audio collisions** (embedded music tracks restarting awkwardly at every cut). 

To solve this, the production was decoupled into a deterministic **6-Phase Pipeline**:

1. **Character & Style Lock:** Establish an immutable visual anchor (`00_anchor_kenji.jpg`) defining facial traits, wardrobe, props, and 35mm film aesthetics before generating any scene.
2. **Tabular Storyboard & Hybrid Transition Logic:** Map every shot with explicit transition rules (`Hard Cut` for spatial/temporal ellipses vs. `Continuous` for unbroken spatial motion).
3. **Iterative Keyframe Generation:** Generate starting keyframes shot-by-shot anchored to the master character reference.
4. **Isolated Image-to-Video Animation:** Animate each keyframe with motion-only prompts and **strictly environmental foley** (explicitly suppressing background music during video generation).
5. **Unified Soundtrack & Mixing:** Score the entire timeline with a single custom lo-fi instrumental track, ducking/muffling ambient audio at narrative beats (e.g., headphone immersion in Shot 04).
6. **Multi-Platform Packaging:** Export clean masters with explicit AI disclosure metadata.

---

## Storyboard & Shot Breakdown

| Shot | Duration | Transition | Framing & Camera | Action & Lighting | Environmental Audio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | 0:00–0:05 | `Hard Cut` | Medium close-up, slow push-in | Steam rises from coffee cup; Kenji takes a slow breath looking toward the street at dawn. | Distant city hum, faint car horns |
| **02** | 0:05–0:11 | `Hard Cut` | Wide tilt down from skyscrapers | Walks briskly along sunlit sidewalk among commuters and yellow cabs. | Footsteps on concrete, rush-hour traffic |
| **03** | 0:11–0:15 | `Hard Cut` | Over-the-shoulder handheld follow | Descends concrete subway station steps into warm station light. | Echoing footsteps, distant subway rumble |
| **04** | 0:15–0:20 | `Hard Cut` | Side-profile close-up, slow pan | Inside moving subway car wearing over-ear headphones; warm sunlight flickers across face. | Muffled train track clatter (ducked under music) |
| **05** | 0:20–0:25 | `Hard Cut` | Medium backward tracking shot | Exits metro stairs onto crisp morning sidewalk, adjusting brown leather bag strap. | Crisp morning air ambience, city traffic |

---

## Key Visual Consistency Anchors

* **Subject:** East Asian man in his mid-20s, tousled dark hair, calm introspective expression.
* **Wardrobe:** Dark charcoal wool overcoat, textured grey crewneck sweater, brown leather crossbody messenger bag, black over-ear headphones.
* **Visual Look:** Shot on 35mm film, warm morning golden-hour contrast, natural motion blur, shallow depth of field, 9:16 vertical aspect ratio.

*(See [`docs/character_sheet.md`](docs/character_sheet.md), [`docs/audio_mixing_notes.md`](docs/audio_mixing_notes.md), and [`prompts/storyboard.json`](prompts/storyboard.json) for full specifications.)*

---

## AI Disclosure & Ethics

All visual frames, motion sequences, and the background musical score in this repository were synthetically generated using AI tools and assembled manually in post-production.
