# Vizag Video Prompt

Make a finished 23.4 second film about Visakhapatnam (Vizag), India, in one run. Do all of it yourself: pictures, motion, titles, score, edit, checks and export. Use Python (numpy, OpenCV, Pillow), ffmpeg and HarfBuzz (hb-view). Use an image model for the stills. Use a video model only where code cannot make the motion look real.

Before any paid generation, tell me the total cost and wait for my yes. After that, do not stop for questions until the film is done.

## THE IDEA

Thirty-six real things from Vizag and its region share one shape: a wide, gentle curve, like the horizon of a planet. A hill, a stupa, a pot, a submarine, a crepe, a mango, a drum, a wave. The cuts start slow and get faster. The curve never moves, so each cut feels like the same object turning into the next one. The film ends when the coast lights up at night.

## FORMAT

3840 x 2160, 30 fps, 703 frames exactly (23.433 seconds), 16:9, H.264, yuv420p, Rec.709. Hard cuts only. No voice. No names, credits or logos anywhere.

## THE CURVE

In shots 1 to 35 the subject's own real shape makes the curve. Its highest point is at X 50%, Y 50%. The subject fills the lower half and is cropped by the left, right and bottom edges where its real shape allows. The top 40 to 45% is calm, empty background for the title. Never fake the curve with an oval mask, a warp or a border. Reframe each still by code so that the crest lands on the mark.

## STILLS

One still per shot, 16:9, the highest resolution the model gives. Send the Picture text from the shot list, then add this:

"Photorealistic cinematic film still, ARRI Alexa 35 with spherical prime lens, 16:9 full-bleed frame. The top half of the frame is only empty, calm background. The subject lives in the bottom half. Its own real shape forms one very wide, gentle, symmetrical convex curve. The highest point is at the exact horizontal centre and halfway down the frame. Filmic dynamic range, soft highlight roll-off, deep clean shadows, natural colour, tactile real-world texture, optical depth of field. A real photograph of a real place or object, never a synthetic smooth dome. No text, no letters, no logos, no watermark, no border, no oval mask, no illustration look."

For shot 36, leave out the sentences about the curve and the crest. Ask only for a calm, empty top 40%.

Open every still and look at it. Replace it if the subject is wrong, if it looks like plastic, if there are two subjects, or if anything enters the title area.

## MOTION

The only camera move is a slow, straight zoom in on the centre of the frame, by the percentage in the shot list. Start it on the first frame of the shot and end it on the last. No pan, tilt, drift or shake. Shot 6 has no camera move at all.

Inside each picture, one small natural thing moves, as the shot list says. Solid objects never bend, slide or change size. If you use a video clip, lock it to the still so that it does not drift, and keep only the part that should move. Steam, mist and sparks must be visible from the first frame of the shot. No shot may look frozen.

## TITLES

Each shot has its English title in capitals and the Telugu name in smaller type above it. Both are on for the whole shot, except in shot 36. Copy the Telugu exactly as given.

English: Georgia Regular, colour #FFFAEB, 120 px, 12 px letter spacing, normal kerning. Centre the visible letters at X 1920, Y 562. Shots 1 and 36 are larger: 246 px, 46 px spacing.

Digits: use Charter, scaled to the height of the capitals, because Georgia digits drop below the line.

Telugu: Telugu MN, shaped with HarfBuzz. Pillow's basic text layout breaks Telugu letters. 96 px with the baseline at Y 450. In shots 1 and 36, 140 px with the baseline at Y 350. Centre it on its visible width.

Put two soft shadows behind both lines, 4 px down: blur 7 at 38%, blur 34 at 42%. No subject, bright object or prop may touch a title.

## SHOT LIST

The first frame of the film is 0. Each shot includes its first number and stops just before its second.

### 1. VIZAG / విశాఖపట్నం

Frames 0 to 41. Zoom 4.1%.

Picture: Wide balanced frontal aerial-height view of the Dolphin's Nose headland at Visakhapatnam, India: one long dark-green rocky hill rising like a sweeping smooth curve straight out of the Bay of Bengal at sunrise, a small white lighthouse near its crest. Coral and peach light, muted plum-blue sky, low sea mist at the waterline, calm water with soft reflections, a few tiny seabirds gliding, a little out-of-focus coastal foliage at the lower corners.

