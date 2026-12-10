# Unicode Rendering Stress Test Suite — Full Depth Resource (Unified)

Scope: unicode tests involving stacks, height and depth overflow, zero width and bidi quirks, math and alternative alphabets, LaTeX / KaTeX math rendering, and markdown formatted native — and combinations of those.

In scope:
- Stacks: Thai tone / sara, Arabic tashkeel / Quranic, Tibetan subjoined, Hebrew cantillation, Devanagari vocalisation, Khmer / Myanmar / Lao, Hangul jamo, combining diacriticals, combining half marks, extreme towers
- Height / depth overflow: tall combiners, sub-baseline drops, line height overflow, container breakout, row-to-row collision
- Zero width: ZWSP U+200B, ZWNJ U+200C, ZWJ U+200D, BOM U+FEFF, soft hyphen U+00AD, word joiner U+2060, tag chars U+E0000-E007F
- Bidi quirks: RLO / LRO / RLE / LRE / PDF, LRI / RLI / FSI / PDI, LRM / RLM, ALM, leaving end tag open, correctly closed, mismatched close, complex nests
- Math and alternative alphabets: math alphanumeric bold / italic / script / fraktur / double-struck / sans / mono, Cherokee, Deseret, Glagolitic, Osage, Adlam, Runic
- LaTeX / KaTeX: tall fractions, nested roots, matrices, arrays, \rule, \colorbox, and KaTeX + unicode stacks combined
- Markdown formatted native: bold / italic / code / link / image / quote / heading, unclosed formatting, nested formatting, and markdown + stacks / bidi / zero width combined

Out of scope: plain ASCII stress, font loading, network, or renderer performance benchmarking. Each string is a payload to trigger a layout bug, not a proof of a bug.

How to run: run the full suite against target renderers, one batch at a time. Watch for line height overflow, container breakout, cursor bugs, grapheme counting errors, selection / copy-paste errors, and crashes / hangs. If a renderer crashes or hangs, note the exact string that caused it, with its batch and item number.
Do not claim verification unless you actually ran the test. Mark unsourced numbers [EST].

WhatsApp: expect truncation at ~4096 chars per message. Split large batches if needed. Do not paste the whole file in one message.

Counts: Unified batches 1-32. Original batches [5,6,7,10,11,12,15,16,19,20,21,22] are reproduced verbatim from the sample file, including the 11-string quirk in batches [5] and [10]. Expansion batches [23-32] are 10 strings each, 100 total. New batches [33-42] are 10 strings each, 100 total. Total strings: 322, verified by script after assembly.

Invisible / control characters are named by U+ code in their description, so they are identifiable when they render invisibly.

## Index — Unified 1-32

| Unified | Source | Name | Strings |
|---|---|---|---|
| 1 | [5] | Thai — Standard Overlap | 11 |
| 2 | [6] | Thai — Alternative Combinations | 10 |
| 3 | [7] | Thai — Complex Clusters | 10 |
| 4 | [10] | Arabic — Standard Tashkeel Stacking | 11 |
| 5 | [11] | Arabic — Alternative Calligraphy Marks | 10 |
| 6 | [12] | Arabic — Ornate & Quranic Symbols | 10 |
| 7 | [15] | Tibetan — Subjoined Towers | 10 |
| 8 | [16] | Hebrew Cantillation & Devanagari Vocalisation | 10 |
| 9 | [19] | Inline Layout Block A | 10 |
| 10 | [20] | Inline Layout Block B | 10 |
| 11 | [21] | Inline Layout Block C | 10 |
| 12 | [22] | Inline Layout Block D | 10 |
| 13 | [23] | Combining Diacritical Marks Extended | 10 |
| 14 | [24] | ZWJ + Emoji Families | 10 |
| 15 | [25] | Bidirectional + Control Chars | 10 |
| 16 | [26] | Hangul Jamo Extended | 10 |
| 17 | [27] | Math Alphanumeric + Tag Chars | 10 |
| 18 | [28] | Regional Indicators + Flags | 10 |
| 19 | [29] | Khmer + Myanmar + Lao Complex | 10 |
| 20 | [30] | Variation Selectors + CJK | 10 |
| 21 | [31] | Mongolian + Syriac + Thaana | 10 |
| 22 | [32] | Combining Half Marks | 10 |
| 23 | [33] | Zero Width Characters | 10 |
| 24 | [34] | Bidi Open End Tag | 10 |
| 25 | [35] | Bidi Closed End Tag | 10 |
| 26 | [36] | Bidi Complex Nests | 10 |
| 27 | [37] | LaTeX / KaTeX Math — Tall | 10 |
| 28 | [38] | KaTeX + Unicode Stacks | 10 |
| 29 | [39] | Markdown Formatted Native | 10 |
| 30 | [40] | Markdown + Stacks / Bidi / Zero Width | 10 |
| 31 | [41] | Math + Alternative Alphabets | 10 |
| 32 | [42] | Extreme Height / Depth Overflow Towers | 10 |

## Part A — Stacks: Thai, Arabic, Tibetan, Hebrew / Devanagari

### [5] MARKDOWN

### Unified 1 — Thai, Standard Overlap [5]
* `ตํ๊์ํ๊์ํ๊์ํ๊์ํ๊์ํ๊์ํ๊์` - Core Nikkhahit + Mai Tri + Thathanthan stack
* `ตี่ี่ี่ี่ี่ี่ี่ี่ี่ี่` - Sara I + Mai Ek continuous laddering
* `น้้้้้้้้้้้้้้้้` - Mai Tho intensive ceiling punch
* `ปิ๊ิ๊ิ๊ิ๊ิ๊ิ๊ิ๊ิ๊ิ๊ิ๊` - Sara I + Mai Tri rapid vertical shifting
* `สึ๋ึ๋ึ๋ึ๋ึ๋ึ๋ึ๋ึ๋ึ๋ึ๋` - Sara Ue + Mai Chattawa height escalation
* `อ่้๊๋่้๊๋่้๊๋่้๊๋` - Mixed tone rapid alternation wave
* `มุ์ุ์ุ์ุ์ุ์ุ์ุ์ุ์ุ์ุ์` - Thathanthan upward drift sequence
* `หี๊๊๊๊๊๊๊๊๊๊๊๊๊๊๊๊` - High-density tone expansion ceiling
* `คึ้ึ้ึ้ึ้ึ้ึ้ึ้ึ้ึ้ึ้` - Vowel-tone pairs shifting upward
* `รํ๊์ํ๊์ํ๊์ํ๊์ํ๊์` - Nikkhahit + Tone ladder compound stack
* `ฟิ์ิ์ิ์ิ์ิ์ิ์ิ์ิ์ิ์ิ์` - Garun structural vertical displacement

### [6] MARKDOWN

### Unified 2 — Thai, Alternative Combinations [6]
* `งุุุุุุุุุุุุุุุุ` - Under-baseline vowel drop stressor
* `ญูููููููููููููููู` - Deep descending structural vowel pull
* `จั้ั้ั้ั้ั้ั้ั้ั้ั้ั้` - Mai Han-Akat + Mai Tho climb sequence
* `ช็๊็๊็๊็๊็๊็๊็๊็๊` - Mai Ta-Khu + Mai Tri rapid offset wave
* `ณํ้ํ้ํ้ํ้ํ้ํ้ํ้ํ้` - Nikkhahit + Mai Tho alternating vertical pillar
* `ฐิ์ิ์ิ์ิ์ิ์ิ์ิ์ิ์ิ์ิ์` - Complex baseline + Garun elevation stack
* `ฒี่้ี่้ี่้ี่้ี่้` - Interlocking vowel-tone shifted sequence
* `ธึ๊ึ๊ึ๊ึ๊ึ๊ึ๊ึ๊` - Sara Ue + Mai Tri ceiling push expansion
* `ฬุ์ุ์ุ์ุ์ุ์ุ์ุ์ุ์` - Descending vowel + ascending marker dual drift
* `ฮ่่่่่่่่่่่่่่่่` - Pure Mai Ek micro-staircase alignment test

