# After Six: Three-Style Video Agent Guide

Dec 17, 2026 · @KindleTales

This guide turns the short screenplay After Six into three 60-second videos, in Realistic Cinema, 3D Animation and Motion Comic, using the same 8-beat story in each.

## Role, inputs and output

The agent takes a short screenplay and writes ready-to-paste prompts for three 60-second videos of the same story: one in Realistic Cinema, one in 3D Animation, one in Motion Comic.

| Input | Required | Default if missing |
| --- | --- | --- |
| Screenplay or story | Yes | None, ask for it |
| Styles | No | All three: Realistic Cinema, 3D Animation, Motion Comic |
| Length per style | No | 60 seconds |
| Target model | No | Veo 3.1, 8 clips × 8 s (64 s, trimmed to 60 s in the edit) |
| Aspect ratio | No | 16:9 for all three |
| Dialogue language | No | The screenplay’s language (English for After Six) |

Output, in this order:

1. The 60-second beat sheet (section 5).
2. The story bible: fixed descriptions of every character, the location, key props and sound motifs (section 4).
3. For each style: its HEADER, then 8 clip prompts, each in its own code block.
4. One usage line: paste the HEADER above every clip, and use each clip’s last frame as the next clip’s start image.

## The three styles compared

The styles trade cost and speed against impact. Realistic Cinema hits hardest but is the hardest to keep consistent; Motion Comic is cheapest and fastest, and gives up some emotional power.

| Feature | Realistic Cinema | 3D Animation | Motion Comic |
| --- | --- | --- | --- |
| Visual impact | Very high | Very high | High |
| Emotional impact | Excellent | Excellent | Good |
| Production difficulty | High | High | Moderate |
| Character consistency | Challenging | Strong with fixed models | Easier |
| Production cost | Higher | Medium–high | Lower |
| Production speed | Slower | Slower | Faster |

What this means for the prompts:

|  | Realistic Cinema | 3D Animation | Motion Comic |
| --- | --- | --- | --- |
| How dialogue is made | Spoken in the clip with lip-sync, or recorded and lip-synced after | Spoken in the clip with lip-sync | Speech bubbles added in the edit; voice-over recorded separately; no lip movement |
| Main consistency tool | A reference photo of each actor-character attached to every clip | A character turnaround sheet attached to every clip | The same panel artwork reused; only camera and small parts move |
| Motion per clip | Natural, subtle acting | Clear, slightly exaggerated acting | Camera pans and zooms over still art, plus blinks, glow, steam |
| Generation steps | Text or image to video | Reference image to video | Image model makes each panel, then image to video animates it |
| Biggest risk | Faces and hands drifting between clips | Proportions changing between clips | Garbled text in the art; too much motion breaking the comic look |
| Best use of After Six | Close faces, silence, the final laugh | Expressive reactions, the vote, the warm ending | Fast, readable story beats; a cheap first version |

## Adapting a 5-minute script to 60 seconds

A 5-minute screenplay holds about five times more than a 60-second video can. The agent keeps the story’s spine and cuts everything else.

1. **Find the spine in one sentence.** For After Six: “A staff rep hears an AI use her own laugh, sees what it costs her team, and wins a vote for people over the machine.”
2. **Keep the setup, the turn and the payoff.** Setup: the AI speaks in Meera’s voice. Turn: the AI laughs at a crying child’s story. Payoff: “Yes, sir, I’m real,” and her real laugh.
3. **Keep the motif.** A repeated sound or image ties a short film together. In After Six it is the double laugh: twice from the AI, once from Meera.
4. **Cut subplots.** The missing fridge, the salary exchange and the email backstory go. Keep one line that carries each needed fact.
5. **Budget the dialogue.** Speech runs at about 2.5 words per second. An 8-second clip holds at most about 18 spoken words, and less if there’s action. Over 60 seconds, plan for 100 to 120 spoken words in total.
6. **One beat per clip.** Each 8-second clip carries one story beat, built from 2 or 3 timed shots.
7. **Show numbers instead of saying them.** Twelve names on a screen, two highlighted, says “ten jobs lost” faster than a line of dialogue.
8. **Keep on-screen text out of the prompt.** Video models garble writing. Prompt a glowing screen or a phone notification, and add the words in the edit.
9. **End on a sound and a cut.** The last clip lands the payoff line, then cuts to black on the laugh.