Motion: Low sea mist drifts slowly, calm water shimmers with reflections, seabirds glide far away, foreground leaves stir gently.

### 2. THOTLAKONDA / తొట్లకొండ

Frames 41 to 73. Zoom 4.0%.

Picture: The monumental hemispherical ancient Buddhist Maha Stupa on Thotlakonda Hill near Visakhapatnam, a broad low dome of weathered reddish-brown brick and stone masonry filling the lower half, rich coastal blue sky, warm directional sun from the left, coastal shrubs framing the edges.

Motion: Coastal shrubs and grass sway softly in sea wind, thin haze drifts behind the dome.

### 3. ETIKOPPAKA / ఏటికొప్పాక

Frames 73 to 103. Zoom 3.6%.

Picture: Extreme macro of the smooth round shoulder of a very large turned lacquerware wooden pot from Etikoppaka, Andhra Pradesh. Only the top of the shoulder is visible, as one broad low curve across the lower half of the frame, cropped by both sides and the bottom. Concentric natural-dye bands of vermilion, turmeric yellow and indigo follow the curve, with fine lathe lines and soft window reflections on the lacquer. The whole upper half is a plain, empty, dark teal background.

Motion: A soft highlight glides slowly across the glossy lacquer.

### 4. SIMHACHALAM / సింహాచలం

Frames 103 to 117. Zoom 3.0%.

Picture: Close view of the intricately carved stone vimana dome of Simhachalam Temple, Kalinga and Dravidian carving, tiers of tiny sculpted figures and ridges wrapping a rounded dome, warm golden sunlight raking across the ridges, deep blue sky.

Motion: Warm sunlight moves slowly across the carved ridges.

### 5. BOJJANNAKONDA / బొజ్జన్నకొండ

Frames 117 to 131. Zoom 3.0%.

Picture: A real ancient rock-cut monolithic Buddhist stupa at Bojjannakonda, Andhra Pradesh, carved out of one dark hilltop rock. It is clearly a man-made stupa: a broad hemispherical dome with chisel marks, standing on a low circular drum with two carved horizontal ledge mouldings, and rows of small rock-cut votive stupas around its foot. The dome is very wide and low, its top at the exact horizontal centre and halfway down the frame, and its base runs off the left, right and bottom edges. Weathered tactile grain, a little lichen, warm low side light from the left, soft dusky blue sky.

Motion: Warm side light moves over the stone.

### 6. INS KURSURA / ఐఎన్ఎస్ కుర్సురా

Frames 131 to 164. Zoom 0.0%.

Picture: The INS Kursura submarine on RK Beach at blue hour, close up, seen exactly bow-on and symmetrical. The black steel bow fills the lower half as one wide rounded dome, cropped by the bottom edge. Free-flood slots in rows on both shoulders, a centre seam, worn paint with rust spots, white draught marks low on each side. The small conning tower with thin masts stands exactly at the crest. Heavy blue twilight cloud. A few warm out-of-focus road lights low on the left, a strip of sea low on the right.

Motion: Everything is locked. No zoom, no drift, no shake. Only the far road lights and the strip of sea may move a little.

### 7. SHIPYARD STEEL / షిప్‌యార్డ్ ఉక్కు

Frames 164 to 180. Zoom 3.0%.

Picture: Low view of the massive painted steel bow of a ship hull in a shipyard dry dock at night. The bulbous rounded hull plating fills the lower half of the frame as one low wide curve, cropped by both sides and the bottom, with weld seams, rivets, worn deep crimson paint and crimson dockyard light on the metal. The upper half is empty near-black night haze.

Motion: A crimson light glint slides slowly along the steel, faint sparks fall far in the background.

### 8. PESARATTU / పెసరట్టు

Frames 180 to 197. Zoom 2.8%.