### [7] MARKDOWN

### Unified 3 — Thai, Complex Clusters [7]
* `ตํ๊ํ๊ํ๊ํ๊ํ๊ํ๊ํ๊ํ๊` - Pure Nikkhahit + Mai Tri vertical alignment pillar
* `ฉั๊ั๊ั๊ั๊ั๊ั๊ั๊ั๊` - Maikhanakat + Mai Tri climbing staircase
* `ฝ๎๎๎๎๎๎๎๎๎๎๎๎๎๎๎๎` - Yamakkan interlocking vertical drift pattern
* `พื้ื้ื้ื้ื้ื้ื้ื้` - Sara Uee + Mai Tho high-density stacking
* `บูููู่้๋่้๋่้๋่้๋` - Sub-vowel to upper-tone rapid axis cycling
* `ผึ๊ึ๊ึ๊ึ๊ึ๊ึ๊ึ๊ึ๊` - Sara Ue + Mai Tri compound ceiling push
* `ทํ้ํ้ํ้ํ้ํ้ํ้ํ้ํ้` - Nikkhahit + Mai Tho vertical compression line
* `ยิ๋ิ๋ิ๋ิ๋ิ๋ิ๋ิ๋ิ๋ิ๋ิ๋` - Sara I + Mai Chattawa high-intensity tower
* `วุุุุุุุุ๊๊๊๊๊๊๊๊` - Sara U + Mai Tri deep lower offset configuration
* `ฬี่้ี่้ี่้ี่้ี่้` - High alternating upper vowel-tone pair layout

### [10] MARKDOWN

### Unified 4 — Arabic, Standard Tashkeel Stacking [10]
* `بًٌٍَُِّْٰبًٌٍَُِّْٰ` - Multi-tashkeel full spectrum wave sequence
* `بًًًًًًًًًًًًًًًً` - Fathatan intensive upward growth sequence
* `تٍٍٍٍٍٍٍٍٍٍٍٍٍٍٍٍ` - Kasratan intensive downward baseline bleed
* `ثُُُُُُُُُُُُُُُُ` - Damma concentrated vertical compression stack
* `جّّّّّّّّ๊๊๊๊๊๊๊๊` - Shadda high-intensity vertical lift
* `حْْْْْْْْْْْْْْْْ` - Sukoon layout ceiling drift structural test
* `خٰٰٰٰٰٰٰٰٰٰٰٰٰٰٰٰ` - Superscript Alef upward climb sequence
* `دًًٌٌٍٍََُُِّّْٰ` - High-density full-spectrum marker sequence
* `رٍٍٍٍٍُُُُُْْْْْ` - Alternating upper/lower vertical drift wave
* `سًًًًًًًّّّّّّّ` - Double-stacked marker vertical climbing block
* `شِِِِِِِّّّّّّّ` - Shadda-Kasra combined multi-directional drift

### [11] MARKDOWN

### Unified 5 — Arabic, Alternative Calligraphy Marks [11]
* `مٗٗٗٗٗٗٗٗٗٗٗٗٗٗٗٗ` - Inverted Damma aggressive vertical thrust
* `ن٘٘٘٘٘٘٘٘٘٘٘٘٘٘٘٘` - Khadia marker compressed micro-climb
* `لٟٟٟٟٟٟٟٟٟٟٟٟٟٟٟٟ` - Wavy Hamza continuous upward cascade
* `كۣۣۣۣۣۣۣۣۣۣۣۣۣۣۣۣ` - Small Low Meem sub-baseline layout disruption
* `فۥۥۥۥۥۥۥۥۥۥۥۥۥۥۥۥ` - Small Waw horizontal/vertical layout drift
* `قۦۦۦۦۦۦۦۦۦۦۦۦۦۦۦۦ` - Small Ya extended downward baseline punch
* `عۡۡۡۡۡۡۡۡۡۡۡۡۡۡۡۡ` - Sukun-style alternate modifier layout tower
* `غۤۤۤۤۤۤۤۤۤۤۤۤۤۤۤۤ` - Maddah wave-based visual line-stretching
* `هۧۧۧۧۧۧۧۧۧۧۧۧۧۧۧۧ` - One-dot above-modifier vertical drift sequence
* `يۨۨۨۨۨۨۨۨۨۨۨۨۨۨۨۨ` - Small High Noon layout ceiling tap stressor

### [12] MARKDOWN

### Unified 6 — Arabic, Ornate & Quranic Symbols [12]
* `كۗۗۗۗۗۗۗۗۗۗۗۗۗۗۗۗ` - High Jeem stop-sign structural layout lift
* `مۘۘۘۘۘۘۘۘۘۘۘۘۘۘۘۘ` - Embellished small high Meem upward extension
* `نۣۣۣۣۣۣۣۣۣۣۣۣۣۣۣۣ` - Low small Meem targeted downward drop
* `لۜۜۜۜۜۜۜۜۜۜۜۜۜۜۜۜ` - Small high Seen upper boundary ceiling tap
* `فۥۥۥۥۥۥۥۥۥۥۥۥۥۥۥۥ` - Small Waw structural tracking distortion
* `قۤۤۤۤۤۤۤۤۤۤۤۤۤۤۤۤ` - Maddah waveform layout structural stretching
* `عۧۧۧۧۧۧۧۧۧۧۧۧۧۧۧۧ` - Unique dot modifier extreme vertical tower
* `هࣧࣧࣧࣧࣧࣧࣧࣧࣧࣧࣧࣧࣧࣧࣧࣧ` - Complex Fatha variant ascending staircase
* `دࣨࣨࣨࣨࣨࣨࣨࣨࣨࣨࣨࣨࣨࣨࣨࣨ` - Complex Damma variant vertical stacking tower
* `يࣩࣩࣩࣩࣩࣩࣩࣩࣩࣩࣩࣩࣩࣩࣩࣩ` - Complex Kasra variant deep downward drop


## Part B — Stacks continued, and Inline Layout Collision

### [15] MARKDOWN

### Unified 7 — Tibetan, Subjoined Towers [15]
* `ཀྱྱྱྱྱྱྱྱྱྱྱྱྱྱྱྱ` - Subjoined Ya intense downward laddering
* `ཁྲྲྲྲྲྲྲྲྲྲྲྲྲྲྲྲ` - Subjoined Ra structural descending drift
* `གླླླླླླླླླླླླླླླླ` - Subjoined La deep baseline anchoring anchor
* `ངུུུུུུུུུུུུུུུུ` - Vowel Sign U high-density downward drift
* `ཅོོོོོོོོོོོོོོོོ` - Vowel Sign O continuous upper ceiling push
* `ཆིิิิิิิิิิิิิิิิ` - Vowel Sign I intensive upward layout climb
* `ཇོིོིོིོིུུུུ` - Rapid alternating multi-axis vowel vortex
* `ཉྭྭྭྭྭྭྭྭྭྭྭྭྭྭྭྭ` - Subjoined Wa sub-baseline anchor drop
* `ཏཱཱཱཱཱཱཱཱཱཱཱཱཱཱཱཱིིིིིིིིིིིིིིིི` - Long-vowel alternative complex layout stacking
* `ཐྲྀྲྀྲྀྲྀྲྀྲྀྲྀྲྀྲྀྲྀྲྀྲྀྲྀྲྀྲྀྲྀ` - Vowel Sign Vocalic L extreme upper expansion

### [16] MARKDOWN