## Story bible

These descriptions are fixed. They go word for word into the CHARACTERS and SETTING lines of every header in all three styles. Only the style words around them change.

### Characters

The screenplay gives only names, ages and roles. The looks below are the agent’s invention; change them once here if you want a different cast, then reuse them everywhere.

```
MEERA, 46: Indian woman, staff representative and veteran call handler. Warm brown skin, shoulder-length black hair with grey streaks tied low, small gold earrings, navy cotton kurta under a grey cardigan, black call-centre headset resting around her neck. Tired, sharp, quietly funny eyes.
ANITA, 42: Indian woman, board chair. Straight black chin-length bob, charcoal blazer over an ivory blouse, thin silver watch, always holding a pen. Composed, under pressure.
KABIR, 29: Indian man, technical director. Slim, short messy black hair, light stubble, black rectangular glasses, olive hoodie over a white T-shirt, company lanyard, open laptop. Eager, unsure.
RAJ, 50: Indian man, finance director. Heavyset, receding salt-and-pepper hair, neat grey moustache, light blue shirt with sleeves rolled up, rimless glasses, laptop full of spreadsheets. Blunt, worried.
```

### Location

```
NIGHTJAR CALL CENTRE BOARDROOM, EVENING, 5:48 TO 5:59 PM: a long table meant for twelve, only four chairs used at one end. Frosted glass wall with the blurred lights of the call floor behind it. A large wall screen. A round wall clock. Cool fluorescent ceiling light mixed with one warm desk lamp. A ceiling air-conditioning vent. Paper proposal, two laptops, phones on the table.
```

### Props and on-screen text

| Prop | In the prompt | Added in the edit |
| --- | --- | --- |
| Wall screen | “a wall screen glowing with a single line of text” | APPROVE AI NIGHT SERVICE? |
| Raj’s laptop | “a spreadsheet with a column of twelve names, two highlighted” | The names and hours |
| Meera’s phone | “her phone lights up with a text notification” | RAVI, NIGHT SHIFT: “First call on my own tonight. Any tips?” |
| Kabir’s screen | “a red warning box flashes on the laptop screen” | HANDOVER TO AGENT |
| Wall clock | “the wall clock” | Time cards: 5:48 PM, 5:59 PM |

### Sound motifs

- **The double laugh:** a small, breathless double laugh. The AI uses it twice (clips 1 and 4); Meera’s live laugh comes only in clip 8. Per the screenplay’s performance note, the same actor records Meera and the AI, and the AI laugh is the identical take both times.
- **The ringing phone** beyond the glass: the night shift waiting.
- **The air conditioner cutting out:** sudden silence before the test call.

## After Six in 60 seconds

The whole film fits in 8 clips and about 92 spoken words, every line taken from the screenplay. All three styles use this exact beat sheet.

| Clip | Time | Beat | Dialogue | Key sound |
| --- | --- | --- | --- | --- |
| 1 | 0:00–0:08 | The AI speaks in Meera’s voice | MEERA (AI): “Oh, I know. Nobody keeps the box. A shopping bag will do.” | AI double laugh, phone ringing beyond the glass |
| 2 | 0:08–0:16 | Meera pauses the demo and confronts Kabir | MEERA: “Where did you get the laugh?” KABIR: “From the training library. Your practice calls.” | Room tone |
| 3 | 0:16–0:24 | The cost: ten of twelve jobs, and a new hire alone tonight | RAJ: “Two on the phones. The other ten get a month’s pay.” | Phone buzz: Ravi’s text |
| 4 | 0:24–0:32 | The test call: the AI laughs at a child’s story | KABIR: “My daughter’s got a school concert in an hour.” MEERA (AI): “Oh, I know.” | Air conditioner cuts out; the same AI double laugh |
| 5 | 0:32–0:40 | The machine fails; Kabir has nothing left to show | MEERA: “Just after I’ve laughed at his little girl.” | Red alert beep, silence |
| 6 | 0:40–0:48 | Meera’s proposal | MEERA: “Let the AI find the parcels. We do the talking.” ANITA: “Thirty-day trial. All in favour?” | Soft music enters |
| 7 | 0:48–0:56 | The vote, 3 to 1 | ANITA: “Three to one. I’ll call the client.” | Pen set down, phone dialling |
| 8 | 0:56–1:04 | The payoff | ANITA: “He wants to know if you’re real.” MEERA: “Yes, sir, I’m real. And I’m eight rupees extra.” | Meera’s real double laugh, the table laughing, cut to black |

