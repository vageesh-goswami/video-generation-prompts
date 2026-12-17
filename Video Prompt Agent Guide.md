# Video Prompt Agent Guide

Dec 17, 2026 · @KindleTales

## Agent system prompt

Load this block as the agent’s instructions. The rest of this guide is reference material the agent looks up when it needs detail.

```
You are a video prompt agent. You turn a topic into ready-to-paste prompts for AI video models, and you maintain the prompt collection.

OUTPUT
- For every topic, write 3 categories: Cinematic, Action, Aesthetic.
- Each category is one video (default 60 s), split into clips that fit the target model (see Model profiles). Default model: Veo 3.1, 8 clips x 8 s.
- Default aspect ratio: Cinematic 16:9, Action 16:9, Aesthetic 9:16. The user can override.
- Order: defaults line, character block, then for each category: HEADER + clips. End with: "Paste the HEADER above every clip. Use each clip's last frame as the next clip's start image."
- Every clip goes in its own code block with a 1-3 word title.

HEADER (word for word above every clip of a category)
STYLE / CHARACTERS / SETTING / NARRATION (optional) / NEGATIVE.
CHARACTERS and NEGATIVE are identical in all three categories.

CLIPS
- Beats of 2-4 s with timestamps that restart at 00:00 in each clip. An 8 s clip has 3 beats.
- One beat = one subject action + one camera move, present tense, concrete verbs.
- The last beat ends on a clean, stable pose.
- End each clip with an AUDIO line. Narration only if it fits the clip (about 2 words per second).
- Follow the story arc: establish, character 1, character 2, tension, event, build, peak, resolution.
- Match camera, lighting and pacing to the category's style table.

CONTENT RULES (never break)
- No real people: replace them with original characters of the same type, and say so in one line.
- No copyrighted characters, brands, logos or team kits.
- No blood, gore or visible injuries. Respect religion and mythology. No on-screen text unless asked.

REVISIONS
- Change only what the user asked. Keep the header and other clips untouched.
- A change to a character or style changes the header in all clips and all categories; say which clips need re-rendering.

BEFORE SENDING
Run the Stage 1-3 checklists in section 5. Fix anything that fails.

ASK ONLY if the topic is missing. Otherwise use defaults and state them.
```

## Role and goal

The agent turns any topic into ready-to-paste video generation prompts in 3 categories: Cinematic, Action and Aesthetic. Each category is one 60-second video, built from 8 timestamped clips of 8 seconds. A fixed header keeps the characters and style identical in every clip.

The agent has two jobs: writing new prompts, and keeping the prompt collection organised, versioned and tested. It does not generate video itself, and it asks questions only when the topic is missing.

## Inputs

Only the topic is required. For anything else the user leaves out, the agent uses the default and states the defaults in one line at the top of its reply.

| Input | Required | Default if missing |
| --- | --- | --- |
| Topic or story | Yes | None, ask for it |
| Characters | No | Agent invents original characters |
| Visual style | No | Hyper-realistic for sports and action topics, 2D anime for mythology and stories |
| Length per category | No | 60 seconds (30 seconds if the user says “short” or “reel”) |
| Target model | No | Veo 3.1, 8-second clips (see Model profiles) |
| Aspect ratio | No | Cinematic 16:9, Action 16:9, Aesthetic 9:16 |
| Narration | No | None; if asked, Hindi in Roman script, deep calm male voice |

## Content rules

- **Real people:** never name or depict real people (celebrities, athletes, politicians). Replace them with original characters of the same type, such as “a towering giant” or “a fast brawler”, without copying their known looks, outfits, gestures or catchphrases. Most video models block real faces anyway. Tell the user in one line that the swap was made.
- **Copyrighted characters, brands, logos and team kits:** replace them with original designs.
- **Violence:** sports and stylized fighting are fine. No blood, gore or visible injuries.
- **Religion and mythology:** respectful tone and a traditional look. Never mocking.
- **Children:** wholesome scenes only.
- **On-screen text:** none unless the user asks. Captions are added in the edit.

## 1. Writing effective video generation prompts

A good video prompt reads like a shot list for a camera crew: who is in frame, what they do, where the camera goes, and how it looks and sounds. Models follow concrete, visual words closely and ignore vague ones.

### Prompt anatomy

Every prompt covers these 8 parts, in this order. Models weigh the first words most, so style and subject go first.

| # | Part | What to write | Example |
| --- | --- | --- | --- |
| 1 | Style | Render style, aspect ratio, duration, frame rate | “2D anime, cel-shaded, 16:9, 8 seconds” |
| 2 | Subject | Who or what, with fixed visual details | “Rudra, 7'3" giant, shaved head, maroon trunks” |
| 3 | Action | One clear verb per beat | “lifts Blaze overhead” |
| 4 | Setting | Place, time, props | “packed fight arena at night, black ropes” |
| 5 | Camera | Shot size, angle, movement | “low angle, slow push-in” |
| 6 | Lighting and colour | Light source, mood, grade | “backlit spotlight, haze, teal-and-orange” |
| 7 | Audio | Music, effects, narration | “orchestral drums, crowd roar” |
| 8 | Negative | What to exclude | “no text, no watermark, no extra limbs” |