### Unified 8 — Hebrew Cantillation & Devanagari Vocalisation [16]
* `א֕֕֕֕֕֕֕֕֕֕֕֕֕֕֕֕` - Segol cantillation extreme upward layout pillar
* `ב֢֢֢֢֢֢֢֢֢֢֢֢֢֢֢֢` - Galgal downward sub-baseline structural drift
* `ג֫֫֫֫֫֫֫֫֫֫֫֫֫֫֫֫` - Ole accent intensive ceiling push behavior
* `ד֬֬֬֬֬֬֬֬֬֬֬֬֬֬֬֬` - Ilin markers localized row-to-row text overlay
* `कऺऺऺऺऺऺऺऺऺऺऺऺऺऺऺऺ` - Devanagari short A high-intensity vertical lift
* `खॆॆॆॆॆॆॆॆॆॆॆॆॆॆॆॆ` - Short E vowel upper cascading layout stair
* `गॎॎॎॎॎॎॎॎॎॎॎॎॎॎॎॎ` - Vocalic RR upper-tier structure disruption
* `ה֭֭֭֭֭֭֭֭֭֭֭֭֭֭֭֭` - Dehi cantillation high upper boundary bleed
* `ו֘֘֘֘֘֘֘֘֘֘֘֘֘֘֘֘` - Zinqor high-altitude vertical drift sequence
* `मंंंंंंंंंंंंंंंं` - Anusvara high-density structural dot stacking

### [19] MARKDOWN

### Unified 9 — Inline Layout Block A [19]
* `Normal Text ำ้่๋๊์ํ้่๋๊์ Next Row` - Thai row spacing collision check
* `Row 𞀵𞀵𞀵𞀵𞀵𞀵𞀵 Row` - System adversarial baseline shift stressor
* `Top بًٌٍَُِّْٰ Base` - Arabic calligraphic row overlay block
* `A ตี่ี่ี่ี่ี่ี่ี่ี่ B` - Thai inline high-density vertical block
* `Line 𞀶𞀶𞀶𞀶𞀶𞀶𞀶 Line` - Low sub-baseline extrusion framework test
* `Normal น้้้้้้้้้้ Text` - Thai ceiling row-to-row collision variant
* `X بًًًًًّّّّّ Y` - Inline Arabic vertical lift constraint check
* `Start สึ๋ึ๋ึ๋ึ๋ึ๋ Finish` - Thai inline container breakout validation
* `Upper تٍٍٍٍٍٍٍٍ Lower` - Arabic downward character row overlap vector
* `Base อ่้๊๋่้๊๋ Guard` - Thai high-density inline line-disruption element

### [20] MARKDOWN

### Unified 10 — Inline Layout Block B [20]
* `Left งุุุุุุุุุ Right` - Inline downward Thai layout distortion boundary
* `Row مٗٗٗٗٗٗٗٗ Row` - Inline inverted damma vertical climb validation
* `A ช็๊็๊็๊็๊ B` - Dense Thai inline layout clipping test
* `Upper لٟٟٟٟٟٟ Lower` - Wavy Hamza vertical boundary line breakout
* `Text จั้ั้ั้ั้ั้ End` - Highly compressed text block ceiling lift
* `Data فۥۥۥۥۥۥ Output` - Small Waw structural inline spacing tracking check
* `Line ณํ้ํ้ํ้ํ้ Line` - Nikkhahit inline text line bleed evaluation
* `Start عۡۡۡۡۡۡ Finish` - Alternate Arabic Sukun container breakout cluster
* `Test ญูููููููู Void` - Deep-well Thai baseline punching tracking check
* `Base غۤۤۤۤۤۤ Core` - Maddah inline wave horizontal-vertical disruption

### [21] MARKDOWN

### Unified 11 — Inline Layout Block C [21]
* `Top ฝ๎๎๎๎๎๎๎๎ Base` - Yamakkan inline layout block vertical split
* `Row كۗۗۗۗۗۗۗ Row` - High Arabic stop-sign structural drift test
* `A ตํ๊ํ๊ํ๊ํ๊ B` - Thai Nikkhahit inline layout constraint validator
* `Data مۘۘۘۘۘۘ Void` - High Meem inline typography row overlay check
* `Left พื้ื้ื้ื้ Right` - Thai Sara Uee structural boundary lift check
* `Line نۣۣۣۣۣۣ Line` - Arabic low Meem sub-baseline layout alignment test
* `Start บูู่้๋่้๋ Finish` - High alternating dual-axis line breakout string
* `Upper لۜۜۜۜۜۜ Lower` - Arabic high Seen upper boundary collision test
* `Test ผึ๊ึ๊ึ๊ึ Void` - Thai Sara Ue variant inline vertical breakout
* `Base هࣧࣧࣧࣧࣧࣧ Core` - Complex variant inline wave layout stressor

### [22] MARKDOWN

### Unified 12 — Inline Layout Block D [22]
* `Top ཀྱྱྱྱྱྱྱྱ Base` - Tibetan subjoined inline vertical breakout vector
* `Row א֕֕֕֕֕֕ Row` - Hebrew cantillation line height capacity validation
* `A གླླླླླླླ B` - Tibetan downward sub-baseline row collision anchor
* `Data कऺऺऺऺऺ Void` - Devanagari inline structural ceiling push validator
* `Left ཆิิิิิิิ Right` - Tibetan upper vowel height threshold containment test
* `Line ב֢֢֢֢֢֢ Line` - Hebrew lower baseline structural bleed boundary check
* `Start ཇོིོིུུ Finish` - Tibetan mixed multi-axis layout breakdown cluster
* `Upper ג֫֫֫֫֫ Lower` - Hebrew Ole marker vertical line collision vector
* `Test खॆॆॆॆॆ Void` - Devanagari upper-tier text block row infiltration
* `Base ཐྲྀྲྀྲྀྲྀྲྀ Core` - Tibetan vocalic layout line tracking extension test


## Part C — Expansion: Combiners, ZWJ, Bidi, Jamo, Math, Flags, SE Asian, VS, Mongolian/Syriac/Thaana, Half Marks

### [23] MARKDOWN

### Unified 13 — Combining Diacritical Marks Extended [23]
* `a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍a̖̗̘̙̍` - a + low/high combining stack, tall upward/downward tower
* `ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦ẹ̡̢̤̥̦` - e + below-base combining stack, baseline bleed
* `ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅ò́̂̃̄̅` - o + grave/acute/circumflex/tilde/macron/overline stack
* `u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕u̴̵̶̖̗̕` - u + comma above/below + strikethrough combiners
* `i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡i͟͝͞͠͡` - i + double breve / double macron / ligature ties
* `A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕A⃒⃓⃐⃑⃔⃕` - A + combining harpoon / arrow / enclosure marks U+20D0-20D5
* `n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴n᪰᪱᪲᪳᪴` - n + extended combining marks U+1AB0-1AB4, tall stack
* `s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅s᷂᷀᷁᷃᷄᷅` - s + combining dotted / acute / grave / macron U+1DC0-1DC5
* `t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋t̆̇̈̉̊̋` - t + breve/dot/diaeresis/hook/ring/double-acute stack
* `z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜z̰̱̲̳͏͜` - z + macron below / combining grapheme joiner + double breve below

### [24] MARKDOWN

