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