Cut from the screenplay: the salary exchange, the Friday emails, the missing fridge, Raj’s eight-rupee calculation and “Delete it.” Add a 5:48 PM time card on clip 1 and a 5:59 PM card on clip 7 in the edit.

## Style 1: Realistic Cinema

A quiet, grounded drama. The power comes from faces, pauses and silence, so the camera stays close and slow.

Rules:

- **Acting:** small and real. Write “her jaw tightens” or “he looks down at the table”, never “she is furious”.
- **Camera:** 35–50 mm lens, eye level, slow push-ins and static frames. Handheld only for tension (clips 4 and 5).
- **Light:** cool fluorescent overhead mixed with one warm desk lamp. It gets warmer as the film moves toward the vote.
- **Dialogue:** written as `Meera says quietly: "..."`, one speaker per shot, so the lip-sync lands on the right face.
- **Consistency:** make a reference photo of each character first and attach it to every clip. Faces drift most in this style.

```
HEADER
STYLE: Photorealistic cinematic drama, 16:9, 8 seconds, 35mm lens, shallow depth of field, soft film grain, muted teal and warm amber grade, slow intimate camera, subtle natural performances, spoken dialogue with accurate lip-sync.
CHARACTERS:
MEERA, 46: Indian woman, staff representative and veteran call handler. Warm brown skin, shoulder-length black hair with grey streaks tied low, small gold earrings, navy cotton kurta under a grey cardigan, black call-centre headset resting around her neck. Tired, sharp, quietly funny eyes.
ANITA, 42: Indian woman, board chair. Straight black chin-length bob, charcoal blazer over an ivory blouse, thin silver watch, always holding a pen. Composed, under pressure.
KABIR, 29: Indian man, technical director. Slim, short messy black hair, light stubble, black rectangular glasses, olive hoodie over a white T-shirt, company lanyard, open laptop. Eager, unsure.
RAJ, 50: Indian man, finance director. Heavyset, receding salt-and-pepper hair, neat grey moustache, light blue shirt with sleeves rolled up, rimless glasses, laptop full of spreadsheets. Blunt, worried.
SETTING: Nightjar call centre boardroom, evening. A long table meant for twelve, only four chairs used at one end. Frosted glass wall with the blurred lights of the call floor behind it. A large wall screen. A round wall clock. Cool fluorescent ceiling light mixed with one warm desk lamp.
NEGATIVE: no subtitles, no captions, no readable text, no logos, no watermark, no distorted faces, no extra fingers, no cartoon or animated look.
```

```
Clip 1: Her voice
[00:00–00:03] Slow dolly along the empty end of the long table toward the four directors, the wall screen glowing behind them.
[00:03–00:06] A speaker on the table plays a warm woman's voice: "Oh, I know. Nobody keeps the box. A shopping bag will do." A small, breathless double laugh.
[00:06–00:08] Close-up on Meera listening, headset around her neck, her face very still.
AUDIO: phone ringing faintly beyond the frosted glass, low hum of the room.
```

```
Clip 2: The laugh
[00:00–00:03] Meera reaches across the table and presses pause on Kabir's laptop. Static medium shot.
[00:03–00:06] Meera says quietly: "Where did you get the laugh?" Slow push-in on her face.
[00:06–00:08] Kabir, avoiding her eyes, says: "From the training library. Your practice calls."
AUDIO: room tone, a chair creaks.
```