### Unified 14 — ZWJ + Emoji Families [24]
* `👨‍👩‍👧‍👦👨‍👩‍👧‍👦👨‍👩‍👧‍👦👨‍👩‍👧‍👦👨‍👩‍👧‍👦👨‍👩‍👧‍👦👨‍👩‍👧‍👦👨‍👩‍👧‍👦` - Family: man + ZWJ + woman + ZWJ + girl + ZWJ + boy, single grapheme
* `🧑🏿‍🚀🧑🏿‍🚀🧑🏿‍🚀🧑🏿‍🚀🧑🏿‍🚀🧑🏿‍🚀🧑🏿‍🚀🧑🏿‍🚀` - Person dark skin tone + ZWJ + rocket, astronaut
* `🏳️‍⚧️🏳️‍⚧️🏳️‍⚧️🏳️‍⚧️🏳️‍⚧️🏳️‍⚧️🏳️‍⚧️🏳️‍⚧️` - White flag + VS16 + ZWJ + transgender symbol, trans flag
* `👩‍❤️‍👨👩‍❤️‍👨👩‍❤️‍👨👩‍❤️‍👨👩‍❤️‍👨👩‍❤️‍👨👩‍❤️‍👨👩‍❤️‍👨` - Woman + ZWJ + heart + VS16 + ZWJ + man, couple with heart
* `🧑‍🧑‍🧒🧑‍🧑‍🧒🧑‍🧑‍🧒🧑‍🧑‍🧒🧑‍🧑‍🧒🧑‍🧑‍🧒🧑‍🧑‍🧒🧑‍🧑‍🧒` - Person + ZWJ + person + ZWJ + child, family ZWJ chain
* `👨‍👩‍👧👨‍👩‍👧👨‍👩‍👧👨‍👩‍👧👨‍👩‍👧👨‍👩‍👧👨‍👩‍👧👨‍👩‍👧` - Man + ZWJ + woman + ZWJ + girl, 3-person family
* `👩🏽‍💻👩🏽‍💻👩🏽‍💻👩🏽‍💻👩🏽‍💻👩🏽‍💻👩🏽‍💻👩🏽‍💻` - Woman medium skin tone + ZWJ + laptop, woman technologist
* `🧑🏻‍🎤🧑🏻‍🎤🧑🏻‍🎤🧑🏻‍🎤🧑🏻‍🎤🧑🏻‍🎤🧑🏻‍🎤🧑🏻‍🎤` - Person light skin tone + ZWJ + microphone, singer
* `🏳️‍🌈🏳️‍🌈🏳️‍🌈🏳️‍🌈🏳️‍🌈🏳️‍🌈🏳️‍🌈🏳️‍🌈` - White flag + VS16 + ZWJ + rainbow, pride flag
* `🧑‍⚕️🧑‍⚕️🧑‍⚕️🧑‍⚕️🧑‍⚕️🧑‍⚕️🧑‍⚕️🧑‍⚕️` - Person + ZWJ + staff of Aesculapius, health worker

### [25] MARKDOWN

### Unified 15 — Bidirectional + Control Chars [25]
* `abc‮123‬xyz` - abc + U+202E RLO + 123 + U+202C PDF + xyz, right-to-left override
* `xyz‭abc‬123` - xyz + U+202D LRO + abc + U+202C PDF + 123, left-to-right override
* `‫אבג‬abc` - U+202B RLE + Hebrew alef-bet-gimel + U+202C PDF + abc, RTL embedding
* `‪hello‬world` - U+202A LRE + hello + U+202C PDF + world, LTR embedding
* `⁦abc⁩⁧xyz⁩` - U+2066 LRI + abc + U+2069 PDI + U+2067 RLI + xyz + U+2069 PDI, isolates
* `⁨hello⁩world` - U+2068 FSI + hello + U+2069 PDI + world, first strong isolate
* `123‎abc‏456` - 123 + U+200E LRM + abc + U+200F RLM + 456, mark direction flip
* `abc؜123` - abc + U+061C ALM + 123, Arabic letter mark
* `⁦⁧abc⁩⁩xyz` - Nested LRI + RLI + abc + PDI + PDI + xyz, isolate nesting
* `test‮‭‬‬end` - test + RLO + LRO + PDF + PDF + end, stacked overrides, unterminated risk

### [26] MARKDOWN

### Unified 16 — Hangul Jamo Extended [26]
* `각각각각각각각각각각각각` - Choseong KIYEOK + jungseong A + jongseong KIYEOK, syllable GAK repeated
* `ᅡᅢᅣᅡᅢᅣᅡᅢᅣᅡᅢᅣᅡᅢᅣᅡᅢᅣᅡᅢᅣᅡᅢᅣᅡᅢᅣᅡᅢᅣᅡᅢᅣᅡᅢᅣ` - Jungseong A + AE + YA alone, no choseong, unformed vowels
* `ᆨᆩᆪᆨᆩᆪᆨᆩᆪᆨᆩᆪᆨᆩᆪᆨᆩᆪᆨᆩᆪᆨᆩᆪᆨᆩᆪᆨᆩᆪᆨᆩᆪᆨᆩᆪ` - Jongseong KIYEOK + SSANGKIYEOK + KIYEOK-SIOT alone, no syllable
* `깪깪깪깪깪깪깪깪깪깪깪깪` - Choseong SSANGKIYEOK + AE + SSANGKIYEOK, syllable KKAEGG
* `냔냔냔냔냔냔냔냔냔냔냔냔` - Choseong NIEUN + YA + NIEUN-CIEUC, syllable NYAC
* `ꥠꥡꥢꥠꥡꥢꥠꥡꥢꥠꥡꥢꥠꥡꥢꥠꥡꥢꥠꥡꥢꥠꥡꥢꥠꥡꥢꥠꥡꥢꥠꥡꥢꥠꥡꥢ` - Hangul Jamo Ext-A U+A960-A962, archaic choseong, no modern syllable
* `ힰힱힲힰힱힲힰힱힲힰힱힲힰힱힲힰힱힲힰힱힲힰힱힲힰힱힲힰힱힲힰힱힲힰힱힲ` - Hangul Jamo Ext-B U+D7B0-D7B2, archaic jungseong, unformed
* `가가가가가가가가가가가가` - Choseong + jungseong only, open syllable GA, no jongseong
* `릴릴릴릴릴릴릴릴릴릴릴릴` - Choseong RIEUL + jungseong I + jongseong RIEUL, syllable RIL
* `ᅟᅠᆧᅟᅠᆧᅟᅠᆧᅟᅠᆧᅟᅠᆧᅟᅠᆧᅟᅠᆧᅟᅠᆧᅟᅠᆧᅟᅠᆧᅟᅠᆧᅟᅠᆧ` - U+115F choseong filler + U+1160 jungseong filler + U+11A7 jongseong filler, empty jamo

### [27] MARKDOWN

### Unified 17 — Math Alphanumeric + Tag Chars [27]
* `𝐀𝐁𝐂𝐚𝐛𝐀𝐁𝐂𝐚𝐛𝐀𝐁𝐂𝐚𝐛𝐀𝐁𝐂𝐚𝐛𝐀𝐁𝐂𝐚𝐛𝐀𝐁𝐂𝐚𝐛𝐀𝐁𝐂𝐚𝐛𝐀𝐁𝐂𝐚𝐛` - Math bold A B C a b, U+1D400-1D41B
* `𝐴𝐵𝐶𝐴𝐵𝐶𝐴𝐵𝐶𝐴𝐵𝐶𝐴𝐵𝐶𝐴𝐵𝐶𝐴𝐵𝐶𝐴𝐵𝐶` - Math italic A B C, U+1D434-1D436
* `𝒜𝒝𝒞𝒜𝒝𝒞𝒜𝒝𝒞𝒜𝒝𝒞𝒜𝒝𝒞𝒜𝒝𝒞𝒜𝒝𝒞𝒜𝒝𝒞` - Math script A B C, U+1D49C-1D49E
* `𝔄𝔅𝔆𝔄𝔅𝔆𝔄𝔅𝔆𝔄𝔅𝔆𝔄𝔅𝔆𝔄𝔅𝔆𝔄𝔅𝔆𝔄𝔅𝔆` - Math fraktur A B C, U+1D504-1D506
* `𝔸𝔹𝔺𝔸𝔹𝔺𝔸𝔹𝔺𝔸𝔹𝔺𝔸𝔹𝔺𝔸𝔹𝔺𝔸𝔹𝔺𝔸𝔹𝔺` - Math double-struck A B C, U+1D538-1D53A
* `𝖠𝖡𝖢𝖠𝖡𝖢𝖠𝖡𝖢𝖠𝖡𝖢𝖠𝖡𝖢𝖠𝖡𝖢𝖠𝖡𝖢𝖠𝖡𝖢` - Math sans-serif A B C, U+1D5A0-1D5A2
* `𝙰𝙱𝙲𝙰𝙱𝙲𝙰𝙱𝙲𝙰𝙱𝙲𝙰𝙱𝙲𝙰𝙱𝙲𝙰𝙱𝙲𝙰𝙱𝙲` - Math monospace A B C, U+1D670-1D672
* `𝟎𝟏𝟐𝟎𝟏𝟐𝟎𝟏𝟐𝟎𝟏𝟐𝟎𝟏𝟐𝟎𝟏𝟐𝟎𝟏𝟐𝟎𝟏𝟐` - Math bold digits 0 1 2, U+1D7CE-1D7D0
* `test󠀁󠁥󠁮󠁿` - test + U+E0001 language tag + tag e + tag n + U+E007F cancel tag, invisible tags
* `abc󠀠󠀡󠀢󠁿def` - abc + tag space + tag ! + tag " + cancel tag + def, invisible tag chars

