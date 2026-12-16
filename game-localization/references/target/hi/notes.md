# Hindi target notes (sourced)

Facts behind guide.md, each with a source code. Where sources disagree both are given; pick one per title. "Computed" = derived here from the cited data or measured on Windows 11 (GDI, Python). "Not yet confirmed" lists working practice no source checked here states.

**Policy: follow the target culture.** Write what Hindi readers see in books, newspapers, subtitles, platform UIs and the few Hindi games: standard Devanagari Hindi, आप to the player, characters keeping gender and voice. MS-HI, MOZ-HI and NF-HI are house styles: MS-HI's gender-neutral rewording is used only where it costs no voice, and its "." sentence end is not the default (print and MOZ-HI use the danda). Religious content is translated faithfully under guide.md section 5, with a content notice.

## Script and shaping (UCH12, MS-OT, DEVA-LREQ, R12A, UAX29, HB-DC)
- Clusters: virama between consonants; ZWJ after virama requests a half form, ZWNJ a visible virama; a dead RA starting a cluster is drawn as reph (UCH12).
- MS-OT: basic features locl, nukt, akhn, rphf, rkrf, blwf, half, vatu, cjct, then pres, abvs, blws, psts, haln. The engine finds the base consonant, moves ि before the cluster (finally after the half forms) and reph after the base; fonts must not encode the reordering. Tags deva / dev2.
- DEVA-LREQ (W3C Group Draft Note): break at inter-word spaces; inside a word keep clusters unless a visible halant separates them; a conjunct syllable can be longer than a grapheme cluster; danda may take spaces both sides but never wraps alone; ॥ is one character; no case; underlining not traditional. Justification, letter spacing and line height are still empty sections.
- R12A: native digits "are used regularly" (the guide defaults to Western, below); Indian grouping 20,00,000; no space before danda; quotes “ ” / ‘ ’; no line start with closing quote, ? ! । %; ₹ kept with its number; never split conjuncts in breaking or letter spacing, which is decorative and breaks the headline; hyphenation uncommon (माता-पिता compounds); decomposed nukta letters recommended; anusvara commoner than chandrabindu, boundary "not always clearly defined"; ॰ for abbreviations; italics and bold not traditional.
- UAX29 (15.1+): GB9c keeps consonant + virama + consonant in one grapheme cluster; older segmenters split conjuncts.
- HB-DC: HarfBuzz inserts one U+25CC per broken syllable tail (Uniscribe one per broken character); HB_BUFFER_FLAG_DO_NOT_INSERT_DOTTED_CIRCLE turns it off.