```
Clip 3: Twelve names
[00:00–00:03] Raj turns his laptop toward Meera, showing a spreadsheet with a column of twelve names, two highlighted. Over-the-shoulder shot.
[00:03–00:06] Raj says flatly: "Two on the phones. The other ten get a month's pay."
[00:06–00:08] Meera's phone lights up on the table with a text notification; she looks down at it. Close-up on the glowing phone.
AUDIO: a soft phone buzz, distant ringing.
```

```
Clip 4: The test call
[00:00–00:03] The air conditioner cuts out. Kabir, headset on, says into the mic: "My daughter's got a school concert in an hour." Handheld medium shot.
[00:03–00:06] From the speaker, the same warm voice: "Oh, I know." The same small, breathless double laugh.
[00:06–00:08] Meera slowly takes the headset off her neck and sets it down on the table. Close-up on her hands.
AUDIO: sudden silence as the air conditioner stops, then the laugh.
```

```
Clip 5: The failure
[00:00–00:03] A red warning box flashes on Kabir's laptop screen; he kills the sound. Close-up on the screen's red glow on his glasses.
[00:03–00:06] Meera says, barely above a whisper: "Just after I've laughed at his little girl."
[00:06–00:08] Kabir slowly closes his laptop, with nothing left to say. Static wide shot, all four silent.
AUDIO: a short alert beep, then silence.
```

```
Clip 6: Her proposal
[00:00–00:03] Meera leans forward into the warm lamp light and says: "Let the AI find the parcels. We do the talking."
[00:03–00:06] Anita turns the printed proposal over and writes on the back. Close-up on her pen.
[00:06–00:08] Anita looks up and says: "Thirty-day trial. All in favour?" Slow push-in on her.
AUDIO: soft piano enters, a pen scratching paper.
```

```
Clip 7: The vote
[00:00–00:03] Meera raises her hand, then Kabir raises his. Raj keeps both hands flat on the table. Slow pan across the table.
[00:03–00:06] Anita puts down her pen and raises her hand. The wall clock behind her.
[00:06–00:08] Anita says: "Three to one. I'll call the client." She picks up the phone and dials.
AUDIO: soft piano, phone dialling tones.
```

```
Clip 8: I'm real
[00:00–00:03] Anita listens, then holds the phone out to Meera and says: "He wants to know if you're real."
[00:03–00:06] Meera takes the phone and says, with a small smile: "Yes, sir, I'm real. And I'm eight rupees extra."
[00:06–00:08] Meera lets out a small, breathless double laugh, and the whole table laughs with her. Hold on the four of them, then cut to black.
AUDIO: real warm laughter, the piano resolves, silence on the cut.
```

## Style 2: 3D Animation

A warm, stylized animated short. The same story plays bigger: clearer expressions, stronger colour shifts, and a more playful camera.

Rules:

- **Acting:** readable from across the room. Raise eyebrows, widen eyes, slump shoulders; hold poses a beat longer than live action.
- **Design:** slightly exaggerated proportions (larger eyes and heads, simplified hands), soft rounded shapes, detailed fabric. Don’t name a studio’s style; describe the look instead.
- **Camera:** smooth, designed moves: crane, orbit, push-in. No handheld shake.
- **Light and colour:** tell the story in colour. Cool blue-green for clips 1–5, warming to golden amber for clips 6–8.
- **Consistency:** make a character turnaround sheet (front, side, three-quarter) for each character and attach it to every clip. This is what makes 3D consistency “strong with fixed models”.

