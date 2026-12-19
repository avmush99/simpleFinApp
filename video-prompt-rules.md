# Nut Sort video prompt rules (Gemini / Veo)

Add these to every video prompt.

## Workflow
1. Make the START image first, then count the nuts. Regenerate until the counts are right.
2. Make the END image by editing the start image so the moved nut is already seated in its new place.
3. Animate with "Frames to video", using both the start and the end image.
   - Don't use a one-prompt text-to-video: it duplicated the moved nut (an extra copy stayed on the old bolt).
4. After generating, check the first and last frames, then add text in editing (not in Gemini).

## Bolts
- All 4 bolts are exactly the same height.
- Each bolt's thread is exactly the height of 4 stacked nuts, no taller.
- Veo ignores "height of 4 nuts". Describe the shape instead: "SHORT and STUBBY: on bolts 1 and 2, only a small tip of thread, about one nut tall, sticks out above the 3 stacked nuts."
- Bolts are in a straight row, front-facing, evenly spaced, on round chrome bases.

## Nuts
- All nuts rest at the BOTTOM of their bolt by gravity, directly on the base, with no gaps. No nut floats.
- State the exact count for each bolt AND the total ("4 green + 4 yellow = 8 nuts").
- Use only 2 strongly contrasting colors, with hex codes. Yellow/green: yellow #FFD400 + dark emerald green #00A651 (not lime).
- Chunky, solid-color, glossy hexagons. No gradients, no glow, no sparkles.

## The move
- Exactly ONE nut moves, in ONE move, between neighbouring bolts.
- Make it a deliberately wrong move, to drive comments.
- One hand only: the other hand rests flat on the table and the nut never changes hands (the goblin video had the nut doubled in both hands).
- Describe hands by SCREEN SIDE, not "her right hand". The character faces the camera, so her right hand is on the LEFT of the frame. Bolt 3 is on the right of the frame, so the moving hand must be the one on the RIGHT side of the frame (her LEFT hand). Otherwise Veo grabs with the nearer hand and then swaps hands mid-air, which duplicated the nut (flight attendant video).
- The nut leaves the bolt only by sliding straight UP off the top. Never sideways through the bolt.
- No tweezers or tools: thin tools make the nut fly to them like a magnet. Pick it up with the fingers.
- Write the grab in beats: the hand goes DOWN to the base first, thumb and index finger close around the nut, THEN it lifts. Add: "A nut only moves while fingers are physically holding it: no levitation, no magnetism, no nut flying or jumping to the hand. Realistic physics."
- She grips the nut with her fingertips, slides it UP the thread and off the top, carries it over, then drops it so it slides DOWN the thread and lands directly on the nuts below with no gap.
- No nut disappears, appears, floats, slides on its own or changes color.
- Every other nut stays frozen.

## Timeline (10 sec)
- 0–4s: character thinks, eyes move between the bolts
- 4–7s: the single move
- 7–10s: proud or smug reaction to camera, hold the pose
- Locked static camera, no zoom, no cuts, no text, no music.

## Character
- Clearly adult (mid/late 20s or older).
- Glamorous or attractive is fine, but don't focus on body parts. Gemini refuses those prompts and Instagram stops recommending suggestive posts.
- Photoreal people with suggestive actions get refused as "real person". Calm actions or a 3D Pixar style pass.

## Text overlay (added in editing)
- Hook at the start, e.g. "POV: your dummy friend...", then "...then doing THIS".
- At the end, e.g. "GENIUS MOVE?" or "PRO MOVE? 💀", plus "Send this to that one friend".

---

# ✅ WORKING TEMPLATE (confirmed working)
Change ONLY the parts in [BRACKETS]: character, place, colors, reaction. Keep everything else word for word.

## Fill-in list
- [PLACE]: a scene description with a softly blurred background
- [CHARACTER]: an adult, their outfit, empty hands (no tools)
- [TABLE]: a table or surface that fits the place
- [COLOR A] / [HEX A], [COLOR B] / [HEX B]: 2 strongly contrasting colors. Avoid colors that already appear in the place.
- [THINKING ACTION]: how the character thinks (0–4s)
- [REACTION]: a proud reaction to the camera (7–10s)