## Encodings (computed; WPKD, LFU)
- हिंदी = U+0939 093F 0902 0926 0940; UTF-8 E0 A4 B9 E0 A4 BF E0 A4 82 E0 A4 A6 E0 A5 80; ISCII (Windows 57002) D8 DB A2 C4 DC; खेल in 57002 B4 E1 D1, nukta E9. Python has no ISCII codec.
- NFC maps U+0958-095F to base + U+093C; U+0929, 0931, 0934 stay composed. UTF-8 read as cp1252: `à¤¹à¤¿à¤‚à¤¦à¥€`. Latin-1 uppercasing (−0x20 on E0-FE) turns lead byte E0 into C0.
- Kruti Dev 010 (LFU table, from BharatType, MIT): g ह, U न्, n द, h ी, Hk भ, k ा, j र, r त, s े, y ल, [k ख; `f` is short-i stored before the consonant (visual order), `Z` the reph. `fgUnh` = हिन्दी, `Hkkjr` = भारत, `[ksy` = खेल; Devanagari digits at high codes, ASCII digits Western. Kruti Dev needs its font to display and is still met in government typing and old documents (WPKD).

## Windows locale data (WIN, KBD)
- hi-IN: LCID 0x0439; ANSI code page 0, OEM 1; native digits ०-९ with substitution "none"; dd-MM-yyyy, dd MMMM yyyy, HH:mm:ss, पूर्वाह्न / अपराह्न; grouping 3;2;0; native name हिन्दी (GetLocaleInfoEx, Windows 11).
- Layouts: 00000439 "Devanagari - INSCRIPT", 00010439 "Hindi Traditional".

## CLDR (cldr-json, 2026)
- Numbering latn (native deva); `#,##,##0.###`, `#,##,##0%`, `¤#,##,##0.00`; compact हज़ार, लाख, क॰, अ॰, ख॰, नील.
- Plurals: one `i = 0 or n = 1`, other. Ordinals: one 1, two 2-3, few 4, many 6, other.
- Dates "EEEE, d MMMM y" / "d MMMM y" / "d/M/yy"; time "h:mm a", Latin am/pm; day periods सुबह, दोपहर, शाम, रात; months जनवरी…दिसंबर (सितंबर, अक्टूबर alt अक्तूबर).
- Lists "{0}, {1}" / "{0} और {1}"; quotes “ ” ‘ ’; punctuation includes । ॥ ॰ …; exemplars include ॐ, ऑ, nukta as a combining mark; INR ₹; language name हिन्दी.

## Style guides vs games
| Item | MS-HI (2023-24) | MOZ-HI | NF-HI | Community games |
|---|---|---|---|---|
| Sentence end | "." | । (never a pipe) | not stated | MC 223 । / 64 "."; STK 11 / 26; LUANTI 31 / 2 |
| Address | आप; passive in errors | आप; -ें not -ो | match source | MC 194 आप / 1 तुम; करें 229 / करो 4 |
| Digits | Western in examples | Western | 1-10 in words | MC 555 Western / 57 Devanagari |
| Nukta | ज़ फ़ in loans, not on क ख ग (except ख़ास, ख़बर); फोटो, फाइल | — | ग़लती, फ़्रेंच | MC mixes combining and precomposed |
| Nasals | chandrabindu (जाएँ) | — | bindu may replace it | MC 561 ँ / 3,789 ं |
| English terms | transliterated (मेमोरी, ब्राउज़र); PC Latin | brands, keys Latin | transliterate correctly | STK रेस, मल्टीप्लेयर; LUANTI सेटिंग; MC Sanskritized (एकलखिलाड़ी, वस्तुसूची, स्वास्थ्य) |
| Hotkeys | source English | English command keys | — | — |
- MS-HI: no space before %; 16 MB; avoid em dashes; reflexive आप अपने, not आप आपके; check what fills a placeholder before choosing gender. Its PDF text layer uses a legacy glyph mapping: extracted Devanagari is garbled (computed).
- MOZ-HI: "28 अगस्त 2010", "10:30 बजे"; translate ALL-CAPS strings; stay within ~20% of source word count.
- NF-HI: 42 × 2; 22/18 cps (SDH 25/20); पहला… then 10वीं; currency spelled out; % → प्रतिशत; U+2026; no italics; standard Hindi, no dialect; profanity matched; common Urdu-origin words (वक़्त, क़ानून, शुक्रिया) need no note.
- MC Hindi is community work and uneven (शोषणकर्ता for Evoker, अमर की कुलदेवता "family deity" for Totem of Undying, पादरी for Cleric): usage evidence, not a model.

## Length and metrics (computed)
- MC 1.21.4, 6,189 strings, Hindi/English: code points 1.085, non-mark characters 0.925, words 1.27; ≤ 15 characters 1.156 / 0.983; ≥ 60 1.042 / 0.885.
- GDI, 32 px em: Hindi in Nirmala UI vs English in Segoe UI 0.977 (short 1.01); Mangal vs Arial 0.743. Nirmala UI and Segoe UI: height 45, ascent 36, descent 9.

## Engines and libraries
- Unity Advanced Text Generator: HarfBuzz, ICU, FreeType; opt-in; dynamic fonts only; no character spacing; ICU data ≈ 4.8 MB (UNITY-ATG). Unreal FullShaping (UE-SHAPE). Godot 4 TextServerAdvanced, HarfBuzz + ICU (GODOT).
- Pillow uses Raqm when present, else basic layout without shaping; wheels since 8.2.0 bundle libraqm, which loads FriBiDi at runtime (fribidi.dll on Windows) (PIL). Pillow 10.0.1 here: raqm unavailable (computed). HarfBuzz: Old MIT (HB-DC).

## Fonts (GF, UNIFONT, FSPIX)
- OFL with a devanagari subset: Noto Sans/Serif Devanagari, Mukta, Hind, Poppins, Palanquin, Gotu, Biryani, Tiro Devanagari Hindi, Martel, Eczar, Laila, Sahitya, Karma, Kurale, Rozha One, Yatra One, Baloo 2, Khand, Rajdhani, Teko, Kalam, Amita.
- Unifont: one glyph per code point, last resort for complex scripts. FS Pixel Sans Unicode: OFL, lists Hindi; conjunct coverage unchecked.

## Grammar (WPHG)
- आप takes plural agreement; verbs agree in gender and number in perfective, future and progressive forms; imperatives do not mark gender.
- ने with transitive perfectives: the verb agrees with an unmarked object, default masculine singular when the object has को. Postpositions take the oblique; का/की/के agree with the possessed noun.

## Market and register (SBC, KW, LD, RAJI, ROBLOX, SOAS)
- 2021: 8 of the top 240 App Store games and none of the top Steam games supported Hindi (Nimdzi in SBC); translators there: more Indian gamers are comfortable in Hindi than English; Hinglish popular with younger players.
- KW: ~350 million Hinglish speakers (unsourced). LD: Hindi first; Hinglish "can be appropriate"; religion, history, maps, symbols sensitive.
- Raji: Hindi subtitles (2020), Hindi voice in the Enhanced Edition (2022) (RAJI). Roblox: Hindi UI, June 2026 (ROBLOX). Cinema used an inclusive Hindustani register (SOAS).

## Religion and culture
- ERV-HI: Gen 1:1 परमेश्वर; Ex 20:3-5 अन्य देवता, मूर्ति, पूजा; Lev 1:9 याजक, होमबलि; Luke 1:8-11 मन्दिर, प्रभु का दूत; Matt 8:31 दुष्टात्मा; प्रार्थना, वेदी.
- Smite (2012): Rajan Zed asked Hi-Rez to remove Kali, Vamana, Agni; a Kali image was removed, the gods stayed; his standing is disputed (SMITE). Overwatch (2016): he asked Blizzard to drop the "Devi" skin (OW).
- Hitman 2 (2002): Sikh Coalition objected to gurdwara missions; Eidos changed images and references, later versions removed the word gurdwara (HITMAN).
- Pokémon GO (2016): petition against eggs (non-vegetarian) at temples; no restriction (LD).
- The Asur community of Jharkhand calls Mahishasur and Ravan ancestors, not demons (ASUR). Kinnar: mythological musicians, now a self-name of hijra/transgender people (KINNAR).

## Cow, beef and food
- About 20 states regulate cattle slaughter, most banning it; Article 48; no restriction in Kerala, West Bengal, Goa, most of the North-East; exports are mostly buffalo; 44 deaths in cow-related violence 2010 to mid-2018 (WPCOW).
- In Hindi-speaking states "beef" is routinely said of buffalo meat; the wrong word can be dangerous (WIRE, via search results).
- Shabdkosh: beef → बीफ़, related गोमांस (SHABD). MC: कच्चा गोमांस, पक्व गोमांस; कच्चा सुअर.

## Caste and community
- Article 17 abolishes untouchability; Article 343(1): "the international form of Indian numerals" for official Union use (CONST).
- SC/ST (Prevention of Atrocities) Act 1989: intentional insult of SC/ST members in public view, including by caste name, is an offence (POA).
- 2018: Social Justice Ministry asked government bodies to avoid "Dalit" and "Harijan"; I&B Ministry advised TV channels to use "Scheduled Caste"; contested (IB2018).

## Not yet confirmed
- Documents shown as `दस्तावेज़`; TextMeshPro lacking Indic shaping (only documentation checked).
- Commercial game UIs using लेवल, हेल्थ, इन्वेंटरी, क्वेस्ट, लोड करें, सेटिंग्स; the transliterate/translate split is a decision.
- Fictional-faith phrases (देवताओं का शुक्र है, देवताओं की सौगंध, देवताओं ने चाहा तो, हे देवताओ, देवमंडल, रचयिता, बाप रे).
- Creature choices (दानव, जीवित मुर्दे, परी, देवदूत) and the अमृत warning; no Hindi fantasy corpus was checked.
- बीफ़ preferred over गोमांस for items (MC uses गोमांस); गोहत्या, गोमाता, गौरक्षक as politically charged.
- Caste replacements (वर्ग, प्रजाति, कबीला, बहिष्कृत) and slur examples (मद्रासी, चिंकी, कटुआ, म्लेच्छ).
- Devanagari "reads smaller" (+1-2 px); 12 px legibility floor.
- A Nazi Hakenkreuz in a source (Wolfenstein) as नाज़ी चिह्न, not स्वस्तिक (auspicious in Hinduism, Jainism, Buddhism).
- Offences against religious feelings (Bharatiya Nyaya Sanhita s. 299, formerly IPC 295A).

## Sources
| Code | Source |
|---|---|
| UCH12 | Unicode Standard, ch. 12 (Devanagari) — https://www.unicode.org/versions/latest/core-spec/chapter-12/ |
| UCD | Unicode Character Database (composition exclusions, via Python unicodedata) — https://www.unicode.org/Public/UCD/latest/ucd/ |
| UAX29 | UAX #29 Text Segmentation — https://www.unicode.org/reports/tr29/ |
| DEVA-LREQ | W3C, Devanagari Layout Requirements and gap analysis — https://www.w3.org/International/ilreq/devanagari/ |
| R12A | r12a, Hindi orthography notes — https://r12a.github.io/scripts/deva/hi |
| MS-OT | Microsoft, Developing OpenType Fonts for Devanagari — https://learn.microsoft.com/typography/script-development/devanagari |
| HB-DC | HarfBuzz (dotted-circle commit 2012, COPYING) — https://github.com/harfbuzz/harfbuzz |
| PIL | Pillow, building from source (Raqm, FriBiDi) — https://pillow.readthedocs.io/en/stable/installation/building-from-source.html |
| CLDR | Unicode CLDR JSON (hi) — https://github.com/unicode-org/cldr-json |
| WIN | GetLocaleInfoEx, queried on Windows 11 — https://learn.microsoft.com/windows/win32/api/winnls/nf-winnls-getlocaleinfoex |
| KBD | Windows keyboard layouts — https://learn.microsoft.com/globalization/windows-keyboard-layouts |
| STEAMW | Steamworks, Languages Supported on Steam — https://partner.steamgames.com/doc/store/localization/languages |
| MS-HI | Microsoft Hindi Localization Style Guide — https://download.microsoft.com/download/2/b/5/2b543b85-0ed4-49a7-8b3a-98ffa7addcfb/hin-ind-StyleGuide.pdf |
| MOZ-HI | Mozilla hi-IN style guide — https://github.com/mozilla-l10n/styleguides/blob/main/docs/hi-IN/README.md |
| NF-HI | Netflix Hindi Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/115003196707 |
| MC | Minecraft Java 1.21.4 hi_in.json, en_us.json — https://github.com/InventivetalentDev/minecraft-assets |
| STK | SuperTuxKart hi.po (306/1,256 translated) — https://github.com/supertuxkart/stk-code |
| LUANTI | Luanti po/hi (529/1,570) — https://github.com/luanti-org/luanti |
| SBC | SBC News, Hinglish and Indian gamers (2021) — https://sbcnews.co.uk/features/2021/01/26/do-628-million-gamers-india-speak-hinglish/ |
| KW | Keywords Studios, The rise of Hinglish — https://www.keywordsstudios.com/en/about-us/news-events/news/the-rise-of-hinglish-localizing-for-the-indian-market/ |
| LD | LocalizeDirect, Indian localization factsheet — https://localizedirect.com/posts/indian-game-localization-factsheet |
| RAJI | Spieltimes (2020), Raji Hindi subtitles — https://www.spieltimes.io/news/raji-an-ancient-epic-on-pc-comes-with-hindu-subtitles/ |
| ROBLOX | Outlook Respawn, Roblox adds Hindi (2026) — https://respawn.outlookindia.com/amp/story/gaming/gaming-news/roblox-adds-hindi-support-for-players-and-creators-in-india |
| SOAS | SOAS paper, Hindustani in cinema — https://soas-repository.worktribe.com/OutputFile/411752 |
| WPHG | Wikipedia, Hindustani grammar — https://en.wikipedia.org/wiki/Hindustani_grammar |
| GF | Google Fonts METADATA.pb — https://github.com/google/fonts |
| UNIFONT | GNU Unifont — https://unifoundry.com/unifont/index.html |
| FSPIX | FS Pixel Sans Unicode — https://www.1001fonts.com/fs-pixel-sans-unicode-regular-font.html |
| UNITY-ATG | Unity Manual, Advanced Text Generator — https://docs.unity.com/en-us/engine/6000.0/manual/uitoolkits/uielements/uie-work-with-text/uie-advanced-text-generator |
| UE-SHAPE | Unreal, ETextShapingMethod — https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/SlateCore/ETextShapingMethod |
| GODOT | Godot, Internationalizing games — https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html |
| WPKD | Wikipedia, Kruti Dev — https://en.wikipedia.org/wiki/Kruti_Dev |
| LFU | legacy-fonts-to-unicode 1.0.0, krutidev.js — https://www.npmjs.com/package/legacy-fonts-to-unicode |
| CONST | Constitution of India, Arts. 17, 343 — https://www.constitutionofindia.net/articles/article-343-official-language-of-the-union/ |
| ERV-HI | Hindi Bible, Easy-to-Read Version — https://www.biblegateway.com/versions/Hindi-Bible-Easy-to-Read-Version-ERV-HI/ |
| SMITE | Worthplaying (2012) — https://www.worthplaying.com/article/2012/6/27/news/86498-smite-depiction-of-deities-upsets-hindu-community/ |
| OW | Deccan Chronicle (2016) — https://www.deccanchronicle.com/technology/in-other-news/270716/overwatch-causes-hindu-controversy.html |
| HITMAN | GameSpot, Eidos responds to Sikh controversy — https://www.gamespot.com/articles/eidos-responds-to-sikh-controversy/1100-2897279 |
| ASUR | Outlook (2024), Asurs of Jharkhand — https://www.outlookindia.com/national/for-asurs-of-jharkhand-raavan-is-not-a-demon-but-their-own |
| KINNAR | Wikipedia, Hijra (South Asia) — https://en.wikipedia.org/wiki/Hijra_(South_Asia) |
| WPCOW | Wikipedia, Cattle slaughter in India — https://en.wikipedia.org/wiki/Cattle_slaughter_in_India |
| WIRE | The Wire, Beef or Buff? — https://thewire.in/communalism/beef-or-buff-using-the-wrong-word-can-be-dangerous |
| SHABD | Shabdkosh, beef — https://www.shabdkosh.com/dictionary/english-hindi/beef |
| POA | Wikipedia, SC/ST (Prevention of Atrocities) Act (not fetched) — https://en.wikipedia.org/wiki/Scheduled_Caste_and_Scheduled_Tribe_(Prevention_of_Atrocities)_Act,_1989 |
| IB2018 | Outlook (2018), I&B advisory on "Dalit" — https://www.outlookindia.com/website/story/refrain-from-using-term-dalit-ib-ministrys-advisory-to-media/316009 |
