# PRODUCTION BRIEF — "Tarixdagi Eng G'alati Marafon: Sent-Luis 1904"

**Format:** 1080×1920 (9:16 vertical) · 30 fps · ~52 s · Remotion + Three.js (`@react-three/fiber`)
**Output File:** `out/1904_Marathon_Uz_v1.mp4` (H.264, CRF 17, AAC 256 kbps, 48 kHz)
**Voice:** `uz-UZ-SardorNeural` (Edge TTS free natural Uzbek voice, word-boundary aligned, normalized to `-14 LUFS`, true peak `< -1.5 dBTP`)

---

## Agent 1 — `hook_and_pacing_agent` (Hook & Context Director)
- **Hook (0–4.3 s, frame 1 mid-action contradiction):** *"Bir odam mashinada yugurdi, g'olib esa kalamush zahari ichib oltin oldi. Bu haqiqiy Olimpiada edi."*
  - Opens directly mid-action on Fred Lorz zooming past in a dusty 1904 motorcar, smash-cutting to pale zombie-eyed Thomas Hicks carried aloft beside a `"ZAHAR"` amber bottle, landing on the cracked `"ST. LOUIS 1904"` arch.
- **Script:** 179 spoken Uzbek words (Latin alphabet, straight `'`, zero hyphens, zero punctuation in captions, 28 apostrophe words incl. `o'g'irlab`).
- **Pacing:** ~208–220 WPM active speech; crisp turns (`Lekin...`, `Shuning uchun...`, `Shunda ham...`, `Lekin bu hali hammasi emas.`, `Eng g'alati tomoni...`).
- **Closer:** 13 words (<15), hard stop, **ZERO CTA**: *"O'ttiz ikki sportchidan atigi o'n to'rttasi finishga yetdi. Bunaqa telba marafon boshqa bo'lmadi."*
- **Captions:** ONE word at a time, pure `#FFFFFF` white, ~66 px, 11 px `#160C0E` stroke, centered at `y ≈ 1150 px`, zero background box, zero yellow highlight, zero punctuation.

## Agent 2 — `humor_and_gags_agent` (Visual Comedy & In-World Context)
7 strictly diegetic 3D in-world gags (**ZERO top HUD bars, ZERO floating UI badges, ZERO floating `Zzz` sprites**):
1. **Start-Line Chaos (Set A):** Crooked `"START • 1904"` banner, giant boiling `"32°C"` mercury thermometer popping its brass cap with steam puffs, iron tailor shears + `"−40 CM"` cuff tag beside Félix, sleepy official nodding, and a sweating striped alley cat fanning itself on a crate.
2. **Brutal Hydration Math (Set B):** Oversized wooden signpost `"SUV → 19 KM"` / `"OLIMPIADA YO'LI"` pointing straight at barren haze, rickety Mile-12 well labeled `"QURUQ"` hoisting an upside-down bucket puffing dust, and a laughing ink-outlined crow on the sign.
3. **1904 Uber (Set B):** Vintage green-and-brass open roadster with `"TAXI"` bumper plate & hanging `"VIP O'RIN"` door placard; Fred Lorz waving politely with a porcelain teacup while rivals choke in billowing sepia dust.
4. **Orchard Power Nap (Set C):** Tilted `"YANGI OLMA"` wooden crate with a wide-eyed cartoon worm peeking out of the top apple, `"SHOVQIN QILMANG"` wooden grass stake, and Félix's beret/straw hat physically lifting on each deep exhale.
5. **Beware of Dog — Too Late (Set C→B):** Bitten yellow `"DIQQAT: IT!"` / `"YUGUR!"` fence sign with a missing concave bite chunk; loose slat rattling open as the scruffy ink-outlined wild hound lunges after Len Taunyane.
6. **Olympic Sports Nutrition (Set C):** Trainer's `"VITAMIN?"` crate holding the amber skull-labeled `"ZAHAR"` bottle, stoneware `"KONYAK"` jug popping its cork, cracked raw egg yolk, and an A-frame slate chalkboard (`"QOLGANLAR:"`) crossing out `32`, `24`, `18` down to circled **`14!`**.
7. **14 / 32 Slam & Goodest Champion (Set D):** Heavy `"14 / 32 • YETIB KELDI • 1904"` wooden banner with 3D crimson wax seal slamming down onto the arch beam (camera jolt + dust puff), physical confetti settling flat onto the cinder track, and the **callback wild hound** calmly sitting beside the `"1-O'RIN?"` gold medal table wearing a ribbon.

## Agent 3 — `set_dressing_agent` (World Density, Props & Textures)
- **Zero flat black doorways:** Triumphal brick archway penetrates a real 4.6 m deep coffered barrel vault opening onto a brightly lit sandstone courtyard with 3 pierced arches, glowing ticket booth, barrels, crates, bunting, and sky visible beyond.
- **Zero bare cone trees / triangle mountains:** Gnarled `TubeGeometry` trunks + crooked limbs + 20–28 asymmetric overlapping foliage clusters in 4 shading tiers; 5 harmonic rolling hill depth bands tinted warm peach → lavender → indigo haze.
- **Procedural Canvas PBR/Bump Textures (`src/textures.ts`):** Cracked red Flemish-bond brick with moss creases (`T1`), cinder track with scuffed chalk lanes (`T2`), rutted dusty Missouri dirt road (`T3`), peeling painted wood planks (`T4`), wrought iron & brushed brass (`T5`), woven burlap (`T6`), gnarled bark (`T7`), mottled meadow grass (`T8`), fieldstone & dressed limestone (`T9`), vintage chalkboards & signs (`T10`), spotted crimson/russet/green apples (`T11`), striped bunting & crimson velvet (`T12`).
- **4 Compact Dense Sets:** Set A (Day Stadium Start), Set B (Hot Dusty Missouri Road & Mile-12 Well), Set C (Golden Apple Orchard & Trainer Outpost), Set D (Golden-Dusk/Twilight Stadium Finish, Ornate 3-Tier Podium, Breakable Finish Tape & 300 Falling/Flat-Resting Confetti Strips).