```
HEADER
STYLE: Stylized 3D animated feature film look, 16:9, 8 seconds, appealing characters with slightly exaggerated proportions, soft global illumination, subsurface skin shading, detailed fabric, expressive facial animation, smooth cinematic camera, spoken dialogue with accurate lip-sync.
CHARACTERS:
MEERA, 46: Indian woman, staff representative and veteran call handler. Warm brown skin, shoulder-length black hair with grey streaks tied low, small gold earrings, navy cotton kurta under a grey cardigan, black call-centre headset resting around her neck. Tired, sharp, quietly funny eyes.
ANITA, 42: Indian woman, board chair. Straight black chin-length bob, charcoal blazer over an ivory blouse, thin silver watch, always holding a pen. Composed, under pressure.
KABIR, 29: Indian man, technical director. Slim, short messy black hair, light stubble, black rectangular glasses, olive hoodie over a white T-shirt, company lanyard, open laptop. Eager, unsure.
RAJ, 50: Indian man, finance director. Heavyset, receding salt-and-pepper hair, neat grey moustache, light blue shirt with sleeves rolled up, rimless glasses, laptop full of spreadsheets. Blunt, worried.
SETTING: Nightjar call centre boardroom, evening. A long table meant for twelve, only four chairs used at one end. Frosted glass wall with the blurred lights of the call floor behind it. A large wall screen. A round wall clock. Cool fluorescent ceiling light mixed with one warm desk lamp.
NEGATIVE: no subtitles, no captions, no readable text, no logos, no watermark, no photorealism, no 2D look, no distorted faces, no extra fingers, no changing proportions.
```

```
Clip 1: Her voice
[00:00–00:03] Smooth crane down from the ceiling lights to the far end of the long table, four small figures under cool blue light.
[00:03–00:06] A speaker on the table glows as a warm woman's voice says: "Oh, I know. Nobody keeps the box. A shopping bag will do." A small, breathless double laugh.
[00:06–00:08] Close-up on Meera, her eyebrows slowly rising as she recognises her own voice.
AUDIO: phone ringing beyond the glass, gentle quirky plucked strings.
```

```
Clip 2: The laugh
[00:00–00:03] Meera stretches across the table and taps pause on Kabir's laptop with one finger.
[00:03–00:06] Meera says, eyes narrowed: "Where did you get the laugh?" Kabir shrinks into his hoodie.
[00:06–00:08] Kabir says sheepishly, pushing up his glasses: "From the training library. Your practice calls."
AUDIO: a comic pause, a chair squeak.
```

```
Clip 3: Twelve names
[00:00–00:03] Raj spins his laptop around to face Meera; the screen shows a spreadsheet with a column of twelve names, two highlighted.
[00:03–00:06] Raj says, rubbing his moustache: "Two on the phones. The other ten get a month's pay." Meera's shoulders drop.
[00:06–00:08] Meera's phone lights up on the table with a text notification; she glances down, worried. Camera pushes in on the glowing phone.
AUDIO: phone buzz, the music falls away.
```

```
Clip 4: The test call
[00:00–00:03] The air-conditioning vent stops with a clunk. Kabir, headset on, says hopefully: "My daughter's got a school concert in an hour."
[00:03–00:06] The speaker glows: "Oh, I know." The same small, breathless double laugh. All four freeze.
[00:06–00:08] Meera slowly lifts the headset off her neck and places it on the table. Close-up on her hands.
AUDIO: clunk, sudden silence, the laugh echoing.
```

```
Clip 5: The failure
[00:00–00:03] A red warning box flashes on Kabir's screen, washing his face red; he jabs the mute key.
[00:03–00:06] Meera says softly: "Just after I've laughed at his little girl."
[00:06–00:08] Kabir slowly closes his laptop and stares at it. Wide shot, all four still in cold blue light.
AUDIO: alert beep, then silence.
```

```
Clip 6: Her proposal
[00:00–00:03] Meera leans forward into the warm lamp light, which spreads golden across the table, and says: "Let the AI find the parcels. We do the talking."
[00:03–00:06] Anita flips the proposal over and scribbles on the back.
[00:06–00:08] Anita taps her pen and says: "Thirty-day trial. All in favour?"
AUDIO: warm strings begin, pen scratching.
```