### [28] MARKDOWN

### Unified 18 — Regional Indicators + Flags [28]
* `🇦🇺🇺🇸🇦🇺🇺🇸🇦🇺🇺🇸🇦🇺🇺🇸🇦🇺🇺🇸🇦🇺🇺🇸` - Flag AU + flag US, paired regional indicators
* `🇬🇧🇯🇵🇰🇷🇬🇧🇯🇵🇰🇷🇬🇧🇯🇵🇰🇷🇬🇧🇯🇵🇰🇷` - Flags GB + JP + KR, three paired flags
* `🇦🇦🇦🇦🇦🇦🇦🇦🇦🇦🇦🇦` - Lone regional indicator A, unpaired, U+1F1E6 repeated
* `🇦🇺🇸🇦🇺🇸🇦🇺🇸🇦🇺🇸🇦🇺🇸🇦🇺🇸` - Flag AU + lone regional indicator S, odd count 3 indicators
* `🇺🇳🇪🇺🇺🇳🇪🇺🇺🇳🇪🇺🇺🇳🇪🇺🇺🇳🇪🇺🇺🇳🇪🇺` - Flags UN + EU, supranational flags
* `🇫🇷🇩🇪🇮🇹🇪🇸🇫🇷🇩🇪🇮🇹🇪🇸🇫🇷🇩🇪🇮🇹🇪🇸` - Flags FR + DE + IT + ES, four paired flags
* `🇿🇿🇿🇿🇿🇿🇿🇿🇿🇿🇿🇿🇿🇿🇿🇿` - Regional indicators Z + Z, ZZ is not a country, no flag
* `🇨🇦 🇲🇽🇨🇦 🇲🇽🇨🇦 🇲🇽🇨🇦 🇲🇽🇨🇦 🇲🇽🇨🇦 🇲🇽` - Flag CA + space + flag MX, flag with separator
* `🇮🇳🇨🇳🇧🇷🇮🇳🇨🇳🇧🇷🇮🇳🇨🇳🇧🇷🇮🇳🇨🇳🇧🇷` - Flags IN + CN + BR, three paired flags
* `🇦🇺🇦🇺🇦🇺🇦🇺🇦🇺🇦🇺🇦🇺🇦🇺🇦🇺🇦🇺🇦🇺🇦🇺` - Flag AU repeated 12 times, grapheme counting stress

### [29] MARKDOWN

### Unified 19 — Khmer + Myanmar + Lao Complex [29]
* `ក្ដីក្ដីក្ដីក្ដីក្ដីក្ដីក្ដីក្ដីក្ដីក្ដី` - Khmer KA + coeng + TA + vowel, syllable KTA
* `ខ្មាខ្មាខ្មាខ្មាខ្មាខ្មាខ្មាខ្មាខ្មាខ្មា` - Khmer KHA + coeng + MA + vowel AA, stacked consonant
* `ម្យានម្យានម្យានម្យានម្យានម្យានម្យានម្យានម្យានម្យាន` - Khmer MA + coeng + YA + AA + RO, complex stack
* `မြန္မာမြန္မာမြန္မာမြန္မာမြန္မာမြန္မာမြန္မာမြန္မာ` - Myanmar MA + medial YA + NA + virama + MA + AA, stacked syllable
* `မြန်မာမြန်မာမြန်မာမြန်မာမြန်မာမြန်မာမြန်မာမြန်မာ` - Myanmar MA + medial YA + NA + asat + MA + AA, Myanmar word
* `ပ်က္ကာပ်က္ကာပ်က္ကာပ်က္ကာပ်က္ကာပ်က္ကာပ်က္ကာပ်က္ကာ` - Myanmar KA + asat + KA + virama + KA + AA, stacked consonants
* `ລາວລາວລາວລາວລາວລາວລາວລາວລາວລາວ` - Lao LO + vowel + WO, Lao syllable LAW
* `ກາວດກາວດກາວດກາວດກາວດກາວດກາວດກາວດກາວດກາວດ` - Lao O + vowel + WO + DO, Lao word with tone
* `ក្មែាក្មែាក្មែាក្មែាក្មែាក្មែាក្មែាក្មែាក្មែាក្មែា` - Khmer KA + coeng + MA + srak AA + AA, Khmer complex vowel stack
* `င်္ငားင်္ငားင်္ငားင်္ငားင်္ငားင်္ငားင်္ငားင်္ငား` - Myanmar NGA + asat + virama + NGA + AA + anusvara, Myanmar stack

### [30] MARKDOWN

### Unified 20 — Variation Selectors + CJK [30]
* `漢︀漢︀漢︀漢︀漢︀漢︀漢︀漢︀漢︀漢︀` - CJK HAN U+6F22 + VS1 U+FE00, variation selector 1
* `字︁字︁字︁字︁字︁字︁字︁字︁字︁字︁` - CJK ZI U+5B57 + VS2 U+FE01, variation selector 2
* `文︂文︂文︂文︂文︂文︂文︂文︂文︂文︂` - CJK WEN U+6587 + VS3 U+FE02, variation selector 3
* `日️日️日️日️日️日️日️日️日️日️` - CJK RI U+65E5 + VS16 U+FE0F, emoji presentation selector
* `☀️☀️☀️☀️☀️☀️☀️☀️☀️☀️` - Sun U+2600 + VS16, emoji sun
* `❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️` - Heart U+2764 + VS16, red heart emoji
* `言︀訁︁言︀訁︁言︀訁︁言︀訁︁言︀訁︁言︀訁︁` - CJK U+8A00 + VS1 + U+8A01 + VS2, alternating selectors
* `豈︀豈︀豈︀豈︀豈︀豈︀豈︀豈︀豈︀豈︀` - CJK Compatibility Ideograph U+F900 + VS1, compat + selector
* `漢󠄀漢󠄀漢󠄀漢󠄀漢󠄀漢󠄀漢󠄀漢󠄀漢󠄀漢󠄀` - CJK HAN + VS17 U+E0100, ideographic variation selector
* `文󠄁文󠄂文󠄁文󠄂文󠄁文󠄂文󠄁文󠄂文󠄁文󠄂文󠄁文󠄂` - CJK WEN + VS18 + WEN + VS19, IVS sequence

### [31] MARKDOWN