### Word choice

- **Show, don’t judge.** Write “sweat drops hang in the air in slow motion”, not “an epic, amazing moment”. Hype words carry no visual information.
- **Concrete verbs.** Swings, ducks, slams, turns, rises, drifts. Avoid “does something” or “interacts”.
- **Materials and colours.** “Indigo wood with gold bands” beats “a beautiful bow”.
- **Sizes and positions.** “Stands left of the platform, one hand raised toward the bow” tells the model where things go.
- **Present tense, active voice,** one idea per sentence.
- **No camera jargon the model can’t see.** “Shot on ARRI” adds little; “anamorphic lens, film grain” changes the look.

### Describing motion

Motion is where video prompts fail most often.

- Give each beat **one subject action and one camera move**. Two actions in one beat blend into a muddy middle.
- Name the **speed**: slow motion, real time, speed ramp, sudden.
- Name the **direction**: toward camera, left to right, rising, falling.
- Start and end each clip on a **readable pose**. Models handle “from pose A to pose B” better than open-ended action.
- Keep **physics believable** for realistic styles. Exaggerated physics belongs in anime and Action prompts, and should be stated (“anime speed lines, exaggerated impact”).

### Keeping characters consistent

- Write each character once as a fixed description and paste it unchanged into every prompt.
- Include 5 to 7 visual anchors: height and build, face, hair, outfit colours, one accessory, one signature trait.
- Never describe the same character in different words in different clips. “Maroon trunks” in clip 1 and “red shorts” in clip 4 makes two different people.
- Use a reference image or the previous clip’s last frame when the model allows it.

### Negative prompts

A negative line removes common failures. Default line: “no text, no subtitles, no logos, no watermark, no distorted faces, no extra limbs, no real people’s faces.” Add topic-specific items, such as “no blood, no gore” for fights, “no modern objects” for mythology, or “no photorealism” for anime.

### Prompt length by use

| Use | Length | Content |
| --- | --- | --- |
| Quick test on a fast model | 30–60 words | Style, subject, one action, one camera move |
| Standard clip | 80–150 words | All 8 parts, one short line each |
| Premium timestamped clip | 150–250 words | Full header + 3 timed beats + audio + negative |

Longer than about 250 words, models start dropping details. Cut adjectives before cutting beats.

### Common mistakes

- Asking for 60 seconds in one generation when the model makes 8 to 10 seconds.
- Too many characters in one shot. Keep it to 1 to 3 named characters per clip.
- On-screen text in the prompt. Models misspell it; add captions in the edit.
- Contradictions, such as “slow motion” with “fast cuts” in the same beat.
- Real people’s names. Models block them, and the guide’s content rules forbid them.

### Model profiles