Picture: Macro food photograph of one crisp golden-green pesarattu, a thin Andhra moong dal crepe, folded over once like a half-moon omelette. The fold is obvious: the thick rounded folded edge arches across the frame as one wide curve, and below it the two thin layers with lacy browned open edges are visible, lying on a fresh wet banana leaf with clear ribs. Tiny pores, brown griddle spots, beads of glistening ghee. A small softly blurred steel bowl of ginger chutney far behind, dark green background.

Motion: Steam rises, ghee glistens, the food stays solid.

### 9. BANGANAPALLE / బంగినపల్లి

Frames 197 to 215. Zoom 2.8%.

Picture: Macro of a ripe golden-yellow Banganapalle mango half scored and turned out into a convex dome of glistening cubes, a whole elongated yellow mango and one fresh green mango leaf blurred behind, dark warm background.

Motion: Juice glistens as light shifts slightly. The fruit is completely still and solid.

### 10. BAMBOO CHICKEN / బొంగు చికెన్

Frames 215 to 230. Zoom 2.8%.

Picture: Macro photograph of one single thick green bamboo tube roasting over warm glowing embers in the Araku Valley. Only one tube is in the picture. The tube lies horizontally across the whole frame and is naturally bowed, so its upper edge makes one wide gentle arch, highest at the centre, and it leaves the frame at the left and right. The skin is green with black charred patches, blisters and two clear bamboo nodes. Orange embers glow along the bottom edge. Dark forest bokeh behind.

Motion: Embers glow, steam and sparks rise.

### 11. ARAKU COFFEE / అరకు కాఫీ

Frames 230 to 247. Zoom 2.8%.

Picture: Macro of fresh Araku Arabica coffee in a dark ceramic cup, shot very close so that golden-brown crema with fine bubbles swells as one broad elliptical horizon across the frame, thin steam, warm cafe bokeh behind.

Motion: Thin steam curls upward, crema bubbles glisten. The cup is completely still. Steam is already rising clearly from the very first frame.

### 12. PUNUGULU / పునుగులు

Frames 247 to 265. Zoom 2.8%.

Picture: Macro of golden crispy punugulu, small round Andhra fritters, piled in one rounded mound, craggy fried texture, two small bowls of chutney blurred behind, dark warm background, subtle steam.

Motion: Subtle steam rises independently. Every fritter is completely still and solid. Steam is already rising clearly from the very first frame.

### 13. POOTHAREKULU / పూతరేకులు

Frames 265 to 275. Zoom 2.4%.

Picture: Macro of Atreyapuram pootharekulu, a delicate curved roll of paper-thin translucent rice sheets in many folds, glistening with ghee and powdered jaggery, deep burgundy background.

Motion: Ghee glistens as light shifts slightly. The sweet is completely still and solid.

### 14. MARIGOLD / బంతిపువ్వు

Frames 275 to 287. Zoom 2.6%.

Picture: Macro of one huge saffron-orange marigold bloom, dense ruffled petals forming a broad dome, dark temple stone background, warm side light.

Motion: Petal tips tremble very slightly in a light breeze.

### 15. DHIMSA / ధింసా

Frames 287 to 296. Zoom 2.2%.

Picture: Close view from behind the head of an adult tribal dancer of the Araku Valley dressed for the Dhimsa folk dance; the face is not visible. The subject is a traditional curved headdress: a broad arched band of handcrafted silver worn over the crown of the head, with hammered and beaded silver patterns, rows of small silver discs and fine hanging silver chains, edged with red and yellow woven cloth and a few small feathers lying flat. The arched silver band sweeps across the whole frame as one very wide curve, highest at the exact centre and halfway down the frame, and is cropped by the left and right edges. Below it are dark hair and more silver ornaments, which fill the frame to the bottom. Warm amber firelight, dark amber background.

Motion: Firelight moves over the silver and glints.

### 16. MRIDANGAM / మృదంగం

Frames 296 to 309. Zoom 2.6%.

Picture: Close view of a mridangam drum head tilted toward camera so that the round skin forms a broad curved horizon, cream parchment skin, dark central tuning patch, braided leather edge and lacing, warm light, dark background.

Motion: Fine dust lifts and settles above the drum skin, light glints on the leather.

### 17. VEENA / వీణ

Frames 309 to 323. Zoom 2.6%.