## Template
```
Photorealistic 9:16 vertical video, 10 seconds. Locked static camera, no zoom, no cuts. No text, no music. Realistic physics.

SCENE: [PLACE], softly blurred background. [CHARACTER]. They stand or sit behind [TABLE]. Their hands are empty, with no tools.

BOLTS: On the [TABLE], in a straight row, front-facing and evenly spaced, are exactly 4 identical silver steel bolts on round chrome bases. All 4 bolts are exactly the same height. Each bolt is SHORT and STUBBY: on bolts 1 and 2, only a small tip of thread, about one nut tall, sticks out above the 3 stacked nuts. Bolts 3 and 4 are exactly the same short height. The tops of all 4 bolts are at exactly the same level, forming one straight horizontal line.
All nuts rest at the BOTTOM of their bolt by gravity, directly on the base, stacked tightly with no gaps.

START STATE (total 8 nuts: 4 [COLOR A], 4 [COLOR B]):
BOLT 1 (far left): 3 [COLOR A] nuts.
BOLT 2: 3 [COLOR B] nuts.
BOLT 3: 1 [COLOR A] nut.
BOLT 4 (far right): 1 [COLOR B] nut.

END STATE (still total 8 nuts: 4 [COLOR A], 4 [COLOR B]):
BOLT 1: 3 [COLOR A] nuts.
BOLT 2: 3 [COLOR B] nuts with 1 [COLOR A] nut on top.
BOLT 3: EMPTY, a bare bolt with no nut.
BOLT 4: 1 [COLOR B] nut.

Each nut is a thick, chunky, solid-color glossy hexagon with a center hole and bright rim highlights. Pure flat colors: [COLOR A] [HEX A], [COLOR B] [HEX B]. No gradients, no other colors.

0–4s: [THINKING ACTION]. Their eyes move slowly from bolt 3 to bolt 2 to bolt 1 and back. Then they give one small determined nod. All nuts stay completely still.

4–5s: They slowly lower the hand on the RIGHT side of the frame (their left hand, the one nearest bolt 3) all the way down to the BASE of bolt 3. Their thumb and index finger touch the [COLOR A] nut and close firmly around its sides. The nut does not move until their fingers are gripping it.

5–6s: Holding the nut tightly between thumb and index finger, they slowly raise their hand. The nut slides up the thread together with their fingers, always in contact, and comes off the top of the bolt. Bolt 3 is now completely EMPTY.

6–7s: Still pinching the nut between their fingers, they move their hand left over bolt 2 and lower the nut onto the thread. They open their fingers and the nut drops down the thread and lands directly on top of the three [COLOR B] nuts with no gap.

7–10s: [REACTION]. Bolt 3 stays empty. Hold the pose.

STRICT RULES: realistic physics. A nut only moves while fingers are physically holding it: no levitation, no magnetism, no nut flying or jumping to the hand. They use ONLY the hand on the RIGHT side of the frame (their left hand) for the whole move. The hand on the LEFT side of the frame stays resting flat on the far left corner of the table the entire time, far from the bolts, and never moves or touches any nut. The nut is never in two hands, and the resting hand is always empty. The nut never changes hands. The nut comes off bolt 3 ONLY by sliding straight UP along the thread and off the very top of the bolt. It never passes through the bolt and never comes off sideways. The tops of all 4 bolts are at exactly the same level, forming one straight horizontal line. Exactly ONE nut moves, in ONE move. The moved nut LEAVES bolt 3; no copy stays behind. No nut disappears, appears, duplicates, floats, slides on its own or changes color. All bolts stay the same short height. No glow, no morphing.
```

## Example that worked: surgeon
- PLACE: a bright hospital operating room with clean, dramatic surgical lighting; surgical lights, monitors and a nurse in scrubs who stays still
- CHARACTER: a serious, focused male surgeon in his 40s in dark blue scrubs, a scrub cap, a surgical face mask, magnifying loupe glasses and white latex gloves
- TABLE: a stainless steel table covered with a white surgical cloth
- COLORS: hot pink #FF1F8E, sunny yellow #FFD400
- THINKING: leans in with extreme concentration, a bead of sweat on the forehead
- REACTION: straightens up, pulls the mask below the chin, smiles proudly, thumbs up

## Tested color pairs
- red #E01B24 + royal blue #1C5BE0
- dark emerald green #00A651 + yellow #FFD400
- hot pink #FF1F8E + yellow #FFD400
- orange #FF7A00 + purple #7B2CBF (not tested yet)

## End card (added in editing, 3 sec)
- Freeze the last frame, then darken and blur it.
- Show the "NUTiX" logo with a regular lowercase orange "i", NO bolt. Never use the bolt logo in YouTube videos.
- Text: "Think you're smarter?" then "PROVE IT" in big yellow letters.
- Official "GET IT ON Google Play" badge.
- Soft chime sound.