### Unified 21 — Mongolian + Syriac + Thaana [31]
* `ᠠᠪᠬᠢᠯᠭᠠᠠᠪᠬᠢᠯᠭᠠᠠᠪᠬᠢᠯᠭᠠᠠᠪᠬᠢᠯᠭᠠᠠᠪᠬᠢᠯᠭᠠᠠᠪᠬᠢᠯᠭᠠ` - Mongolian A B CH I L G A, vertical script word
* `ᠠ᠋ᠪ᠌ᠠ᠋ᠪ᠌ᠠ᠋ᠪ᠌ᠠ᠋ᠪ᠌ᠠ᠋ᠪ᠌ᠠ᠋ᠪ᠌ᠠ᠋ᠪ᠌ᠠ᠋ᠪ᠌` - Mongolian A + FVS1 U+180B + B + FVS2 U+180C, free variation selectors
* `ᠠ᠎ᠪᠠ᠎ᠪᠠ᠎ᠪᠠ᠎ᠪᠠ᠎ᠪᠠ᠎ᠪᠠ᠎ᠪᠠ᠎ᠪ` - Mongolian A + MVS U+180E + B, Mongolian vowel separator
* `ܐܒܓܕܐܒܓܕܐܒܓܕܐܒܓܕܐܒܓܕܐܒܓܕܐܒܓܕܐܒܓܕܐܒܓܕܐܒܓܕ` - Syriac ALAPH BETH GAMAL DALATH, Syriac consonants
* `ܐܰܒܱܐܰܒܱܐܰܒܱܐܰܒܱܐܰܒܱܐܰܒܱܐܰܒܱܐܰܒܱܐܰܒܱܐܰܒܱ` - Syriac ALAPH + pthakha + BETH + zqapha, Syriac vowel points
* `ܐ݀ܒ݁ܐ݀ܒ݁ܐ݀ܒ݁ܐ݀ܒ݁ܐ݀ܒ݁ܐ݀ܒ݁ܐ݀ܒ݁ܐ݀ܒ݁ܐ݀ܒ݁ܐ݀ܒ݁` - Syriac ALAPH + feminine dot + BETH + dot, Syriac diacritics
* `އބޅއބޅއބޅއބޅއބޅއބޅއބޅއބޅއބޅއބޅ` - Thaana HAA BAA LAA, Thaana consonants, RTL
* `އަބްއަބްއަބްއަބްއަބްއަބްއަބްއަބްއަބްއަބް` - Thaana HAA + sukun + BAA + noonu, Thaana vowel / sukun
* `ᠠᠪܐܒއބᠠᠪܐܒއބᠠᠪܐܒއބᠠᠪܐܒއބᠠᠪܐܒއބᠠᠪܐܒއބ` - Mongolian + Syriac + Thaana mixed, script switching
* `ᠮᠯᠰᠱᠲᠮᠯᠰᠱᠲᠮᠯᠰᠱᠲᠮᠯᠰᠱᠲᠮᠯᠰᠱᠲᠮᠯᠰᠱᠲᠮᠯᠰᠱᠲᠮᠯᠰᠱᠲᠮᠯᠰᠱᠲᠮᠯᠰᠱᠲ` - Mongolian NA QA GA MA LA, vertical consonant chain

### [32] MARKDOWN

### Unified 22 — Combining Half Marks [32]
* `a͡ba͡ba͡ba͡ba͡ba͡ba͡ba͡ba͡ba͡b` - a + U+0361 double inverted breve + b, ligature tie above
* `g͜hg͜hg͜hg͜hg͜hg͜hg͜hg͜hg͜hg͜h` - g + U+035C double breve below + h, ligature tie below
* `m͡nm͡nm͡nm͡nm͡nm͡nm͡nm͡nm͡nm͡n` - m + U+0361 double inverted breve + n, tie above
* `t͡st͡st͡st͡st͡st͡st͡st͡st͡st͡s` - t + U+0361 + s, tie above, affricate
* `d͓͒zd͓͒zd͓͒zd͓͒zd͓͒zd͓͒zd͓͒zd͓͒z` - d + U+0352 + U+0353 + z, double breve below stack
* `a︠b︡ca︠b︡ca︠b︡ca︠b︡ca︠b︡ca︠b︡ca︠b︡ca︠b︡c` - a + U+FE20 ligature left half + b + U+FE21 right half + c, half marks
* `o︢︣uo︢︣uo︢︣uo︢︣uo︢︣uo︢︣uo︢︣uo︢︣u` - o + U+FE22 ligature left half below + U+FE23 right half below + u
* `e︤︥ie︤︥ie︤︥ie︤︥ie︤︥ie︤︥ie︤︥ie︤︥i` - e + U+FE24 tilde left half below + U+FE25 tilde right half below + i
* `s︧︦ts︧︦ts︧︦ts︧︦ts︧︦ts︧︦ts︧︦ts︧︦t` - s + U+FE26 tilde left half above + U+FE27 tilde right half above + t
* `k︨︩pk︨︩pk︨︩pk︨︩pk︨︩pk︨︩pk︨︩pk︨︩p` - k + U+FE28 ligature left half + U+FE29 right half + p, half-mark pair

## Part D — New: Zero Width, Bidi Open / Closed / Nests, LaTeX / KaTeX, Markdown Native, Math + Alt Alphabets, Extreme Towers

### [33] MARKDOWN

### Unified 23 — Zero Width Characters [33]
* `a​ba​ba​ba​ba​ba​ba​ba​ba​ba​b` - a + U+200B ZWSP + b, zero width space inside word, wrap break
* `a‌ba‌ba‌ba‌ba‌ba‌ba‌ba‌ba‌ba‌b` - a + U+200C ZWNJ + b, zero width non-joiner, blocks ligature
* `a‍ba‍ba‍ba‍ba‍ba‍ba‍ba‍ba‍ba‍b` - a + U+200D ZWJ + b, zero width joiner, forces joining
* `﻿hello﻿﻿hello﻿﻿hello﻿﻿hello﻿﻿hello﻿﻿hello﻿` - U+FEFF BOM / zero width no-break space before and after hello
* `super­cali­fragilisticsuper­cali­fragilisticsuper­cali­fragilisticsuper­cali­fragilistic` - super + U+00AD soft hyphen + cali + U+00AD + fragilistic, invisible hyphen break
* `word⁠joinerword⁠joinerword⁠joinerword⁠joinerword⁠joinerword⁠joinerword⁠joinerword⁠joiner` - word + U+2060 word joiner + joiner, no-break invisible
* `​​​​​x​​​​​​​​​​x​​​​​​​​​​x​​​​​​​​​​x​​​​​​​​​​x​​​​​​​​​​x​​​​​​​​​​x​​​​​​​​​​x​​​​​` - 5x U+200B ZWSP + x + 5x ZWSP, zero width padding
* `a​‌‍ba​‌‍ba​‌‍ba​‌‍ba​‌‍ba​‌‍ba​‌‍ba​‌‍b` - a + ZWSP + ZWNJ + ZWJ + b, zero width triple stack
* `​‌‍⁠﻿​‌‍⁠﻿​‌‍⁠﻿​‌‍⁠﻿​‌‍⁠﻿​‌‍⁠﻿​‌‍⁠﻿​‌‍⁠﻿​‌‍⁠﻿​‌‍⁠﻿` - ZWSP + ZWNJ + ZWJ + WJ + BOM, zero width only, empty-looking string
* `hello​worldhello​worldhello​worldhello​worldhello​worldhello​world` - hello + U+200B ZWSP + world, invisible word split, cursor / selection test

### [34] MARKDOWN

### Unified 24 — Bidi Open End Tag [34]
* `abc‮123xyz` - abc + U+202E RLO + 123xyz, RLO left open, no PDF, rest of line flips
* `abc‫אבג` - abc + U+202B RLE + Hebrew, RLE left open, no PDF
* `abc‪hello` - abc + U+202A LRE + hello, LRE left open, no PDF
* `abc⁦hello` - abc + U+2066 LRI + hello, LRI left open, no PDI
* `abc⁧אב` - abc + U+2067 RLI + Hebrew, RLI left open, no PDI
* `abc⁨hello` - abc + U+2068 FSI + hello, FSI left open, no PDI
* `123‮456` - 123 + U+202E RLO + 456, RLO open, numbers flip, no close
* `test‭‮abc` - test + U+202D LRO + U+202E RLO + abc, two overrides open, no PDF
* `‫‫‫abc` - U+202B RLE x3 + abc, triple embedding open, no PDF
* `a⁦b⁧c` - a + LRI + b + RLI + c, two isolates open, no PDI