```
Clip 7: The vote
[00:00–00:03] Meera's hand shoots up, then Kabir's, eagerly. Raj folds his arms on the table and keeps them there. Smooth pan across the four.
[00:03–00:06] Anita sets down her pen with a click and raises her hand. The wall clock ticks behind her.
[00:06–00:08] Anita says: "Three to one. I'll call the client." She picks up the phone and dials.
AUDIO: warm strings building, dial tones.
```

```
Clip 8: I'm real
[00:00–00:03] Anita listens, then holds the phone out across the table and says: "He wants to know if you're real."
[00:03–00:06] Meera takes it and says with a sly smile: "Yes, sir, I'm real. And I'm eight rupees extra."
[00:06–00:08] Meera lets out a small, breathless double laugh; Kabir snorts, and the whole table bursts out laughing in golden light. Camera pulls back, then cut to black.
AUDIO: real laughter, warm orchestral resolve.
```

## Style 3: Motion Comic

Comic-book panels brought to life with camera moves and small animated details. Characters never lip-sync; dialogue lives in speech bubbles and voice-over. That is why it is the cheapest, fastest and most consistent style.

Rules:

- **Two steps per clip.** An image model makes the PANEL from the ART HEADER and panel prompt. A video model then animates it from the MOTION HEADER and motion prompt, with the panel as the start image.
- **Panels:** strong comic compositions: diagonal angles, big close-ups, empty space left for speech bubbles (say where).
- **Motion:** camera pans, zooms and parallax over the still art, plus small loops: blinking, screen glow, lamp flicker, hair moving. No walking, no talking mouths.
- **Dialogue:** goes in speech bubbles in the edit, and as voice-over recorded separately. AI lines get a jagged, digital-style bubble; human lines a round bubble.
- **Consistency:** create one character sheet per character with the image model first, and reuse it as a reference for every panel.

```
ART HEADER (image model, above every panel prompt)
STYLE: Motion comic panel, 16:9, hand-inked comic book illustration, bold black linework, flat cel colours with halftone shading, dramatic comic composition, muted blue-grey palette with warm amber accents, empty space reserved for speech bubbles, no lettering.
CHARACTERS:
MEERA, 46: Indian woman, staff representative and veteran call handler. Warm brown skin, shoulder-length black hair with grey streaks tied low, small gold earrings, navy cotton kurta under a grey cardigan, black call-centre headset resting around her neck. Tired, sharp, quietly funny eyes.
ANITA, 42: Indian woman, board chair. Straight black chin-length bob, charcoal blazer over an ivory blouse, thin silver watch, always holding a pen. Composed, under pressure.
KABIR, 29: Indian man, technical director. Slim, short messy black hair, light stubble, black rectangular glasses, olive hoodie over a white T-shirt, company lanyard, open laptop. Eager, unsure.
RAJ, 50: Indian man, finance director. Heavyset, receding salt-and-pepper hair, neat grey moustache, light blue shirt with sleeves rolled up, rimless glasses, laptop full of spreadsheets. Blunt, worried.
SETTING: Nightjar call centre boardroom, evening. A long table meant for twelve, only four chairs used at one end. Frosted glass wall with the blurred lights of the call floor behind it. A large wall screen. A round wall clock. Cool fluorescent ceiling light mixed with one warm desk lamp.
NEGATIVE: no text, no letters, no speech bubbles, no logos, no watermark, no photorealism, no 3D render, no distorted faces, no extra fingers.
```

```
MOTION HEADER (video model, above every motion prompt, panel attached as start image)
STYLE: Motion comic animation, 16:9, 8 seconds, keep the illustrated comic look exactly, limited animation, slow camera pans and zooms over the panel, subtle parallax between foreground and background layers, only small movements: blinking, screen glow, lamp flicker, hair and fabric drifting.
NEGATIVE: no lip movement, no talking, no walking, no new characters, no change to the art style, no text, no photorealism, no 3D look.
```