Picture: Close view of the curved carved jackwood body of a Saraswati veena, polished rounded resonator with deep wood grain, inlay, brass frets and metallic strings crossing the crest, warm light, dark background.

Motion: The metal strings vibrate finely and a glint travels along the brass.

### 18. LIGHTHOUSE / లైట్‌హౌస్

Frames 323 to 333. Zoom 2.4%.

Picture: The curved glass Fresnel lens dome inside a lighthouse lantern room, concentric prisms glowing with warm amber light, midnight-blue night sky behind.

Motion: Amber light sweeps slowly through the glass prisms.

### 19. CATAMARAN / తెప్ప

Frames 333 to 345. Zoom 2.6%.

Picture: The weathered curved wooden bow of a traditional Andhra fishing boat on wet golden sand at dawn, faded paint and rope, rounded hull seen head-on, soft sea and peach sky behind.

Motion: A thin sheet of surf slides over the wet sand behind the boat. The boat is completely still.

### 20. BAY OF BENGAL / బంగాళాఖాతం

Frames 345 to 355. Zoom 2.4%.

Picture: The Bay of Bengal off Rushikonda Beach in early morning: one solid, heavy, unbroken ocean swell seen from water level, rising toward the camera as a low wide hump of deep sapphire water that fills the whole lower half of the frame. The water is opaque and continuous down to the bottom edge, with fine ripples, a thin line of spray and droplets along the crest, and sun glitter. It is not a breaking wave: no tube, no arch, no gap, no sky beneath the water. The upper half is empty clear pale sky.

Motion: The solid ocean swell heaves gently, ripples travel over its surface, sun glitter twinkles and fine spray blows off the crest and falls under gravity.

### 21. LOTUS / తామర

Frames 355 to 364. Zoom 2.2%.

Picture: Macro of a fresh green lotus leaf curving like a dome, detailed veins, one clear spherical water droplet resting on its crest, blurred dark greenery.

Motion: The water droplet trembles slightly and catches the light.

### 22. ARAKU VALLEY / అరకు లోయ

Frames 364 to 377. Zoom 2.8%.

Picture: Rolling emerald hills of Araku Valley, one broad rounded coffee-shaded hill in front, layered Eastern Ghats ridges behind, warm morning sun, drifting mist.

Motion: Mist drifts slowly between the ridges.

### 23. LAMBASINGI / లంబసింగి

Frames 377 to 386. Zoom 2.4%.

Picture: One curved mist-wrapped forested hill crest at Lambasingi rising from silver winter fog, crisp deep blue sky, golden sunrise on the treetops.

Motion: Silver fog flows slowly around the hill.

### 24. PEACOCK / నెమలి

Frames 386 to 393. Zoom 2.0%.

Picture: Extreme close view of the back of a real Indian peacock: dense overlapping iridescent blue and green scale feathers covering its rounded back, soft and natural, filling the lower half of the frame as one low wide curve, cropped by both sides and the bottom. Each small feather lies flat with fine barbs, bronze and emerald sheen. The upper half is an empty, softly blurred dark green forest.

Motion: Iridescent colour shimmers as the feathers move very slightly.

### 25. PONDURU KHADI / పొందూరు ఖాదీ

Frames 393 to 403. Zoom 2.2%.

Picture: Close-up of real hand-spun ivory Ponduru khadi cotton cloth, draped over a low rounded support in one soft broad curved fold. It is clearly cloth: loose folds and creases fall away from the crest to both sides, a selvedge edge with a thin gold border crosses the drape, and the uneven slubby hand-spun threads and open weave are visible. Warm golden side light rakes across the weave, dark warm background.

Motion: Light glides over the weave.

### 26. KALAMKARI / కలంకారీ

Frames 403 to 412. Zoom 2.2%.

Picture: Kalamkari natural-dyed cotton draped over a rounded form, hand-drawn botanical motifs in indigo, madder red and ochre, natural folds, soft side light, dark background.

Motion: Soft light glides across the cloth, folds move very slightly.

### 27. ROSS HILL / రాస్ హిల్

Frames 412 to 421. Zoom 2.2%.