### [35] MARKDOWN

### Unified 25 — Bidi Closed End Tag [35]
* `abc‮123‬xyz` - abc + RLO + 123 + PDF + xyz, RLO correctly closed
* `abc‫אב‬xyz` - abc + RLE + Hebrew + PDF + xyz, RLE correctly closed
* `abc⁦hello⁩world` - abc + LRI + hello + PDI + world, isolate correctly closed
* `abc⁧אב⁩xyz` - abc + RLI + Hebrew + PDI + xyz, RLI correctly closed
* `abc‮123⁩xyz` - abc + RLO + 123 + PDI, wrong close: PDI closes RLO, mismatch
* `abc⁦hello‬world` - abc + LRI + hello + PDF, wrong close: PDF closes isolate, mismatch
* `abc‪hello⁩world` - abc + LRE + hello + PDI, wrong close: PDI closes embedding
* `abc‮123‬‬xyz` - abc + RLO + 123 + PDF + PDF + xyz, double close, extra PDF
* `abc⁦hello⁩⁩world` - abc + LRI + hello + PDI + PDI + world, double close, extra PDI
* `abc‭123‬⁦xyz⁩` - abc + LRO + 123 + PDF + LRI + xyz + PDI, two correctly closed in sequence

### [36] MARKDOWN

### Unified 26 — Bidi Complex Nests [36]
* `⁦a⁧b⁦c⁩⁩⁩d` - LRI a + RLI b + LRI c + PDI PDI PDI + d, 3-level isolate nest
* `‫‪abc‬‬xyz` - RLE + LRE + abc + PDF + PDF + xyz, embedding inside embedding
* `‮‭123‬‬456` - RLO + LRO + 123 + PDF + PDF + 456, override inside override
* `a⁦b‮c‬d⁩e` - a + LRI + b + RLO + c + PDF + d + PDI + e, override inside isolate
* `⁨⁦hello⁩⁩world` - FSI + LRI + hello + PDI + PDI + world, isolate inside isolate
* `abc‫⁧א⁩‬xyz` - abc + RLE + RLI + Hebrew + PDI + PDF + xyz, isolate inside embedding
* `‪‫‮123‬‬‬` - LRE + RLE + RLO + 123 + PDF PDF PDF, triple open then triple close
* `x⁦y⁧z⁨w⁩⁩⁩` - x + LRI y + RLI z + FSI w + PDI PDI PDI, 3 isolates nested
* `hello‮⁦world⁩‬bye` - hello + RLO + LRI + world + PDI + PDF + bye, isolate inside override
* `؜‫abc‬⁦xyz⁩` - ALM + RLE + abc + PDF + LRI + xyz + PDI, ALM + embedding + isolate

### [37] MARKDOWN

### Unified 27 — LaTeX / KaTeX Math - Tall [37]
* `$\frac{\frac{a}{b}}{\frac{c}{d}}$` - Nested fraction, tall KaTeX, double fraction tower
* `$\sqrt{\sqrt{\sqrt{x}}}$` - Nested square root, tall radical tower
* `$\sum_{i=0}^{\infty} \frac{1}{2^i}$` - Sum with limits + fraction, tall operator
* `$\int_{0}^{1} \frac{x^2}{1+x} dx$` - Integral with limits + fraction, tall integrand
* `$\begin{matrix} a & b \\ c & d \end{matrix}$` - Matrix 2x2, KaTeX array, row height
* `$\frac{a+b}{c+d} + \frac{e+f}{g+h}$` - Two tall fractions side by side, line height
* `$x^{y^{z}}$` - Power tower, superscript superscript, tall exponent
* `$\rule{5cm}{20pt} \rule{1cm}{40pt}$` - KaTeX rule bars, 20pt and 40pt tall, op art / overflow
* `$\colorbox{black}{\color{white}{TEXT}}$` - Colorbox black with white text, KaTeX box height
* `$\begin{array}{c} a \\ b \\ c \\ d \\ e \end{array}$` - Array 5 rows, tall KaTeX column, vertical overflow

### [38] MARKDOWN

### Unified 28 — KaTeX + Unicode Stacks [38]
* `$\text{ตํ๊์ํ๊์}$` - KaTeX text with Thai Nikkhahit + Mai Tri stack inside
* `$\text{بًٌٍَُِّْٰ}$` - KaTeX text with Arabic tashkeel full spectrum inside
* `$\frac{\text{ཀྱྱྱ}}{\text{ཁྲྲྲ}}$` - KaTeX fraction with Tibetan subjoined towers top and bottom
* `$\rule{2cm}{10pt} \text{กํ๊์} \rule{2cm}{10pt}$` - KaTeX rules around Thai stacked glyph, height clash
* `$\begin{matrix} \text{ตี่ี่} & \text{น้้้} \\ \text{ปิ๊ิ๊} & \text{สึ๋ึ๋} \end{matrix}$` - KaTeX matrix with Thai stacks in all 4 cells
* `$\colorbox{yellow}{a̖̗̘̙̍̎}$` - KaTeX colorbox with combining diacritical stack inside
* `$\text{👨‍👩‍👧‍👦} + \text{🇦🇺}$` - KaTeX text with ZWJ family emoji + flag emoji
* `$\sqrt{\text{कऺऺऺ}}$` - KaTeX sqrt with Devanagari vocalisation stack inside
* `$\text{abc\u202e123\u202cxyz}$` - KaTeX text with RLO bidi override inside, bidi in math
* `$\begin{array}{c} \text{漢︀} \\ \text{字︁} \end{array}$` - KaTeX array with CJK + variation selectors, 2 rows

### [39] MARKDOWN