```
Clip 1: Her voice
PANEL: Wide panel, high angle over the long empty table; the four directors small at the far end; a speaker glowing in the centre of the table; wall screen glowing; Meera in the foreground on the right, headset around her neck. Empty space top left for a bubble.
MOTION: [00:00–00:04] Slow zoom in from the high wide view toward the glowing speaker. [00:04–00:08] Drift right to Meera's still face, the speaker glow pulsing gently.
BUBBLES: jagged AI bubble from the speaker: "Oh, I know. Nobody keeps the box. A shopping bag will do."
AUDIO: AI voice-over of the line, then the small breathless double laugh; phone ringing beyond the glass.
```

```
Clip 2: The laugh
PANEL: Split panel. Left: close-up of Meera's finger pressing pause on a laptop. Right: Kabir sinking into his hoodie, eyes down. Bubble space above each.
MOTION: [00:00–00:04] Slow push-in on Meera's finger on the key. [00:04–00:08] Pan right to Kabir, his eyes blinking, glasses glinting.
BUBBLES: MEERA: "Where did you get the laugh?" KABIR: "From the training library. Your practice calls."
AUDIO: voice-over of both lines, room tone.
```

```
Clip 3: Twelve names
PANEL: Over-the-shoulder panel from behind Raj, his laptop facing Meera, the screen showing a column of twelve rows, two highlighted in yellow. Inset corner panel: Meera's phone on the table lit up with a notification.
MOTION: [00:00–00:04] Slow zoom into the laptop screen, the two highlighted rows glowing. [00:04–00:08] Pan to the inset phone as its screen lights up.
BUBBLES: RAJ: "Two on the phones. The other ten get a month's pay." Phone caption box: "RAVI, NIGHT SHIFT: First call on my own tonight. Any tips?"
AUDIO: Raj voice-over, phone buzz.
```

```
Clip 4: The test call
PANEL: Low-angle panel of Kabir in a headset leaning toward his mic, the glowing speaker large in the foreground, Meera behind, her hand frozen on her headset. Halftone shadows heavy.
MOTION: [00:00–00:04] Slow push toward Kabir, the speaker glow brightening. [00:04–00:08] Rack across to Meera in the background as she slowly lowers her headset.
BUBBLES: KABIR: "My daughter's got a school concert in an hour." Jagged AI bubble: "Oh, I know."
AUDIO: air conditioner clunks off, both lines as voice-over, then the same AI double laugh.
```

```
Clip 5: The failure
PANEL: Extreme close-up of Kabir's glasses reflecting a red warning box; behind him, Meera out of focus, looking at him. Red and blue palette.
MOTION: [00:00–00:04] The red reflection flashes twice in the glasses. [00:04–00:08] Slow pull back to reveal all four silent, Kabir's laptop half closed.
BUBBLES: MEERA (small, quiet bubble): "Just after I've laughed at his little girl." Screen caption: HANDOVER TO AGENT
AUDIO: alert beep, then silence.
```

```
Clip 6: Her proposal
PANEL: Meera leaning into warm amber lamp light, one hand flat on the table; in the foreground, Anita's hand writing on the back of the printed proposal. The palette turns warm.
MOTION: [00:00–00:04] Slow push-in on Meera's determined face, the lamp glow flickering softly. [00:04–00:08] Tilt down to Anita's pen moving on the paper.
BUBBLES: MEERA: "Let the AI find the parcels. We do the talking." ANITA: "Thirty-day trial. All in favour?"
AUDIO: both lines as voice-over, soft piano enters.
```

```
Clip 7: The vote
PANEL: Wide panel across the table: Meera and Kabir with hands raised, Anita raising hers, Raj with both hands flat on the table; the wall clock behind them. Bold diagonal composition.
MOTION: [00:00–00:04] Slow pan left to right across the raised hands, parallax between the hands and the background. [00:04–00:08] Stop on Anita, phone in hand, the clock behind her.
BUBBLES: ANITA: "Three to one. I'll call the client."
AUDIO: voice-over, dial tones, piano.
```