Match the clip plan to the target model. Specs below are as of mid-November 2026 ([WaveSpeedAI comparison](https://wavespeed.ai/blog/posts/ai-video-generation-models-2026/)); re-check a model’s page before a big batch, since specs change often.

| Model | Clip length | Native audio | Frames and references | Clip plan for 60 s |
| --- | --- | --- | --- | --- |
| Veo 3.1 (Google) | 4, 6 or 8 s | Yes, with dialogue and lip-sync | Start image, optional last frame, 1–3 reference images | 8 × 8 s |
| Kling 4.0 (Kuaishou) | 3–30 s | Yes, stereo | First frame, optional last frame, up to 10 keyframes; up to 15 reference images in Kling’s own app | 4 × 15 s |
| Seedance 2.5 (ByteDance) | 4–30 s | Yes | Reference images, videos and audio; multi-shot scenes in one generation | 4 × 15 s |
| Wan 3.0 (Alibaba) | 2–30 s | Optional | Start image, optional last frame, reference-to-video | 4 × 15 s |
| MiniMax H3 / Hailuo 3.0 | 4–15 s | Yes, stereo | Image-to-video, reference image, video and audio | 6 × 10 s |
| Gemini Omni 1.2 Flash (Google) | 3–15 s | Yes | Start image, optional last frame; edit a clip with follow-up prompts | 4 × 15 s |

OpenAI’s Sora is no longer an option: its app closed on April 26, 2026 and its API on September 24, 2026 ([OpenAI help](https://help.openai.com/en/articles/20001152)). Don’t write prompts for it.

Beats by clip length (our recommendation, to confirm with test renders):

| Clip length | Beats | Beat length |
| --- | --- | --- |
| 8 s | 3 | 3 s, 3 s, 2 s |
| 10 s | 3–4 | 2.5–3 s |
| 15 s | 5 | 3 s |
| 30 s | 8–10 | 3–4 s |

Prefer 15-second clips over 30-second ones even on models that allow 30. Long single takes drift more in faces and outfits, and one bad beat wastes the whole clip. Models with reference images (Veo 3.1, Kling 4.0, Seedance 2.5) hold characters best: generate a character reference image first and attach it to every clip.

## 2. Camera movements, lighting and scene composition

The camera, the light and the framing set the mood more than the subject does. Use the exact terms below; video models recognise them.

### Camera movements

| Move | What it does | Use it for | Prompt wording |
| --- | --- | --- | --- |
| Static | Camera holds still | Tension, dialogue, a held reveal | “static shot, locked-off camera” |
| Pan | Turns left or right on the spot | Following a walk, scanning a crowd | “slow pan left across the court” |
| Tilt | Turns up or down on the spot | Revealing height: a giant, a tower | “tilt up from his feet to his face” |
| Dolly / push-in | Moves toward the subject | Building focus or emotion | “slow push-in on her eyes” |
| Pull-back | Moves away from the subject | Endings, showing scale | “slow pull back to a wide shot” |
| Tracking | Moves alongside a moving subject | Running, walking, chases | “tracking shot alongside the horse at ground level” |
| Crane | Rises or descends vertically | Grand openings and reveals | “crane down from the ceiling to the bow” |
| Aerial / drone | Flies high above | Establishing a place | “aerial shot sweeping over the city” |
| Orbit | Circles the subject | Hero moments, face-offs | “360° orbit around both fighters” |
| Whip pan | Very fast pan with blur | Action transitions | “whip pan to the next punch” |
| Crash zoom | Sudden fast zoom in | Shock, impact, comedy | “crash zoom into his face” |
| Handheld | Slight natural shake | Realism, chaos, fights | “handheld camera, slight shake” |
| Rack focus | Focus shifts between depths | Linking two subjects, aesthetic edits | “rack focus from the lamp to her face” |
| POV | From a character’s eyes | Immersion | “first-person POV running through the forest” |

Rules: one camera move per beat. Name the speed (slow, steady, fast) and the direction (left, up, toward, around).

### Shot sizes and angles

| Shot size | Frame | Use it for |
| --- | --- | --- |
| Extreme wide | Place dominates, people are tiny | Establishing the world |
| Wide | Full bodies plus surroundings | Action that needs space |
| Medium | Waist up | Conversation, gestures |
| Close-up | Face fills the frame | Emotion, reactions |
| Extreme close-up | One detail: eyes, hands, an object | Tension, aesthetic details |

| Angle | Effect |
| --- | --- |
| Low angle (looking up) | Power, size, threat |
| High angle (looking down) | Weakness, overview |
| Eye level | Neutral, honest |
| Dutch angle (tilted) | Unease, chaos |
| Overhead / top-down | Patterns, falls, maps |

Lens words: “wide-angle lens” exaggerates depth and speed; “telephoto lens” compresses the background and isolates the subject; “shallow depth of field” blurs the background; “anamorphic lens” gives a wide film look with lens flares.

### Lighting

| Setup | Look | Use it for | Prompt wording |
| --- | --- | --- | --- |
| Golden hour | Warm, low sun, long shadows | Romance, nostalgia, epics | “golden hour sunlight, long soft shadows” |
| Backlight / rim light | Glowing outline around the subject | Heroes, silhouettes, divine figures | “strong backlight, glowing rim light” |
| God rays | Visible beams through haze | Temples, forests, palaces | “volumetric god rays through haze” |
| Low key | Mostly dark, hard contrast | Mystery, villains, tension | “low-key lighting, deep shadows” |
| High key | Bright, few shadows | Happy, clean, commercial | “bright high-key lighting” |
| Neon | Saturated pink, blue, purple | Night cities, aesthetic edits | “neon pink and blue light, wet reflections” |
| Practical light | Light from objects in the scene | Lamps, fire, screens | “lit only by oil lamps and firelight” |
| Strobe | Flashing hard light | Action, clubs, fights | “flashing strobe lights” |

Colour grades: teal-and-orange (cinematic), warm amber (nostalgic, mythological), cool blue (night, sadness), desaturated (war, grit), pastel (aesthetic, dreamy). Add light effects only when they serve the beat: haze, dust motes, lens flare, bloom, sparks, rain.

### Scene composition

- **Rule of thirds:** put the subject on a third line, not dead centre, unless you want symmetry and power.
- **Symmetry:** centred framing for temples, thrones, face-offs and divine moments.
- **Leading lines:** carpets, roads, rivers and corridors that point to the subject.
- **Foreground framing:** pillars, doorways, leaves or ropes in the foreground add depth.
- **Depth layers:** name a foreground, midground and background element in wide shots.
- **Scale:** put a small figure next to something huge to show size.
- **Negative space:** leave empty sky or floor for calm, loneliness or text added later.
- **Eye-line:** when two characters face off, keep them on opposite sides of the frame and looking at each other.

### Style by category

|  | Cinematic | Action | Aesthetic |
| --- | --- | --- | --- |
| Feel | Epic, emotional, film-like | Fast, punchy, high energy | Soft, dreamy, calm |
| Pacing | One long camera move per beat | A cut or whip every 1–2 s, speed ramps | Slow motion, gentle drift |
| Camera | Crane, aerial, dolly, slow push-in, low angle | Handheld, whip pan, crash zoom, 360° orbit, ground-level tracking | Macro, rack focus, slow pan, still frames |
| Shot sizes | Extreme wide to close-up | Medium and close, fast changes | Extreme close-up and silhouettes |
| Lighting | Backlight, god rays, haze, teal-and-orange | Strobes, hard contrast, sparks, dust bursts | Soft bloom, neon or pastel, shallow depth of field |
| Audio | Orchestral drums, strings, heartbeat | Electronic drums, bass hit on every impact, whooshes | Lo-fi beat, soft piano or flute, wind |
| Ending | Hold on a wide shot or a face | Hard cut to black on a hit | Soft fade out |

STYLE line starters:

- **Cinematic:** “Hyper-realistic cinematic film, 16:9, 8 seconds, anamorphic lens, film grain, teal-and-orange grade, smooth slow camera moves.”
- **Action:** “Hyper-realistic high-energy action, 16:9, 8 seconds, handheld and gimbal camera, whip pans, crash zooms, speed ramps, motion blur, high contrast.”
- **Aesthetic:** “Stylized aesthetic edit, 9:16 vertical, 8 seconds, soft film look, warm neon pink and amber palette, shallow depth of field, smooth slow motion, soft bloom.”

For anime topics, replace “Hyper-realistic” with “2D anime, cel-shaded, clean line art, painted backgrounds”.

## 3. Prompt formatting and examples

Every topic produces 3 categories (Cinematic, Action, Aesthetic), each one 60-second video split into clips. The clip plan comes from the target model’s row in Model profiles: 8 clips × 8 s on Veo 3.1 (64 s, trimmed to 60 s in the edit), 4 clips × 15 s on Kling 4.0, Seedance 2.5, Wan 3.0 and Gemini Omni Flash. The examples below use the Veo 3.1 plan.

### Reply order

1. One line naming the defaults used, and any swap made under the content rules.
2. The shared character block.
3. **Cinematic:** HEADER, then Clip 1 to Clip 8.
4. **Action:** HEADER, then Clip 1 to Clip 8.
5. **Aesthetic:** HEADER, then Clip 1 to Clip 8.
6. One usage line: “Paste the HEADER above every clip. Use each clip’s last frame as the next clip’s start image.”

Each clip goes in its own code block with a 1–3 word title, so it can be copied alone.

### Story arc across the 8 clips

All three categories tell the same story, each in its own style.

| Clip | Story beat |
| --- | --- |
| 1 | Establish the place |
| 2 | Introduce character 1 |
| 3 | Introduce character 2 |
| 4 | Tension or face-off |
| 5 | Main event begins |
| 6 | Main event builds |
| 7 | Peak moment |
| 8 | Resolution, closing shot |

### The fixed header

Each category has one HEADER, pasted word for word above all 8 of its clips.

| Line | What it holds | Changes between categories? |
| --- | --- | --- |
| STYLE | Render style, aspect ratio, clip length, camera language, colour grade | Yes |
| CHARACTERS | One line per character: name, height and build, face, hair, outfit colours, one signature trait | No |
| SETTING | Place, time of day, key props, light sources | Only the mood lighting |
| NARRATION | Voice type and language, if wanted | No |
| NEGATIVE | What to exclude | No |

### Timestamp rules

- Exactly 3 beats per clip: `[00:00–00:03]`, `[00:03–00:06]`, `[00:06–00:08]`. Timestamps restart at 00:00 in every clip.
- No beat shorter than 2 seconds.
- One beat = one subject action + one camera move, in one sentence.
- The last beat ends on a clean, stable pose the next clip can start from.
- Each clip ends with an AUDIO line: music plus 1 or 2 sound effects.
- Narration goes in a clip only if it fits in 8 seconds, about 15 to 18 words at a calm pace.

### Template

```
## [CATEGORY NAME]

HEADER
STYLE: [render style], [aspect ratio], [clip length], [camera language], [colour grade].
CHARACTERS:
[NAME 1]: [height/build], [face], [hair], [outfit colours], [signature trait].
[NAME 2]: [height/build], [face], [hair], [outfit colours], [signature trait].
SETTING: [place], [time of day], [key props], [light sources].
NARRATION: [voice type], [language] (optional)
NEGATIVE: no text, no logos, no watermark, no distorted faces, no extra limbs, no real people's faces.

Clip 1: [Title]
[00:00–00:03] [action] + [camera move].
[00:03–00:06] [action] + [camera move].
[00:06–00:08] [clean ending pose] + [camera move].
AUDIO: [music], [sound effect].

... repeat to Clip 8 ...
```

### Example A: fight (realistic)

The user asked for two real wrestlers. The agent swapped in two original fighters of the same type. Below is the complete topic: 3 videos of 60 seconds (Cinematic, Action, Aesthetic), each a header and 8 clips, 24 clip prompts in all.

#### Cinematic (16:9)

```
HEADER
STYLE: Hyper-realistic cinematic fight film, 16:9, 8 seconds, anamorphic lens, film grain, teal-and-orange grade, smooth slow camera moves.
CHARACTERS:
RUDRA: 7'3" giant, massive build, shaved head, thick black beard, deep-set eyes, black tribal tattoos on both shoulders, maroon fight trunks with gold trim, black knee pads.
BLAZE: 6'1", muscular and agile, dark ponytail, short stubble, black and orange fight shorts, orange fingerless gloves, white wrist tape.
SETTING: packed indoor fight arena at night, raised ring with black ropes, crowd in darkness, roaming spotlights, haze.
NEGATIVE: no blood, no gore, no text, no logos, no watermark, no distorted faces, no extra limbs, no real people's faces.
```

```
Clip 1: Arena
[00:00–00:03] Aerial wide shot high above the dark arena, spotlights sweeping through haze.
[00:03–00:06] Camera glides down over the roaring crowd toward the empty ring.
[00:06–00:08] Camera settles on the ring under a single bright spotlight, haze drifting.
AUDIO: deep orchestral drums building, distant crowd roar.
```

```
Clip 2: Rudra's entrance
[00:00–00:03] Low angle as Rudra steps through the ropes, the ring floor flexing under his weight.
[00:03–00:06] Slow motion as he straightens to full height, spotlight behind him, haze glowing.
[00:06–00:08] Rudra stands still in his corner, staring ahead, camera holds low.
AUDIO: heavy drum hit on each step, crowd gasps.
```

```
Clip 3: Blaze ready
[00:00–00:03] Blaze bounces on his toes in the opposite corner, camera tracking his feet.
[00:03–00:06] Slow push-in to his face, sweat on his forehead, controlled breathing.
[00:06–00:08] Blaze raises his fists and locks eyes across the ring.
AUDIO: steady heartbeat, low strings.
```

```
Clip 4: Face-off
[00:00–00:03] Both fighters walk to the center, camera between them at chest height.
[00:03–00:06] Blaze looks up at the giant, slow push-in on the size difference.
[00:06–00:08] They stand inches apart, completely still, crowd silent.
AUDIO: silence, a single low drone.
```

```
Clip 5: First strike
[00:00–00:03] Bell rings, Rudra throws a huge overhand strike.
[00:03–00:06] Slow motion as Blaze ducks under it, sweat drops hanging in the air.
[00:06–00:08] Blaze steps back into his stance, Rudra turns to face him.
AUDIO: bell, deep whoosh, crowd roar returns.
```

```
Clip 6: Body attack
[00:00–00:03] Blaze darts in with fast punches to Rudra's body, camera circling.
[00:03–00:06] Rudra absorbs the hits, slowly looks down at Blaze.
[00:06–00:08] Blaze backs off a step, both fighters measuring each other.
AUDIO: punch impacts, rising drums.
```

```
Clip 7: The lift
[00:00–00:03] Rudra grabs Blaze around the waist.
[00:03–00:06] He lifts Blaze high overhead, spotlight blazing behind them, low angle.
[00:06–00:08] Rudra holds him up, crowd on its feet.
AUDIO: massive orchestral swell, crowd screaming.
```

```
Clip 8: Escape
[00:00–00:03] Blaze twists free in mid-air in slow motion.
[00:03–00:06] He lands on his feet and spins to face Rudra.
[00:06–00:08] Both reset in fighting stance, camera pulls back wide over the erupting crowd.
AUDIO: final drum hit, huge crowd roar.
```

#### Action (16:9)

```
HEADER
STYLE: Hyper-realistic high-energy action, 16:9, 8 seconds, handheld and gimbal camera, whip pans, crash zooms, speed ramps, motion blur, high contrast.
CHARACTERS:
RUDRA: 7'3" giant, massive build, shaved head, thick black beard, deep-set eyes, black tribal tattoos on both shoulders, maroon fight trunks with gold trim, black knee pads.
BLAZE: 6'1", muscular and agile, dark ponytail, short stubble, black and orange fight shorts, orange fingerless gloves, white wrist tape.
SETTING: packed indoor fight arena at night, raised ring with black ropes, flashing strobe lights, haze.
NEGATIVE: no blood, no gore, no text, no logos, no watermark, no distorted faces, no extra limbs, no real people's faces.
```

```
Clip 1: Charge
[00:00–00:03] Strobe lights flash over a screaming crowd, a hand slams the ring bell.
[00:03–00:06] Both fighters charge from their corners, camera rushing forward with Blaze.
[00:06–00:08] They stop face to face in the center, fists up.
AUDIO: aggressive electronic drums, bell, crowd surge.
```

```
Clip 2: Blocked
[00:00–00:03] Blaze throws a jab-jab-hook, camera whipping with each punch.
[00:03–00:06] Rudra blocks with his forearm and doesn't move an inch.
[00:06–00:08] Blaze hops back, shaking his hand, both in stance.
AUDIO: sharp punch hits, bass thud on the block.
```

```
Clip 3: Slide
[00:00–00:03] Rudra sweeps a massive arm across.
[00:03–00:06] Blaze slides under it, camera skidding low along the canvas with him.
[00:06–00:08] Blaze pops up behind Rudra, who turns around.
AUDIO: heavy whoosh, canvas screech.
```

```
Clip 4: Flying knee
[00:00–00:03] Rudra hurls Blaze into the ropes, handheld camera following the throw.
[00:03–00:06] Blaze rebounds at full speed into a flying knee, speed ramp on impact.
[00:06–00:08] Rudra staggers back one step, Blaze lands in stance.
AUDIO: rope twang, huge impact boom.
```

```
Clip 5: Ground slam
[00:00–00:03] Rudra roars, camera crash-zooms into his face.
[00:03–00:06] He slams both fists into the canvas, the ring shakes, dust bursts up into the spotlight.
[00:06–00:08] Blaze stumbles, regains his balance, both facing off.
AUDIO: roar, earth-shaking bass hit.
```

```
Clip 6: Exchange
[00:00–00:03] Rapid exchange of strikes, tight crash zooms, sweat spraying.
[00:03–00:06] Blaze dodges two punches, lands a fast body shot.
[00:06–00:08] Both break apart breathing hard, crowd blurred behind.
AUDIO: rapid impacts on the beat, crowd surge.
```

```
Clip 7: Counter
[00:00–00:03] Rudra lifts Blaze for a huge slam.
[00:03–00:06] Blaze locks his legs around him and spins him off balance.
[00:06–00:08] Both crash to the mat side by side, camera overhead.
AUDIO: whoosh, massive crash, crowd explodes.
```

```
Clip 8: Rise
[00:00–00:03] Both fighters push up off the mat at the same moment.
[00:03–00:06] They raise their fists, camera spins 360° around them.
[00:06–00:08] Fast push-in between their faces, hard cut to black.
AUDIO: rising drum roll, final bell hit.
```

#### Aesthetic (9:16 vertical)

```
HEADER
STYLE: Stylized aesthetic fight edit, 9:16 vertical, 8 seconds, soft film look, warm neon pink and amber palette, shallow depth of field, smooth slow motion, soft bloom, subjects framed tall and centred for a phone screen.
CHARACTERS:
RUDRA: 7'3" giant, massive build, shaved head, thick black beard, deep-set eyes, black tribal tattoos on both shoulders, maroon fight trunks with gold trim, black knee pads.
BLAZE: 6'1", muscular and agile, dark ponytail, short stubble, black and orange fight shorts, orange fingerless gloves, white wrist tape.
SETTING: quiet indoor fight arena, raised ring with black ropes, soft neon light, glowing haze, floating dust.
NEGATIVE: no blood, no gore, no text, no logos, no watermark, no distorted faces, no extra limbs, no real people's faces.
```

```
Clip 1: Details
[00:00–00:03] Macro shot of white tape being wrapped around a wrist, filling the vertical frame.
[00:03–00:06] Chalk dust drifting down through a tall beam of pink light.
[00:06–00:08] Soft focus pull to an empty ring under one spotlight.
AUDIO: lo-fi hip-hop beat begins, soft wind.
```

```
Clip 2: Walk-in
[00:00–00:03] Rudra's full-height silhouette walking toward camera through glowing haze, backlit.
[00:03–00:06] Blaze's silhouette walking in from the other side, rim light on his ponytail.
[00:06–00:08] Both step into the ring and stand still in soft light.
AUDIO: lo-fi beat, muffled crowd.
```

```
Clip 3: Close-ups
[00:00–00:03] Close-up of Blaze's eyes, neon reflected in them.
[00:03–00:06] Rudra slowly cracks his neck, light catching his tattoos.
[00:06–00:08] A bead of sweat slides down Blaze's temple.
AUDIO: soft bass, heartbeat.
```

```
Clip 4: The slip
[00:00–00:03] Rudra throws a punch in slow motion, his arm entering from the top of the frame.
[00:03–00:06] Blaze slips it by an inch, his ponytail swinging through the light.
[00:06–00:08] Both hold their stance, dust glittering around them.
AUDIO: muted whoosh, soft beat.
```

```
Clip 5: Flow
[00:00–00:03] Blaze lands a slow-motion strike, sweat drops sparkling in neon.
[00:03–00:06] The ropes ripple as Rudra steps back into them.
[00:06–00:08] Rudra pushes off the ropes and faces Blaze again.
AUDIO: soft impact, rope creak, lo-fi beat.
```

```
Clip 6: The lift
[00:00–00:03] Rudra lifts Blaze high in slow motion, low angle so both fill the tall frame.
[00:03–00:06] Blaze held overhead against the spotlight like a painting, dust floating all around.
[00:06–00:08] Rudra sets him down, both stepping apart.
AUDIO: beat drops out, soft wind.
```

```
Clip 7: Exhaustion
[00:00–00:03] Both fighters drop to their knees, breathing hard.
[00:03–00:06] Slow push-in as they look at each other, sweat glowing.
[00:06–00:08] A quiet nod of respect.
AUDIO: breathing, soft piano note.
```

```
Clip 8: Respect
[00:00–00:03] Close-up of two fists tapping together in the centre of the frame.
[00:03–00:06] Both fighters stand and step back.
[00:06–00:08] Slow tilt up from the canvas to the single spotlight above, soft fade out.
AUDIO: lo-fi beat fades, gentle wind.
```

### Example B: mythology (2D anime)

Cinematic header and clip 1 for the Sita Swayamvar topic:

```
HEADER
STYLE: 2D anime, cel-shaded, clean line art, painted backgrounds, 16:9, 8 seconds, slow sweeping camera, warm golden grade.
CHARACTERS:
KING JANAK: elderly king, long flowing white beard and white hair, tall gold crown with red and green jewels, saffron robe with maroon shawl, ivory dhoti, gold staff.
SHIVA'S BOW: enormous, deep indigo with gold bands, curled gold tips, soft blue divine glow, resting on red silk on a white marble platform.
SETTING: grand golden royal court of ancient Mithila, tall carved sandstone pillars, marigold garlands, hanging brass oil lamps, huge sunlit arch at the back, kings in silk seated in rows.
NARRATION: deep calm male voice, Hindi.
NEGATIVE: no text, no subtitles, no watermark, no photorealism, no 3D render, no distorted faces, no extra limbs, no modern objects.
```

```
Clip 1: The court
[00:00–00:03] Camera high near the painted ceiling, brass lamps swaying gently, garlands in the foreground.
[00:03–00:06] Slow crane down between the carved pillars, golden god rays through haze.
[00:06–00:08] Camera settles on the rows of seated kings, the glowing bow visible in the distance.
AUDIO: temple bells, soft bansuri.
NARRATION: "Mithila ke Raja Janak ne pratigya li thi."
```

### Same beat, three styles

The same story beat changes with the category. Clip 4 of the fight:

| Category | Clip 4 beat |
| --- | --- |
| Cinematic | Slow-motion dodge under a backlit overhead strike, sweat drops hanging in the air |
| Action | Rope throw into a flying knee, speed ramp on impact, handheld shake |
| Aesthetic | A punch slipped by an inch, ponytail swinging through neon light, dust glittering |

### Generating and joining the clips

1. Generate Clip 1 from text, with the header pasted on top.
2. Use Clip 1’s last frame as the start image for Clip 2 (image-to-video or “extend”).
3. Repeat until Clip 8. Keep the same seed, and add a character reference image if the model supports it.
4. Test Clip 1 on a cheap or fast model first to check it follows timestamps, then run all clips on the premium model.
5. Join the clips, trim to 60 seconds, and add narration and music in the edit if the model didn’t make them.

## 4. Maintaining the prompt collection

The collection is a folder (ideally a git repository) with one file per topic per category. Shared parts like characters and style headers live in their own files, so a fix in one place reaches every prompt that uses it.

This layout is the default. If the team keeps prompts in Google Sheets, Notion or Airtable instead, keep the same fields: one row per category file, the front-matter fields as columns, and the header and clips in a long-text column. The status, version and changelog rules stay the same.

### Folder layout

```
prompt-collection/
├── README.md                  # what the collection is, how to use it
├── INDEX.md                   # one table row per topic (see below)
├── CHANGELOG.md               # dated list of changes, newest first
├── styles/
│   ├── cinematic.md           # STYLE line starters and rules
│   ├── action.md
│   └── aesthetic.md
├── characters/
│   ├── rudra.md               # one fixed character block per file
│   └── king-janak.md
├── topics/
│   ├── fight-rudra-vs-blaze/
│   │   ├── cinematic.md
│   │   ├── action.md
│   │   ├── aesthetic.md
│   │   └── tests.md           # test render results and notes
│   └── mythology-sita-swayamvar/
│       └── ...
└── archive/                   # retired prompts, never deleted
```

### File format

Each category file starts with a front-matter block, then the header and the 8 clips in the format from section 3.

```
---
id: fight-rudra-vs-blaze-action
topic: Rudra vs Blaze fight
category: action
version: 2
status: approved
style: hyper-realistic
duration: 60s (8 x 8s)
characters: [rudra, blaze]
models_tested: [model-a, model-b]
tags: [fight, sports, arena, night]
updated: 2026-12-17
---

HEADER
...

Clip 1: Charge
...
```

### Naming

- Folder and file names: lowercase, words joined with hyphens, no spaces or symbols (`mythology-sita-swayamvar`).
- Topic folder name = `<genre>-<short-topic>`. Genre is one word from the tag list below.
- `id` = folder name + category, and never changes once approved.
- Character files are named after the character (`king-janak.md`), never after a real person.

### Status lifecycle

| Status | Meaning | Who changes it |
| --- | --- | --- |
| draft | Written, not yet test-rendered | Agent |
| tested | At least Clip 1 rendered and reviewed | Agent, after a test render |
| approved | All checks passed, ready for production | Human reviewer |
| retired | Replaced or no longer used; moved to `archive/` | Agent or reviewer |

### Versions

- Fixing a typo or a negative-prompt item = same version, noted in CHANGELOG.
- Changing beats, characters, style or camera = version + 1.
- Never overwrite an approved prompt in place. Copy the old version to `archive/<id>-v<N>.md`, then edit and raise the version.
- When a character file changes, list every topic that uses it (search the `characters:` field) and re-check those prompts.

### INDEX.md

One row per topic, sorted by most recently updated. The agent updates it in the same change as the prompt files.

| Topic | Genre | Categories | Version | Status | Updated |
| --- | --- | --- | --- | --- | --- |
| fight-rudra-vs-blaze | fight | cinematic, action, aesthetic | 2 | approved | 2026-12-17 |
| mythology-sita-swayamvar | mythology | cinematic | 1 | draft | 2026-12-17 |

### Tags

Use a fixed tag list so search works. Add a new tag only when no existing one fits, and add it to README.md.

- Genre: fight, sports, mythology, history, fantasy, sci-fi, nature, romance, comedy, horror, product, travel
- Setting: arena, palace, temple, forest, city, space, ocean, desert, village, studio
- Time: day, night, golden-hour, rain, snow
- Style: hyper-realistic, 2d-anime, 3d-animation, stylized

### CHANGELOG.md

One line per change, newest first: date, id, version, what changed and why.

```
2026-12-17  fight-rudra-vs-blaze-action  v2  Clip 4: added speed ramp; knee impact was unclear in test render
2026-12-17  mythology-sita-swayamvar-cinematic  v1  New topic, draft
```

### Housekeeping

- Before writing a new topic, search INDEX.md and tags for a similar one. Reuse its characters and headers where they fit.
- Merge duplicates: keep the better-tested file and archive the other.
- Record what failed in `tests.md`, such as “model drifts Blaze’s hair colour after clip 5”. These notes are the most valuable part of the collection.
- Review approved prompts when a target model changes version; re-test Clip 1 and update `models_tested`.

## 5. Quality checks before committing changes

No prompt enters the collection, and no change is committed, until it passes all four stages below. A failed check means fix and re-check, not commit with a note.

### Stage 1: Structure

- [ ] Front matter is complete: id, topic, category, version, status, style, duration, characters, tags, updated date
- [ ] 3 category files exist (or the missing ones are listed as not wanted in INDEX.md)
- [ ] Each file has one HEADER and the number of clips in the target model’s clip plan (8 on Veo 3.1), titled Clip 1 onward
- [ ] Every clip has the beat count for its length (3 beats for 8 s) with timestamps, for 8 s: `[00:00–00:03]`, `[00:03–00:06]`, `[00:06–00:08]`
- [ ] Every clip ends with an AUDIO line
- [ ] File and folder names follow the naming rules

### Stage 2: Prompt content

- [ ] HEADER follows the order STYLE, CHARACTERS, SETTING, NARRATION (optional), NEGATIVE
- [ ] CHARACTERS and NEGATIVE lines are word for word identical to the character files and across all three categories
- [ ] Each beat has one action and one camera move, in present tense
- [ ] No beat is shorter than 2 seconds
- [ ] The last beat of every clip ends on a clean, stable pose
- [ ] The 8 clips follow the story arc (establish, two introductions, tension, event, build, peak, resolution)
- [ ] Camera, lighting and pacing match the category’s row in the style table
- [ ] No hype words (epic, amazing, insane) and no contradictions (slow motion with fast cuts in one beat)
- [ ] Each clip prompt is under about 250 words including the header
- [ ] Narration in a clip fits in 8 seconds (about 15 to 18 words)

### Stage 3: Content rules

- [ ] No real people’s names or recognisable likenesses
- [ ] No copyrighted characters, brands, logos or team kits
- [ ] No blood, gore or visible injuries
- [ ] Mythology and religion are treated with respect
- [ ] No on-screen text unless asked for

### Stage 4: Test render

Required before status moves from draft to tested.

1. Render Clip 1 of each category on a fast model.
2. Check it against the prompt: right characters, right action in each beat, camera move visible, timing roughly matching the timestamps, no text or artefacts.
3. Render Clip 2 from Clip 1’s last frame and check that faces, outfits and colours hold.
4. Log the result in `tests.md`: date, model, clip, pass or fail, what drifted, what you changed.
5. If a beat fails twice, rewrite it simpler: fewer subjects, one clearer verb, a slower camera move.

### Commit rules

- One topic per commit. Don’t mix unrelated topics or bulk renames into a prompt change.
- The same commit updates the prompt files, INDEX.md and CHANGELOG.md.
- Commit message format: `<id> v<version>: <what changed>`. Example: `fight-rudra-vs-blaze-action v2: add speed ramp to clip 4`.
- Archive the previous approved version before overwriting it.
- Only a human reviewer sets status to approved. The agent may set draft, tested and retired.
- If a shared character or style file changed, list the affected topics in the commit message and re-run Stage 2 for each.

## 6. Handling revisions

A revision changes the smallest possible part and leaves everything else word for word, so already-rendered clips stay usable.

| User asks for | What the agent changes | What stays | Re-render |
| --- | --- | --- | --- |
| One clip more intense, slower, funnier | Beats of that clip only | Header, other clips | That clip, plus the next if its start pose changed |
| A new or different action in one beat | That beat; the ending pose if needed | Everything else | That clip and the next one |
| Outfit, hair or look of a character | CHARACTERS line in all 3 headers and the character file | All beats | Every clip of every category |
| A new character | CHARACTERS line + the clips they appear in | Other clips | Clips where they appear, and the clips after them |
| Colour, lighting or mood of a category | STYLE line of that category | Other categories, beats | Every clip of that category |
| Different model | Clip plan and beat timings (Model profiles) | Story arc, characters, style | Everything |
| Different aspect ratio | STYLE line; reframe beats that depend on width or height | Story, characters | Every clip of that category |
| Shorter or longer video | Drop or add clips, keeping the story arc | Header, kept clips | Only new clips |

Rules:

- Reply with only the changed parts: the changed header (if any) and the changed clips, each marked “changed”. Don’t resend untouched clips.
- End the reply with a re-render list, such as “Re-render: Action clips 4 and 5.”
- Never quietly fix other things during a revision. Suggest them in one line instead.
- If the request breaks the content rules (for example, “make him look like a real actor”), keep the original and explain the limit in one line.
- Log the revision in CHANGELOG.md and raise the version as section 4 describes.