Picture: Ross Hill Church, Visakhapatnam, in warm late sunlight, seen straight on and perfectly symmetrical. A large smooth white dome with a small plain cross on top sits at the exact centre above a sunlit white classical church facade with arched windows. The dome is very wide and low, its top about 45 percent down the frame, and the white facade spreads wide to both sides and fills the lower part of the frame. Behind it on both sides, lower down, the blue water of the harbour channel with a few small ships and green hills. Dramatic deep teal sky.

Motion: The channel water shimmers.

### 28. KAILASAGIRI / కైలాసగిరి

Frames 421 to 431. Zoom 2.4%.

Picture: Kailasagiri hill in Visakhapatnam: a broad low green hilltop garden fills the lower half of the frame as one wide gentle curve, cropped by both sides and the bottom, its crest at the middle of the frame. The well known large white seated statues of Shiva and Parvati, side by side, sit exactly at the centre of the crest, small in the frame, seen straight from the front. Unbroken lawn and shrubs on the slope, no path. The upper half is mostly empty clear blue sky.

Motion: Trees on the ridge sway softly. The statues are completely still.

### 29. CRICKET / క్రికెట్

Frames 431 to 437. Zoom 2.0%.

Picture: Extreme macro of a red leather cricket ball as a giant dome, raised white stitched seam running over the crest, leather grain, deep stadium-turf green background.

Motion: A highlight slides slightly over the polished leather.

### 30. BORRA CAVES / బొర్రా గుహలు

Frames 437 to 446. Zoom 2.2%.

Picture: Inside the Borra Caves, Andhra Pradesh. A symmetrical natural limestone arch spans the frame from the left edge to the right edge as one very wide curve, highest at the exact horizontal centre, about halfway down the frame. Below the arch hangs a dome-shaped chamber roof crowded with real stalactites of many lengths, and stalagmites rise from the cave floor. Two or three natural shafts of volumetric sunlight fall from an opening in the roof through dusty air. Wet ochre and grey limestone with ridges, drips and flowstone. The rock above the arch is plain, dark and quiet.

Motion: Dust drifts in the light shafts, drops fall.

### 31. YARADA BEACH / యారాడ బీచ్

Frames 446 to 454. Zoom 2.2%.

Picture: Aerial photograph of Yarada Beach near Visakhapatnam at golden hour, looking down the length of the bay. One sweeping crescent cove of golden sand with lines of white surf curves across the whole frame from the left edge to the right edge as one wide arc, its far point at the exact horizontal centre, about halfway down the frame. The calm blue-green bay lies inside the crescent, in the lower half of the frame. Lush green coastal hills with palm trees stand on both sides and frame the cove. Above the beach are low misty hills and a clear warm golden evening sky.

Motion: Surf rolls in along the crescent.

### 32. VIZAG PORT / విశాఖ పోర్టు

Frames 454 to 463. Zoom 2.2%.

Picture: Visakhapatnam Port at twilight, seen from the middle of the water, symmetrical. Tall illuminated ship-to-shore harbour cranes and two moored cargo ships with golden deck lights line the far quay, which spreads as one very wide, gently curved line of lights across the frame, a little above the middle. The lower half of the frame is only dark blue harbour water with natural small ripples and long golden reflections of the crane and ship lights. Deep clear blue twilight sky.

Motion: Ripples move under golden reflections.

### 33. FLEET REVIEW / ఫ్లీట్ రివ్యూ

Frames 463 to 470. Zoom 2.0%.

Picture: Long-exposure photograph of real golden fireworks over the dark Bay of Bengal at night. One large willow shell has burst low above the horizon: hundreds of fine separate golden spark trails start at one bright centre, spread out and droop down to both sides under gravity, so together they form one very wide arched canopy across the frame, highest at the exact centre and about 45 percent down the frame. Thin drifting smoke lit gold. A few tiny lit navy ships on the horizon and golden reflections on dark water at the bottom. Black, clean night sky.

Motion: Sparks expand and fall under gravity.

### 34. TU-142 MUSEUM / టీయూ-142 మ్యూజియం

Frames 470 to 476. Zoom 2.0%.