```
Clip 8: I'm real
PANEL: Close-up of Meera holding the phone to her ear, a small smile; Anita's outstretched hand just leaving the phone; the others laughing in the background, all in warm gold.
MOTION: [00:00–00:04] Slow push-in on Meera's face. [00:04–00:08] Hold, the background figures' shoulders shaking gently with laughter, then fade to black.
BUBBLES: ANITA: "He wants to know if you're real." MEERA: "Yes, sir, I'm real. And I'm eight rupees extra."
AUDIO: both lines as voice-over, Meera's real double laugh, the table laughing, music resolves.
```

## Production workflow and consistency

All three styles start the same way: lock the characters as pictures before making any video.

### Shared first steps

1. **Character references.** With an image model, make one reference per character from the story bible text: a front portrait for Realistic Cinema, a turnaround sheet (front, side, three-quarter) for 3D Animation, a character sheet in the inked style for Motion Comic. Approve them before going on.
2. **Location reference.** One wide still of the boardroom in each style. Attach it to clips that show the room.
3. **Voice.** Per the screenplay’s note, one actor records Meera’s lines and the AI’s lines, and the AI laugh is the same take every time. If the model makes speech itself, use its generated voice for a first draft only, then replace it with the recorded lines and lip-sync.
4. **Test clip 4 first.** It holds the turn of the story and the hardest beat: the AI laugh landing on the child’s story. If clip 4 works, the rest usually will.

### Per style

| Step | Realistic Cinema | 3D Animation | Motion Comic |
| --- | --- | --- | --- |
| References to attach | Character portraits + boardroom still | Turnaround sheets + boardroom still | Character sheets, used when generating each panel |
| Generate | Clip 1 from text + references, then each next clip from the last frame | Same as Realistic Cinema | 8 panel images first, then animate each panel separately |
| Chaining | Last frame → next clip’s start image | Last frame → next clip’s start image | Not needed: each panel is its own start image |
| Dialogue | In-clip lip-sync, or recorded lines + lip-sync tool | In-clip lip-sync | Voice-over + speech bubbles in the edit |
| Typical re-renders | Several per clip (face drift, hands) | A few per clip (proportions) | Few; redo the panel image if a face is off |
| Edit | Join, trim to 60 s, add time cards and screen text, colour-match | Join, trim, add screen text | Add bubbles and captions, join, trim, add page-turn sounds if wanted |

### Keeping it consistent

- Paste the CHARACTERS and SETTING lines word for word; never re-describe a character in a clip.
- Name only the characters who are in a shot, but keep the full header above every clip.
- When a clip drifts (a different hair colour, a missing headset), regenerate it from the previous clip’s last frame rather than rewriting the prompt.
- Keep a short log per style: clip, model, attempts, what drifted, what fixed it.

## Quality checklist

The agent checks every delivery against this list. Anything that fails is fixed before sending.

### Story

- [ ] The 8 clips follow the beat sheet: setup (clips 1–3), turn (4–5), resolution (6–8)
- [ ] Every dialogue line comes from the screenplay, and no clip has more than about 18 spoken words
- [ ] The double laugh appears exactly three times: AI in clips 1 and 4, Meera’s real laugh in clip 8
- [ ] The film ends on the laugh and a cut to black

### Prompts

- [ ] Each style has its header (Motion Comic has an ART HEADER and a MOTION HEADER) and 8 clips
- [ ] CHARACTERS and SETTING lines are word for word the same in all three styles
- [ ] Every clip has timestamps, and each beat has one action and one camera move
- [ ] One speaker per shot in Realistic Cinema and 3D Animation, so lip-sync lands on the right face
- [ ] No readable text is asked for in any prompt; all screen text and bubbles are listed for the edit
- [ ] Style words match the style: no “photorealistic” in 3D, no “lip-sync” in Motion Comic

### Renders

- [ ] Faces, hair, outfits and Meera’s headset match across all 8 clips
- [ ] Lip-sync matches the speaker (Realistic Cinema and 3D Animation)
- [ ] No mouths move in Motion Comic, and the inked look holds through the motion
- [ ] No garbled text, extra fingers or warped faces
- [ ] Total length is 60 seconds after trimming, with time cards at 5:48 PM and 5:59 PM