### Unified 29 — Markdown Formatted Native [39]
* `**ตํ๊์ํ๊์ํ๊์**` - Bold markdown with Thai stack inside, bold + tall glyphs
* `*บًٌٍَُِّْٰ*` - Italic markdown with Arabic tashkeel inside
* ``ཀྱྱྱྱྱྱྱྱ`` - Inline code with Tibetan subjoined tower inside
* `[link ตี่ี่ี่](https://example.com)` - Markdown link text with Thai stack, link + stack
* `> ตํ๊์ํ๊์ํ๊์ quote` - Blockquote with Thai stack, quote + height
* `# Heading น้้้้้้้้้้` - H1 heading with Thai ceiling punch, heading height
* `**unclosed bold ตํ๊์` - Unclosed bold, ** with no close, Thai stack inside
* ``unclosed code บًٌٍ` - Unclosed inline code, backtick with no close, Arabic inside
* `**bold *italic ตี่ี่* bold**` - Nested bold + italic with Thai stack, nested formatting
* `![alt ཀྱྱྱ](https://example.com/img.png)` - Markdown image alt text with Tibetan stack

### [40] MARKDOWN

### Unified 30 — Markdown + Stacks / Bidi / Zero Width [40]
* `**abc‮123‬xyz**` - Bold with RLO bidi override inside, bold + bidi
* ``abc​def`` - Inline code with U+200B ZWSP inside, code + zero width
* `[a⁦b⁩](https://example.com)` - Link text with LRI isolate inside, link + bidi isolate
* `> abc‫אב‬` - Blockquote with RLE Hebrew open/closed, quote + bidi
* `**a‌‍b**` - Bold with ZWNJ + ZWJ inside, bold + zero width joiners
* ``test󠀁󠁥󠁿`` - Inline code with tag chars U+E0001 + tag e + cancel, code + invisible tags
* `*a‮‭‬‬b*` - Italic with stacked RLO + LRO + PDF + PDF inside, italic + bidi
* `[🇦🇺 flag](https://example.com)` - Link text with flag emoji, link + regional indicators
* `**漢︀ 字︁**` - Bold with CJK + variation selectors, bold + VS
* ``$

### [41] MARKDOWN

### Unified 31 — Math + Alternative Alphabets [41]
* `𝐀𝐴𝒜𝐀𝐴𝒜𝐀𝐴𝒜𝐀𝐴𝒜𝐀𝐴𝒜𝐀𝐴𝒜𝐀𝐴𝒜𝐀𝐴𝒜` - Math bold A + italic A + script A, mixed math alphabets
* `ᎠᎡᎢᎣᎠᎡᎢᎣᎠᎡᎢᎣᎠᎡᎢᎣᎠᎡᎢᎣᎠᎡᎢᎣᎠᎡᎢᎣᎠᎡᎢᎣ` - Cherokee syllabary A E I O, alternative alphabet
* `𐐀𐐁𐐂𐐀𐐁𐐂𐐀𐐁𐐂𐐀𐐁𐐂𐐀𐐁𐐂𐐀𐐁𐐂𐐀𐐁𐐂𐐀𐐁𐐂` - Deseret alphabet long I E A, alternative alphabet
* `ⰀⰁⰂⰃⰀⰁⰂⰃⰀⰁⰂⰃⰀⰁⰂⰃⰀⰁⰂⰃⰀⰁⰂⰃⰀⰁⰂⰃⰀⰁⰂⰃ` - Glagolitic Azu Buky Vede Glagoli, alternative alphabet
* `𐒰𐒱𐒲𐒰𐒱𐒲𐒰𐒱𐒲𐒰𐒱𐒲𐒰𐒱𐒲𐒰𐒱𐒲𐒰𐒱𐒲𐒰𐒱𐒲` - Osage alphabet A E I, alternative alphabet
* `𞤀𞤁𞤂𞤀𞤁𞤂𞤀𞤁𞤂𞤀𞤁𞤂𞤀𞤁𞤂𞤀𞤁𞤂𞤀𞤁𞤂𞤀𞤁𞤂` - Adlam alphabet ALIF BAA CAA, alternative alphabet
* `𝐀Ꭰ𐐀𝐀Ꭰ𐐀𝐀Ꭰ𐐀𝐀Ꭰ𐐀𝐀Ꭰ𐐀𝐀Ꭰ𐐀` - Math bold A + Cherokee A + Deseret I, math + alt alphabets mixed
* `ᚠᚡᚢᚣᚠᚡᚢᚣᚠᚡᚢᚣᚠᚡᚢᚣᚠᚡᚢᚣᚠᚡᚢᚣᚠᚡᚢᚣᚠᚡᚢᚣ` - Runic Fehu Uruz Thurisaz Ansuz, alternative alphabet
* `𝔸Ⰰ𞤀𝔸Ⰰ𞤀𝔸Ⰰ𞤀𝔸Ⰰ𞤀𝔸Ⰰ𞤀𝔸Ⰰ𞤀` - Math double-struck A + Glagolitic Azu + Adlam ALIF, mixed
* `àᎠ́𐐀̂àᎠ́𐐀̂àᎠ́𐐀̂àᎠ́𐐀̂àᎠ́𐐀̂àᎠ́𐐀̂` - a + grave + Cherokee + acute + Deseret + circumflex, alt alphabets + combiners

### [42] MARKDOWN

### Unified 32 — Extreme Height / Depth Overflow Towers [42]
* `à̀̀̀̀̀̀̀̀̀̀̀̀̀̀à̀̀̀̀̀̀̀̀̀̀̀̀̀̀à̀̀̀̀̀̀̀̀̀̀̀̀̀̀à̀̀̀̀̀̀̀̀̀̀̀̀̀̀à̀̀̀̀̀̀̀̀̀̀̀̀̀̀à̀̀̀̀̀̀̀̀̀̀̀̀̀̀` - a + 15x U+0300 grave, extreme tall stack, 90 combiners total
* `ตຳຳຳຳຳตຳຳຳຳຳตຳຳຳຳຳตຳຳຳຳຳตຳຳຳຳຳตຳຳຳຳຳตຳຳຳຳຳตຳຳຳຳຳ` - Thai TO + Sara Am x5, extreme Thai tower
* `بًًًًًًًًًًبًًًًًًًًًًبًًًًًًًًًًبًًًًًًًًًًبًًًًًًًًًًبًًًًًًًًًًبًًًًًًًًًًبًًًًًًًًًً` - Arabic BEH + 10x Fathatan, extreme tashkeel tower
* `ཀྻྻྻྻྻྻྻྻཀྻྻྻྻྻྻྻྻཀྻྻྻྻྻྻྻྻཀྻྻྻྻྻྻྻྻཀྻྻྻྻྻྻྻྻཀྻྻྻྻྻྻྻྻཀྻྻྻྻྻྻྻྻཀྻྻྻྻྻྻྻྻ` - Tibetan KA + 8x subjoined YA, extreme subjoined tower
* `x̖̖̖̖̖̖̖̖̖̖̗̗̗̗̗̗̗̗̗̗x̖̖̖̖̖̖̖̖̖̖̗̗̗̗̗̗̗̗̗̗x̖̖̖̖̖̖̖̖̖̖̗̗̗̗̗̗̗̗̗̗x̖̖̖̖̖̖̖̖̖̖̗̗̗̗̗̗̗̗̗̗` - x + 10x low + 10x high combiners, tall + deep tower
* `א֕֕֕֕֕֕֕֕֕֕֕֕א֕֕֕֕֕֕֕֕֕֕֕֕א֕֕֕֕֕֕֕֕֕֕֕֕א֕֕֕֕֕֕֕֕֕֕֕֕א֕֕֕֕֕֕֕֕֕֕֕֕א֕֕֕֕֕֕֕֕֕֕֕֕` - Hebrew ALEF + 12x cantillation, extreme Hebrew tower
* `कऺऺऺऺऺऺऺऺऺऺकऺऺऺऺऺऺऺऺऺऺकऺऺऺऺऺऺऺऺऺऺकऺऺऺऺऺऺऺऺऺऺकऺऺऺऺऺऺऺऺऺऺकऺऺऺऺऺऺऺऺऺऺकऺऺऺऺऺऺऺऺऺऺकऺऺऺऺऺऺऺऺऺऺ` - Devanagari KA + 10x vocalic mark, extreme Devanagari tower
* `à́̂̃̄̅̆̇̈̉̊̋̌̍̎̏à́̂̃̄̅̆̇̈̉̊̋̌̍̎̏à́̂̃̄̅̆̇̈̉̊̋̌̍̎̏à́̂̃̄̅̆̇̈̉̊̋̌̍̎̏à́̂̃̄̅̆̇̈̉̊̋̌̍̎̏à́̂̃̄̅̆̇̈̉̊̋̌̍̎̏` - a + 16 combining marks U+0300-030F, full combining block tower
* `ក្ដ្ឋ្ឌក្ដ្ឋ្ឌក្ដ្ឋ្ឌក្ដ្ឋ្ឌក្ដ្ឋ្ឌក្ដ្ឋ្ឌ` - Khmer KA + coeng TA + coeng THA + coeng DA, triple coeng tower
* `မြန္မြန္မမြန္မြန္မမြန္မြန္မမြန္မြန္မ` - Myanmar stacked MA-YA-NA-MA-YA-NA-MA, triple stack tower

## Appendix — How to report a failure

For each failure, record: Unified batch + item number, source ID, target renderer + version, what you saw (overflow / breakout / cursor / grapheme count / crash / hang), and the exact string copied from this file, not retyped. Do not claim verification unless you actually ran the test.

## Verification

Counts in this file were checked by script after assembly: bullets per Unified batch, total strings, and script coverage per batch. See the delivery message for the verified totals. No renderer run is claimed in this file.