## Agent 4 — `camera_and_cinematography_agent` (Dynamic Framing & Transitions)
- **16 dynamic shots** (avg ~3.2 s each), strictly synchronized to actual `vo_timing.json` word boundaries!
- Low-angle track swoop (Hook), OTS past official's clipboard, macro pan thermometer/well, foreground wipe behind fence post into deep perspective rack focus (`"SUV → 19 KM"` → dusty runners), tracking roadster OTS, punch-in Lorz bust with Dutch roll & micro-shake, orchard tilt-down rack focus (rotten apples → napping Félix), whip-pan sideways into wild-dog chase, tense low push-in on Hicks & trainers, huge close-up freeze on `"ZAHAR"`, pixel-locked match cut (glowing amber `"ZAHAR"` orb → dusk archway lantern), dynamic two-shot tape snap with paddling feet, and high-angle crane pull-back finale with stamp slam jolt.
- **Safe zone:** Hero faces strictly in `y = 25%–52%` (`480–998 px`); captions at `y = 1150 px` (`59.9%`) never collide.
- **Depth of Field (`LightPost`):** Custom deterministic WebGL post-pass shader with bokeh blur (close-ups `ap 14–18`, mediums `10–12`, wides `8.5–10`), unclipped colored bloom, and subtle violet shadow-floor lift.

## Agent 5 — `acting_and_lighting_agent` (Flat-Paint `LitCard` Characters & Rim Light)
- **Locked `LitCard` Style:** `#FCF9F4` head base, `#E2D3DB` lilac crescent shade opposite key light, two-pass bottom-heavy `#160C0E` ink outline, noodle limbs, mitten hands (no separate fingers), matte `roughness: 0.94`, `color: '#D8D3CE'` albedo clamp so faces never bloom!
- **Acting Law:** Characters **dead still** between accents (zero idle bob/sway); **1-frame discrete face swap** on exact key word; **body follows ~12 frames later** (wind-up → fast overshoot snap → dead-still hold).
- **Expressions:** `NEUTRAL_FOCUS`, `OFFICIAL_GLARE`, `SMUG_GRIN`, `SHOCK_RING` (huge double-ring eyes + pinpoint pupils + jaw drop + sweat drop), `PANIC_GRIT` (gridded clenched teeth), `TERROR_SPRINT`, `EATING_CHOMP`, `STOMACH_CRAMP`, `DIZZY_KO` (concentric spiral eyes + overhead halo spiral), `FRANTIC_URGE`.
- **Single-Source-of-Truth Prop Locks:** Computed directly from 2-bone FK/IK mitten hand endpoints (clipboard, stopwatch, pistol, checkered flag, motorcar steering wheel, apple, amber `"ZAHAR"` bottle w/ HDR glint, raw egg, brandy flask).
- **Lighting & Shadows:** Real alpha-tested `customDepthMaterial` cutout shadows from every character, soft radial violet foot contact pools (`2 cm` above ground), violet shadow floor lifted to RGB ~`28–36/255` (`B > G`), colored rim lights per set, and unclipped HDR bloom strictly on lantern flames / headlamps / amber bottle glint.

## Agent 6 — `qa_and_audit_agent` (Contact Sheet & Polish Auditor)
- **Pass 1 (`contact_sheet_v1.jpg`, 16 mid-shots):** Flagged P0 systemic defects: `LitCard` `512×768` canvas scissor-cut heads/arms, dusk shots `S02/S13/S14/S15/S16` backlit (`p95 = 95–133`), sign overflows (`ST. LOUIS • 1904`, `QURUQ`, `ZAHAR`), wax seal covering `1904`, thermometer typo `ISSU` + overlapping mercury tube, floating well bucket, dead-brown un-envmapped brass on `VintageCar`, floating alley cat, and `S11` reclining Carvajal cropped left.
- **Fixes Applied (all 20 items):**
  - Expanded `LitCard` canvas to `768×1024` (`PlaneGeometry 2.04×2.72`) + `#FFFFFF` albedo for bright `#FCF9F4` faces; shifted reclining pivot right (`translate(290,-145), scale 0.68`).
  - Added warm front-3/4 key lights on dusk `StadiumSet` & `MissouriRoadSet` (`S02` `p95` `116→189`, `S13` `101→182`, `S14` `95→190`, `S15` `134→192`, `S16` `147→186`).
  - Auto-fit sign text (`maxWidth`), fixed `ISSU→ISSIQ!` & offset mercury tube, added well rope, enriched `KONYAK` jug with neck/cork/handle/label, moved wax seal clear to upper-right, fixed `VintageCar` brass glow + front `TAXI` plate + stalk headlamps.
  - Lowered rolling hills to reveal sky, smoothed tree foliage (`icosahedron(..., 2)`), softened orchard grass strokes, grounded cat onto right barrel, pulled back all 16 shots for zero face/caption collisions, lowered foley target to `-31.5 LUFS` (`LRA=10`).
- **Pass 2 (`contact_sheet_v2.jpg`):** All **16/16 shots `violet=True` (`B > G`)**, zero crushed blacks, zero head/arm cropping (plus S11 re-verified after pivot fix), clear bright faces & readable Uzbek diegetic signage, audio verified **`-14.0 LUFS`**, **`Peak -2.9 dBFS`**.
