# Firefly Ambassador reel: Ojii-chan's tamagoyaki — HOOK full text-to-video prompt (lines 1–3, 00–10 s)
Setup: Generate Video with a model that takes reference images and generates audio/dialogue (partner model).
Attach 2 references: Image 1 = grandfather character sheet, Image 2 = grandson character sheet. Aspect ratio 9:16, 10 s (or the longest available).
If the platform uses @Image tags, write "@Image1" / "@Image2" in place of "Reference image 1/2".

```
Reference image 1 is the character sheet of the grandfather: use it only for his face, body shape, towel headband, moustache and outfit. Reference image 2 is the character sheet of the grandson: use it only for his face, body shape and chick hoodie. Do not use the plain backgrounds, the layout or the multiple poses of the sheets; each character appears only once, inside the kitchen.

STYLE: cute, cozy Japanese anime like the heart-warming hand-drawn anime food clips that go viral: soft hand-painted watercolour backgrounds, simple clean lineart, rounded cute character shapes with slightly big heads, gentle soft shading, warm golden morning light. The food is painted with more detail and shine than anything else, mouth-watering.

CHARACTERS: the grandfather, a small, round, cuddly old man with a bald head wrapped in a twisted white towel headband, big fluffy white eyebrows, a big soft white moustache curling up at the tips, rosy cheeks, eyes closed in a gentle smile, dark indigo work jacket with rolled sleeves and a persimmon-orange apron. The grandson, a tiny chubby boy of about 5 in a bright yellow fluffy chick hoodie with a small orange beak, black dot eyes and two little wings on the hood, short black fringe, round pink cheeks and huge sparkling brown eyes, standing on a little wooden stool and hugging one white egg.

SETTING: a traditional old countryside kitchen with dark wooden beams, strings of dried persimmons, a paper sliding door glowing with morning sun, a clay rice stove and a bamboo basket of eggs. The grandfather cooks over a small clay charcoal brazier with a small, well-worn traditional square omelette pan with a wooden handle.

FOOD: a glossy golden-yellow rolled omelette with soft fluffy layers and thin visible spiral layers, juicy and glistening with dashi, plump and slightly wobbly, lightly caramelised edges, tiny sizzling bubbles around the edges of the pan, soft curls of steam and a bright sparkle on top.

[00:00-00:06] Extreme close-up of the omelette in the pan: the wooden chopsticks fold the last golden layer over and the plump roll settles with a soft, juicy wobble, dashi bubbles sizzle, steam curls up and a sparkle glints on its glossy top. The camera slowly and smoothly pulls back and tilts up to a medium two-shot, revealing the grandfather smiling gently with his eyes closed and the grandson beside him gazing at the omelette, its golden glow reflected in his huge eyes. The grandfather speaks slowly in a soft, warm, gentle old man's voice, his moustache moving as he talks: "Mago-chan, the time has come for me to teach you the recipe of our ancestors."
[00:06-00:08] Close-up of the grandson. His tummy gives a tiny cute rumble and he glances down at it shyly, then looks up as his huge eyes fill with happy tears and sparkle; he hugs the egg to his chest and the little wings on his hood flap. A small heart-shaped puff of steam floats past his face. He says in a tiny, high, excited, teary child's voice: "Really, Ojii-chan?!"
[00:08-00:10] Medium two-shot, the camera slowly pushes in. The grandfather gently pats the top of the grandson's chick hood, takes a small old cloth-bound notebook tied with string from his apron pocket and opens it toward the camera; a soft warm golden glow with tiny floating sparkles spills out and lights both their faces while the grandson nods quickly with excitement. The grandfather says softly and calmly: "Yes, listen carefully." End with the golden glow filling the centre of the frame.

AUDIO: only the two voices and soft kitchen sounds: a crisp sizzle from the first second, gentle bubbling, a tiny tummy rumble, a soft sparkle chime, a soft pat on the hood and the notebook opening. No background music.
Smooth, slow, gentle camera; every shot is at least 2 seconds. The same two characters, outfits and kitchen in every shot. Clean picture with no subtitles, no on-screen text, no writing on the notebook and no logos.
```

If the model maxes out at 8 s, split it into two generations:
- A = [00:00-00:06] alone (line 1).
- B = [00:06-00:10] (lines 2 and 3).
Keep the same STYLE / CHARACTERS / SETTING / FOOD / AUDIO blocks in both.