Picture: A real Tupolev Tu-142 patrol aircraft, an outdoor museum exhibit near the beach in Visakhapatnam, seen exactly nose-on and centred. Round silver-grey nose with panel lines and rivets, and one clean row of clear glass windscreen panes with no lump or frame in front of them. Long wings run out to both sides with two turboprop engines on each, four propellers in all, completely still. Nose wheel on paved ground, coconut palms and calm sea behind, clear warm evening sky.

Motion: Warm light glints on the metal nose. The aircraft and all four propellers are completely still.

### 35. ERRA MATTI DIBBALU / ఎర్రమట్టి దిబ్బలు

Frames 476 to 482. Zoom 2.0%.

Picture: Extreme close view of the sculpted curved red sand dunes of Erra Matti Dibbalu, one rounded terracotta-red dune with wind-carved ridges, dramatic golden side light, deep sky.

Motion: Fine red sand blows lightly over the ridges.

### 36. VIZAG / విశాఖపట్నం

Frames 482 to 703. Zoom 4.4%.

Picture: RK Beach at deep blue hour, wide and elevated, looking along the coast. The beach, the surf line and Beach Road make one long sweeping curve towards the wooded Kailasagiri hill, which stands just left of centre. City buildings line the road on the left. The dark bay with soft surf is on the right, with a low harbour line far away. Lamps off, clear sky, no fireworks. The lights are added in code.

Motion: See CLOSING SHOT.

## CLOSING SHOT (36, 7.4 seconds)

This is the payoff. Make it in code from the one blue-hour still.

Lights: the frame starts dark and blue. The Beach Road lamps come on from near to far over about 2.8 seconds, then lights on the hill, then the harbour line. Real lights are uneven. Vary their brightness, colour and spacing. Ripples break up their reflections on wet road and water.

Title: VIZAG and its Telugu line fade in smoothly from film frame 536 to 570, as the lights reach the hill. No other words.

Fireworks: about 18 small gold shells rise and burst far away over the bay, to the right of the title (X 2790 to 3600, Y 470 to 890). The first goes up at film frame 492. They never touch the title.

Waves: natural, slow and quiet. They are not the point of attention. Low swells sit about 19 m apart in true perspective and move about 1.8 m per second. The foam edge slides up the sand and drains back. The dry sand stays still. No hard edges, no cut-out patches and no repeating pattern.

End on this picture. Do not add another shot or an end card.

## SCORE

Write it in code: 48 kHz stereo, exactly 1,124,800 samples. The home note is D. Use mridangam and ghatam style strokes, with one on every cut, over a warm string pad and light sea air. It starts sparse and grows with the cutting speed. Put low impacts at frames 103, 265, 386, 482 and 570. The last one lands as VIZAG is fully up, and the harmony comes home to D major there. Add soft, distant firework sounds under the closing shot, then fade to silence by the last frame. Loudness -16 LUFS, peak below -1 dBTP.

## FINISH

Give all shots one film look: matched contrast, soft highlights, light bloom, slight warm glow around bright areas, fine moving grain and a very light vignette. Keep the natural colour of each subject.

## CHECK BEFORE YOU SHOW ME

1. The film has 703 frames, and every cut lands on its frame.
2. Look at the first, middle and last frame of every shot at full size. Fix wrong subjects, soft pictures, title overlaps and off-centre crests.
3. Compare frames inside each shot. Nothing solid moves except by the zoom, and nothing is frozen.
4. Read every English and Telugu title against the shot list.
5. Play shot 36 as a sequence of frames. Fix it if the lights look drawn on or the waves draw the eye.
6. All three files decode without errors, and the sound is as long as the picture.

Fix what fails, then check it again.

## DELIVER

VISAKHAPATNAM_4K.mp4: 3840 x 2160, CRF 15, AAC 320k.

VISAKHAPATNAM_1080p_preview.mp4: 1920 x 1080, high quality.

VISAKHAPATNAM_1080p_phone.mp4: 1920 x 1080, under 25 MB.

Tell me the size of the original stills, so I know if the 4K is native or upscaled. Tell me what you could not check, such as how the score sounds. Do not post the film anywhere.
