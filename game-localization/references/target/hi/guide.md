# Hindi as the target language

What changes when the target is Hindi: Devanagari must be shaped (conjuncts, reordered vowel signs, marks around a joined headline), there is no case, register runs from Sanskritized to everyday, and verbs mark gender, even the speaker's own. Default: standard Hindi (मानक हिंदी), Western digits. Engine method: core/encoding-fonts.md, 12. Sources: [notes.md](notes.md).

## 1. Scope and variants
- Tag `hi` (`hi-IN`); LANGID 0x0439, code page 1200 in VERSIONINFO. Unicode-only Windows locale: ANSI code page 0, OEM 1 (WIN); no A-API path carries Hindi.
- **Steam**: "Game Support Only": no API code, no client UI, not reported by Steamworks (STEAMW). The patch selects Hindi itself.
- **One variant**: standard Hindi in Devanagari, India. Urdu (Perso-Arabic) is a separate target; Romanized "Hinglish" is chat usage.
- **Register**: Sanskritized शुद्ध हिंदी (government, Microsoft: संसाधित), everyday Hindustani with Persian words (वक़्त; films, SOAS), transliterated English (सेटिंग्स). Default: everyday standard Hindi (NF-HI), Sanskritized words for formal, archaic or priestly voices, English game terms transliterated (section 7).
- **Thin market evidence**: few commercial Hindi games (SBC, RAJI, ROBLOX); style guides and community files (MC, STK, LUANTI) disagree on register (notes).
- Work folder `_hi\`; test prefix `<ABBR>HI_TEST`; readme `README_HI.txt`. Path test: a Devanagari user name; Documents as `दस्तावेज़` (unconfirmed).

## 2. Encoding and character set
- **Set** (CLDR): vowels अ-औ, ऑ; consonants क-ह plus क़ ख़ ग़ ज़ ड़ ढ़ फ़; vowel signs ा-ौ, ॉ; ं ँ ः ् ़; । ॥ ॰, ASCII punctuation, “ ” ‘ ’ …, ₹. No case.
- **Unicode only**: UTF-8 (E0 A4/A5 xx) or UTF-16 (09xx). Avoid ISCII (code page 57002; no Python codec) and font-hack encodings (Kruti Dev, DevLys, Chanakya: glyphs on ASCII codes in visual order; `fgUnh` = हिन्दी) (WPKD, LFU).
- **Scheme**: Unicode engine → UTF-8/16 plus a shaper. ANSI or DOS engine → shape in the hook or at build time and draw glyph IDs or cached bitmaps (core 12); conjunct forms need a few hundred glyphs, collected by shaping the whole translation.
- **Size**: an akshara is 1-6 code points; हिंदी = 5 code points, 15 UTF-8 bytes (computed). Check byte-sized buffers.
- **NFC**: U+0958-095F are composition exclusions, so NFC stores क़ as क + ़ (computed, UCD); ऩ ऱ ऴ stay atomic. Normalize before matching (R12A).
- **Nukta policy**: ड़ ढ़ always. ज़ फ़ in loans (ब्राउज़र, MS-HI; फ़्रेंच, NF-HI), though MS-HI writes फोटो, फाइल; क़ ख़ ग़ only in fixed words (ख़ास, MS-HI).
- **Nasals**: ँ where nothing rises above the headline (हाँ, जाएँ; MS-HI), ं where a sign does (में, हैं) (R12A); NF-HI allows ं throughout. Anusvara vs nasal conjunct (हिंदी / हिन्दी) is mixed in sources (CLDR: हिन्दी but सितंबर): one per title, lint the other.
- **Danda** U+0964, never `|` (MOZ-HI); ॥ is U+0965 (DEVA-LREQ). Abbreviations: ॰ (रु॰, CLDR क॰) or "." (डॉ., MS-HI, NF-HI).
- **Digits**: Western (CONST Art. 343, CLDR `latn`, WIN, MOZ-HI, MC); ०-९ only for a deliberate in-world look.
- **ZWJ/ZWNJ** after a virama select half form or visible virama (UCH12, MS-OT): keep them.
- **Traps**: Latin-1 toupper turns UTF-8 lead E0 into C0 (computed); byte cuts split aksharas; A-API narrowing gives `?`.
- **Keyboard**: INSCRIPT 00000439, Hindi Traditional 00010439 (KBD), phonetic IMEs; one key can emit several code points, arriving only via WM_CHAR / text input.

## 3. Fonts and glyphs
Free licences only, OFL.txt shipped (GF); Nirmala UI and Mangal are Windows fonts (core 5).
- **Shaping is mandatory** (UCH12, MS-OT): conjuncts and half forms via virama (क्ष स्त); reph drawn above (धर्म); below-base ra (प्र); short-i ि stored after its consonant but drawn before the whole cluster (स्थिति). Per-code-point drawing breaks all of these (section 9).
- **Engines that shape**: GDI/DirectWrite (W APIs), browsers/Electron, Unreal FullShaping (UE-SHAPE), Godot 4 (GODOT), Unity UI Toolkit's Advanced Text Generator (UNITY-ATG). TextMeshPro: no Indic shaping found (unconfirmed). Others: core 12.
- **Fonts** (OFL, GF): UI Noto Sans Devanagari, Mukta, Hind, Poppins; serif (fantasy) Noto Serif Devanagari, Tiro Devanagari Hindi, Martel, Eczar; display Rozha One, Baloo 2; condensed HUD Khand, Teko; handwriting Kalam. Pairing is working practice.
- **Pixel sizes**: no free Devanagari pixel font with conjuncts found; Unifont has one glyph per code point (UNIFONT); FS Pixel Sans Unicode (OFL) claims Hindi, unchecked (FSPIX). Render a vector font through the shaper (≥ 12 px), or use the DOSBox overlay for 8 px games (core 6).
- **Vertical room**: vowel signs, nasals and reph rise above the headline, ु ू ृ and nukta hang below; Nirmala UI needs a 45 px line for a 32 px em (computed). Raise line height and fix dependent layout (EoB1).
- Devanagari reads smaller at one em: add 1-2 px in small UI text (working practice). Advances must join the headline: no tracking, outline gap or per-glyph shadow (core 7). No italics (R12A, NF-HI): emphasize with colour or quotes.

## 4. Layout
- **Length** (computed, MC, 6,189 strings): code points +8.5%, spacing characters −7.5%, words +27% vs English. Width at one em: Nirmala UI vs Segoe UI −2% (+1% for short labels); Mangal vs Arial −26%. Measure with the shipped font.
- **Breaking** at spaces only, never inside a syllable; conjuncts stay whole unless a visible virama splits them (DEVA-LREQ). Unicode 15.1+ grapheme clusters keep conjuncts; older iterators split them (UAX29). Compounds may break after a hyphen (माता-पिता) (R12A); no hyphenation.
- **At breaks**: danda stays with its word (DEVA-LREQ); closing quotes, ? ! % not at line start, opening quotes not at line end, ₹ with its number (R12A).
- **No capitals**: translate ALL-CAPS strings normally (MOZ-HI); keep emphasis with colour or size.
- **No letter spacing**: it breaks the headline and can split conjuncts (R12A); turn off tracking and spaced title styles.
- **No underlines** (DEVA-LREQ): they hit marks below; hotkeys as [K] (section 7). **No justification**.
- **Subtitles** (NF-HI): 2 × 42 characters; 22 cps adults, 18 children; 1-10 in words; 10वीं; % as प्रतिशत; single …; no italics. Code-point counts inflate Hindi.
- **Numbers**: Indian grouping 1,00,000 (CLDR, WIN); compact हज़ार लाख करोड़ (CLDR); `50%`, `16 MB` (MS-HI).
- **Dates** `31 दिसंबर 2026`, short d/M/yy (CLDR; Windows dd-MM-yyyy). **Time** `10:30 बजे` (MOZ-HI) or 24-hour (WIN). **Currency** ₹1,234.00 (CLDR). **Ordinals** agree: पहला / पहली, 5वाँ / 5वीं.

## 5. Register and voice
- **Three "you"s** (WPHG): आप respect, plural agreement (आप जाइए, आप गए); तुम familiar (जाओ); तू intimate, contemptuous, or to a god (जा).
- **UI and narrator**: आप (MOZ-HI; MC 194 आप vs 1 तुम; STK, LUANTI). Buttons in polite -ें (सहेजें, हटाएँ; MS-HI), not -ो (MOZ-HI: ढूँढें, not ढूँढो). Imperatives carry no gender.
- **NPCs**: strangers, merchants, servants: आप; friends, party: तुम; enemies, contempt: तू. A switch आप → तुम marks closeness; record each pair in the character sheet.
- **Gender** shows on past, future and progressive verbs and -आ adjectives: मैं गया / गई, तुम जाओगे / जाओगी, आप गए / गईं (WPHG). First person shows it too: the player character's own lines need the player's gender.
- **Unknown gender**: rewrite with invariant forms (imperative, ने + transitive, आपको मिला, nouns, तैयार), as MS-HI asks; otherwise one string per gender. Never slash forms. Generic masculine only as a last resort (MC: आप मर गए!).
- **Honorific plural** for respected third persons and gods (राजा आ गए हैं); contempt, singular. The sheet records self-reference (मैं / royal हम) and titles.
- **Archaic and royal**: Sanskritized words, महाराज, श्रीमान, स्वामी; Persianate हुज़ूर for Mughal-like courts. Dialect only as flavour (NF-HI). Modern settings may mix English (KW); fantasy avoids ओके, सॉरी.
- **Profanity**: as strong as the source (NF-HI); never caste or community slurs.

### Religion and fictional faiths (owner's rules)
भगवान, ईश्वर, परमेश्वर, प्रभु name God and Hindu deities alike; देवता / देवी are generic (Hindi Bible: परमेश्वर for God, अन्य देवता for "other gods", ERV-HI). Real deities in games drew protests (SMITE, OW); a gurdwara level in Hitman 2 was altered (HITMAN). Rules (core/translation.md, "Religious vocabulary…"); full word lists in section 8:
- **Faithful, uncut**: gods, worship, demons, magic, meat (beef too), alcohol, gambling stay; add a content notice (section 10).
- **Fictional deities**: देवता (obl. pl. देवताओं), देवी, देवगण, देवमंडल (pantheon); a single god: its name, रचयिता or सृष्टिकर्ता. Never भगवान, ईश्वर, परमेश्वर, परमात्मा, प्रभु, ख़ुदा, अल्लाह.
- **No real deities**: no names (राम, शिव, दुर्गा, गणेश…) or epithet compounds (सूर्यदेव, यमराज); write सूर्य का देवता, मृत्यु का देवता.
- **No sacred formulae or symbols**: ॐ, स्वस्तिक, जय श्री राम, हर हर महादेव, राम राम, तथास्तु…; "Oh gods" is never हे भगवान.

| Fictional faith | Hindi |
|---|---|
| Thank the gods / Gods willing | देवताओं का शुक्र है / देवताओं ने चाहा तो |
| By the gods! / Oh gods! | देवताओं की सौगंध! / हे देवताओ! |
| Good heavens! / Holy cow! | बाप रे! (never पवित्र गाय) |
| Gods know / gods-forsaken | कौन जाने / देवताओं का त्यागा हुआ, वीरान |
| Gods bless you / Rest in peace | देवता तुम्हारा भला करें / उसकी आत्मा को शांति मिले |

- **Real-world God** (Earth settings): "Oh my God" → हे भगवान!; Christian scripture परमेश्वर (ERV-HI); Muslim speakers ख़ुदा / अल्लाह. Real Hindu deities named by the source keep their names, with honorific grammar, and go in the notice.
- **Ritual words**: neutral and usable: प्रार्थना, उपासना, आराधना, पूजा करना (verb, ERV-HI), मंदिर, वेदी, मूर्ति, बलि (ERV-HI), भेंट, चढ़ावा, आशीर्वाद, श्राप, भविष्यवाणी, पवित्र ग्रंथ, स्वर्ग, नरक, आत्मा, पाप, मठ, संत, पुजारी / पुजारिन. Hindu-specific, kept out: आरती, प्रसाद, यज्ञ, व्रत (use उपवास), पुरोहित, मोक्ष… (section 8). मंत्र is fine for a magic spell (MC), not for a faith's prayer.
- **Creatures**: demon दानव; evil spirit दुष्टात्मा (ERV-HI); devil शैतान; monster राक्षस (दानव if the game has its own rakshasa); असुर only for asuras (the Asur people claim them as ancestors, ASUR); ghost भूत; ghoul पिशाच; vampire वैम्पायर; undead जीवित मुर्दे or अनडेड, never अमृत (nectar of immortality); नाग only for nagas; dragon ड्रैगन (MC); angel देवदूत; nymph or fairy परी, not अप्सरा. Never किन्नर: the hijra/transgender community's self-name (KINNAR).
- **Other faiths**: Islamic, Sikh, Jain, Buddhist and Christian words (मस्जिद, गुरुद्वारा, भिक्षु, पादरी, आमीन…) only where the source has that religion (MC's पादरी for Cleric is the mistake).
- **Beef**: translate, never cut. Items बीफ़ (culinary word, SHABD); stressing the animal गाय का मांस; गोमांस (legal and headline word, MC) in formal registers; buffalo भैंस का मांस (बीफ़ is also said of it, WIRE). Butchering: गाय काटना, मवेशियों का वध; no गोहत्या, गोमाता, गौरक्षक unless the source has that idea. Most states restrict cattle slaughter and beef allegations have led to violence (WPCOW): name beef in the notice. Pork, alcohol, gambling as written.
- **Caste**: never render fictional classes, ranks or slaves with caste words. Untouchability is abolished (Art. 17, CONST); caste insults are crimes (POA); ministries advised against "Dalit" and "Harijan" (IB2018).

| Fictional concept | Use | Never |
|---|---|---|
| priestly / warrior class | पुजारी वर्ग / योद्धा वर्ग, कुलीन | ब्राह्मण / क्षत्रिय, राजपूत |
| merchant / labouring class | व्यापारी वर्ग / मज़दूर, सेवक | वैश्य, बनिया / शूद्र |
| outcast, untouchable, pariah | बहिष्कृत | अछूत, दलित, हरिजन |
| caste / casteless | वर्ग, दर्जा / वर्गहीन | जाति, वर्ण |
| tribe / race (elves, dwarves) | कबीला / प्रजाति | जनजाति, आदिवासी / जाति |
| slave / noble / commoner | ग़ुलाम, दास / कुलीन / आम लोग, प्रजा | — |

- **Slurs for fictional peoples**: render the meaning as a new insult (knife-ear → नुकीले कानवाला), never a real caste, community or region slur; barbarian is बर्बर, not म्लेच्छ.

## 6. Runtime-assembled text
- **Plurals** (CLDR): one = 0 and 1, other. STK's n != 1 puts 0 in the plural; LUANTI's n > 1 matches CLDR. सिक्का / सिक्के, तीर / तीर, चाबी / चाबियाँ, तलवार / तलवारें.
- **Oblique case** before postpositions: लड़का → लड़के को; plural -ओं (10 सिक्कों के लिए). Store direct and oblique, singular and plural for slot nouns; names do not inflect.
- **का / की / के** agree with the possessed noun: `%s की तलवार`, `%s का भाला`, `%s के जूते`. A possessed noun in a slot needs a gender/number tag.
- **ने** (transitive perfective): the verb agrees with the object, or stays masculine singular when the object takes को, so `%1$s को %2$s ने मार डाला` and `%s ने खेल छोड़ दिया` are gender-free (MC). Intransitive verbs agree with the subject (`%s खेल में शामिल हुआ`, MC: masculine for all). Prefer ने + transitive (`%s ने खेल में प्रवेश किया`) or tag names.
- **Pickups**: `आपको %s मिला` agrees with the item: use `मिला: %s` or tag items. **Player gender**: one string per gender where the player speaks or is described; add a sex token if none exists.
- **Reflexive**: `आप अपनी तलवार उठाएँ`, not `आपकी` (MS-HI). Pronoun + postposition joined (उसको, आपका), noun + postposition apart (राजा को).
- **Order** (SOV, modifiers first): Long Sword → लंबी तलवार; Sword of Fire → आग की तलवार; Raistlin's Staff → रैस्टलिन की छड़ी. Reorder with `%1$s %2$s`.
- **Lists**: `{0}, {1} और {2}` (CLDR). Number + noun in the CLDR form, adjectives agree (5 सोने के सिक्के).

## 7. Terms and conventions
- **Style sheet**: danda or period, nukta and nasal policy, digits, quotes, transliterated vs translated terms.
- **Sentence end**: । by default (books, press, MOZ-HI, MC 223 vs 64); MS-HI uses "." as house style. Never mixed. No space before । ? ! , ; :, one after (NF-HI, R12A).
- **Quotes** “ ” ‘ ’ (CLDR, NF-HI); straight " " if the font lacks them. Avoid em dashes (MS-HI); ellipsis … (NF-HI).
- **Transliteration** by pronunciation (NF-HI): ऑ for /ɒ/, ज़ फ़ for z f, ट ड for English t d. Product and key names stay Latin (MOZ-HI, MS-HI: PC, Ctrl). One spelling per name; meaningful nicknames translated.
- **Game terms**: transliterate what players say in English (लेवल, क्वेस्ट, इन्वेंटरी, स्किल, XP); Hindi for plain concepts (हमला, कवच, तलवार, जादू). Sanskritized UI (MC: एकलखिलाड़ी, वस्तुसूची) reads as official text. This split is a decision, not a sourced norm (notes); fix it per series.

| English | Hindi (sources in notes.md) |
|---|---|
| Continue / Save / Load | जारी रखें, आगे बढ़ें (STK) / सहेजें (MS-HI, STK) / लोड करें |
| Settings / Options / Back | सेटिंग्स (LUANTI) / विकल्प (MC, STK) / पीछे (MC, STK) |
| Cancel / OK / Done | रद्द करें (STK, LUANTI) / ठीक है (MC) / पूर्ण (MC) |
| Inventory / Level / Health | इन्वेंटरी (MC वस्तुसूची) / लेवल (MC स्तर) / हेल्थ (MC स्वास्थ्य) |
| XP / Mana | अनुभव (MC), XP / जादुई ऊर्जा, MP (मना = "forbidden") |
| Attack / Damage / Armor | हमला / नुकसान (MC क्षति) / कवच (MC) |
| You Died! / Easy / Hard | आप मर गए! / आसान / कठिन (MC) |

- **Hotkeys**: keep the source's Latin keys (MS-HI, MOZ-HI) and show them: `[S] सहेजें`.
- **Typed answers**: accept English and Hindi after NFC, nukta folding, ँ → ं, ZWJ/ZWNJ removal; or show `मेयर (MAYOR)`.

## 8. Review lints
Python's `\b` fails on Devanagari (vowel signs are not `\w`: `\bराम\b` matches inside विराम; tested). Before compiling, replace `B` with `(?<![\u0900-\u0963\u0966-\u097F])`, `E` with `(?![\u0900-\u0963\u0966-\u097F])`, `M` with `[\u0901\u0902\u093E-\u094C]*` (inflection).
```
\||।।   pipe as danda; two dandas (use ॥)
\s[।?!,;:]|।(?=[^\s"”’)\]])   spacing around punctuation
(?<=[\u0900-\u097F])\.(?=\s|$|["”])   period after Hindi (if । chosen)
[\u0958-\u095F]   precomposed nukta letters (normalize)
[\u0966-\u096F]   Devanagari digits (Western chosen)
(?<!\u094D)[\u200C\u200D]   ZWJ/ZWNJ not after a virama
(?<![\u0915-\u0939\u093C])[\u093E-\u094C]|[\u093E-\u094C]{2}   vowel sign without consonant / doubled (visual-order damage)
[A-Za-z]{3,}   leftover English or Kruti Dev text (allowlist names, keys)
B(तुम|तू|तुम्हारा|तेरा)E   informal you: check sheet
(?:ओ|[^क\s]ो)[।!]?$   -ो imperative ending a UI string (use -ें)
[\u0900-\u097F]+/[\u0900-\u097F]+   slash gender forms
(%\w|\{\w+\})\s+(आया|आई|गया|गई|हुआ|हुई|मरा|मरी)E   gendered verb after a slot
B(राम|कृष्ण|शिव|महादेव|शंकर|विष्णु|नारायण|ब्रह्मा|दुर्गा|काली|गणेश|हनुमान|लक्ष्मी|सरस्वती|पार्वती|सीता|राधा|इंद्र|यमराज|कामदेव|सूर्यदेव|अग्निदेव)(जी)?E   deity names
B(भगवान|ईश्वर|परमेश्वर|परमात्मा|प्रभु|ख़ुदा|खुदा|अल्लाह)E   real-God words
ॐ|स्वस्तिक|हरि ?ओम|जय श्री|नमः शिवाय|हर हर महादेव|जय माता दी|राम[- ]राम|हे राम|तथास्तु|इंशा ?अल्लाह|सत श्री अकाल|आमीन   formulae
B(आरती|प्रसाद|तिलक|हवन|यज्ञ|अभिषेक|भोग|भजन|कीर्तन|व्रत|पूजा-पाठ|पंडित|पुरोहित|ऋषि|मुनि|साधु|संन्यासी|मोक्ष|निर्वाण|यमलोक)ME   Hindu ritual words
B(नमाज़?|मस्जिद|इमाम|क़ुरान|कुरान|जन्नत|पैग़?ंबर|गुरुद्वारा|लंगर|तीर्थंकर|भिक्षु|चर्च|पादरी|बाइबिल|मसीह)ME   other faiths
B(ब्राह्मण|क्षत्रिय|वैश्य|शूद्र|दलित|अछूत|हरिजन|चांडाल|जनजाति|आदिवासी|बनिया|राजपूत|जाति|वर्ण)ME   caste words
B(असुर|किन्नर|अप्सरा|अमृत|म्लेच्छ)ME|पवित्र गाय|गोहत्या|गोमाता|गौ ?रक्षक   creature, slur, cow-politics words
```
The religion, caste and creature lines are errors in chunks tagged fictional-faith or fictional-society; elsewhere `Note:` lines. Always notes: काली ("black"), शंकर, लक्ष्मी, सीता, राधा (given names), जाति ("kind").

**Review focus**: add types register mix, agreement (का/की/के, ने, player gender), oblique, religion/caste. Reject neutral rewrites that lose voice, merged player-gender pairs and Hindu phrases added for local colour.

## 9. Drawn-text checks in tests
- **No shaping**: ि after its consonant; visible virama (क्‌ष); र् as a letter instead of a reph (धर्‌म); प्‌र for प्र; nukta beside the letter.
- **Split clusters**: dotted circles ◌ before vowel signs or nasals: a run was cut inside a syllable (wrap, colour tag or byte limit inside a word) (HB-DC).
- **Headline gaps** (tracking, outline, per-glyph shadow); marks clipped above or below; overlapping lines.
- **Mojibake**: `à¤¹à¤¿à¤‚à¤¦à¥€` = UTF-8 हिंदी read as cp1252 (computed); `fgUnh` = Kruti Dev; `?` = A-API narrowing; boxes = no Devanagari in the font.
- **Wrap**: words split; danda or ? at line start.
- **Test strings**: `क्ष त्र ज्ञ श्र द्ध द्व ह्म`, `कि शक्ति स्थिति धर्म कार्यक्रम`, `रुपये रूप कृपा प्रश्न`, `ज़िंदगी पढ़ाई हाँ नहीं`, `Raistlin ने 25 सोने के सिक्के पाए। “क्यों?”`.
- **Agreement**: counts 0, 1, 2, 5; m./f. items; both player genders. **Input**: a typed Devanagari name re-shapes while typing; Backspace removes the last code point (a vowel sign first).

## 10. Release checklist additions
- [ ] Test strings correct in every font and size; no dotted circles, headline gaps or clipped marks; tracking and uppercase styles off.
- [ ] Hotkeys shown as Latin keys; typed names accept Devanagari or the readme says Latin only.
- [ ] Plural, oblique, का/की/के and gender forms checked (0/1/2, m./f., both player genders).
- [ ] Religion, caste and creature rules applied; one neutral notice in the readme and on the download page listing only what the game has, e.g. `सूचना: इस गेम में काल्पनिक देवी-देवता और उनकी उपासना, दानव, जादू, शराब, जुआ और बीफ़ (गाय का मांस) समेत मांसाहार दिखाया गया है।` ("fictional gods and worship, demons, magic, alcohol, gambling, meat-eating including beef").
- [ ] `README_HI.txt` UTF-8 with BOM, CRLF; states the digit and danda choices and keyboard layouts.
- [ ] Zip names ASCII; VERSIONINFO 0x0439 / 1200; Hindi chosen by the patch (STEAMW).
- [ ] Tested with hi-IN and a non-Indian system locale; Devanagari user-name path; save folders stay English.
- [ ] OFL.txt and credits; HarfBuzz licence (Old MIT) if a shaper ships; no Windows fonts in images.
