# English target notes (sourced)

Facts that guide.md relies on, each with a source code from the table at the end. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items under "Not yet confirmed" are common knowledge or working practice that no source checked here states.

**Policy: follow the target culture.** Write the English that American or British players actually read: published games, platform UIs, books and comics, player communities, dictionaries and the big style manuals (Chicago for the US, New Hart's Rules / Oxford for the UK). The speaker keeps their own voice, the setting its address forms (sir, my lady, Your Majesty), each character the he/she the original gives them, and player-gender lines get one string per gender. MS-* and NF-* are Microsoft's and Netflix's house styles: Microsoft wants sentence-style UI labels and straight quotes, while games and platform menus use Title Case and books use curly quotes. Their bias-free or gender-neutral rewording is not adopted as a default.

## Variants and spelling
- Steam has one "English" (API `english`, Web API `en`) and no US/UK split; it does split Spanish, Portuguese and Chinese (STL). Minecraft ships en_us and en_gb (plus en_au, en_ca, en_nz) (MC).
- US: -ize, -or, -er, defense, gray, traveler, license (noun and verb), practice (noun and verb) (WP-SP).
- UK: -ise in most press (GOVUK, OXU; MS-GB lists Optimise, Favourite, Centre); "Oxford spelling" keeps -ize with -our/-re (OUP, OED) (WP-SP). colour, armour, centre, defence, grey, traveller, licence (noun) / license (verb), practise (verb), programme, catalogue (WP-SP).
- Minecraft en_gb: Armour, Grey, Colours, Skin Customisation, Optimising, metres; keys stay US (MC).
- SRD uses US spelling throughout (Armor Class, color, gray) (SRD).
- MS-GB vocabulary: mobile phone, shopping centre, cinema; "Monday to Wednesday" for "through".
- LCIDs: en-US 0x0409, en-GB 0x0809 (LCID).

## Punctuation and capitalization
- Quotes: US double first, single inside; periods and commas inside the closing quote always (CMOS, NF-US). UK book style single first (OXU; CMOS notes the British convention); NF-UK and MS-GB use double; UK puts full stops and commas outside unless they belong to the quote (NF-UK, MS-GB, OXU). CLDR gives “ ” then ‘ ’ for both.
- Serial comma: required in CMOS and MS-US; not used in MS-GB and OXU unless needed for clarity.
- Dashes: MS-GB and OXU use a spaced en dash; MS-GB contrasts it with the US em dash. NF-US/UK subtitles use neither; NF-UK bans "--" and uses an ellipsis for interruptions.
- Capitalization: MS-US uses sentence-style UI labels and headings (house style). Platforms and games use Title Case in menus (MC "Save and Quit to Title", "Quit Game", "Video Settings…"; ST "Manage Downloads", "Add a Game"). MS-GB keeps the source's capitalization.
- Contractions (it's, don't) are normal in UI; "Please" is avoided except for an inconvenience (MS-US).

## Numbers, dates, plurals (CLDR unless noted)
| Item | en-US | en-GB |
|---|---|---|
| Number | 1,234.5 | 1,234.5 |
| Currency | $1,234.56 (¤#,##0.00) | £1,234.56 |
| Short date | 12/5/26 (M/d/yy) | 05/12/2026 (dd/MM/y) |
| Long date | December 5, 2026 | 5 December 2026 (GOVUK, OXU: no "th") |
| Time | 6:30 PM (12-hour) | 18:30 (24-hour; 12-hour with lowercase am/pm) |
| Prose numbers | zero-nine in words (MS-US) | one-nine (MS-GB); GOV.UK uses numerals |
- Cardinal plurals: "one" only for exactly 1 with no decimals ("1 day", "0 days", "1.5 days").
- Ordinals: 1st 21st 101st, 2nd 22nd, 3rd 23rd, but 11th 12th 13th.

## Text length (source → English)
- English averages about 1.5 times the characters of Japanese; Spanish and German more than double Japanese; plan 30-40% expansion from English into European languages, so English is usually shorter than a German, French, Spanish or Portuguese source (IGDA).
- A CJK character is about two Latin characters wide, so fewer characters can still be wider; short strings expand most (IBM's +200-300% for strings up to 10 characters) (W3C).
- Subtitles: Japanese 13 full-width characters per line at about 4 characters per second (NF-JA) against English 42 per line and 20 cps (NF-US).

## Subtitles (NF-US, NF-UK, NF-GEN)
- 2 lines of at most 42 characters; one line unless over 42; bottom-heavy; 20 cps adults, 17 children; 5/6 s to 7 s per event.
- Break after punctuation or before conjunctions and prepositions; never split article/noun or first/last name.
- Dual speakers: hyphen without a space, one speaker per line. One … character. Italics for narration, thoughts, lyrics, off-screen electronic voices, unfamiliar foreign words.
- Numbers: zero-ten in words, numerals from 11. US "okay"; UK also prefers "okay".
- Profanity: never censor unless the audio is bleeped; match the original's severity and intent.
- Names are not translated unless approved; nicknames only when they carry meaning (NF-US).

## Honorifics, names, romanization
- Honorifics: no publisher-wide rule found. Policy varies by title, decided by translator and editor; examples of dropping (Yen Press Emma, Kodansha Vinland Saga), keeping (Viz Haikyuu!!, Kodansha Sailor Moon) and mixing ("Mr. Mitani" next to "Mii-chan"). Rule of thumb there: drop for stories set outside Japan, keep when set in Japan and relationships matter (ANN).
- Games use both schools: Ace Attorney (2005) moved the setting to Los Angeles, renamed characters and domesticated references, later entries kept some Japanese elements; Atlus kept more Japanese content from Persona 3 on; the Yakuza remasters re-localized adaptations back toward the original (LOCX).
- Chinese web fiction: Wuxiaworld translates sect titles ("Senior Brother", "Elder", "Sect Leader") (WXW); Fanlore notes "martial brother" for 师弟 misled readers into reading blood brothers (WXW).
- Name order: Japan's government asked for family-name-first in English from 2019-2020, with limited uptake in media (NAME). Korean romanization puts the family name first (Min Yong-ha) (NIKL); Chinese names stay family-first in English.
- Japanese: modified Hepburn marks long vowels with macrons (Kōshi), long i as ii, n' before vowels (Ken'ichi) (LOC). Japan's 2025 revision adopts Hepburn-style shi/ji/tsu, accepts macrons or doubled vowels (Tōhoku or Touhoku) and personal spellings (MEXT).
- Korean: Revised Romanization (2000), no diacritics (NIKL). Chinese: Hanyu Pinyin (ISO 7098); Taiwan switched in 2009 but keeps Wade-Giles-style names (Kaohsiung) (WP-TW).

## Register and dialect
- Role language (yakuwarigo, Kinsui): speech features tied to a stereotyped speaker type. Localizers avoid mapping one Japanese dialect onto one English accent (Yakuza Ishin: Kansai speakers should not all sound twangy) and choose voices by status and formality; Dragon Quest IV DS gave regions English accents (Scottish, Russian, French) (LOCX).
- Archaic pronouns: thou (subject), thee (object), thy / thine (before vowels and alone), ye (plural subject); thou art, hast, wast, canst, -est; he hath / doth, -eth. Common errors: thee as subject, -est on the third person ("so sayest he") (THOU).

## Game and platform terms
| Concept | English | Source |
|---|---|---|
| Settings / Options | Settings (Steam, PlayStation); Options, Video Settings (Minecraft) | ST, PS, MC |
| Controls | Controls | MC |
| Achievements / Trophies | Achievements (Steam), Trophies (PlayStation) | ST, PS |
| Save data | saved data (PlayStation), save data (Nintendo), saved games (Xbox) | PS, NI, XB |
| Quit / return | Quit Game, Back to Game, Save and Quit to Title | MC |
| Controller | Controller | ST, XB |
| Screenshots / cloud | Screenshots, Steam Cloud | ST |
- D&D (SRD): Hit Points, Armor Class, saving throw, ability check, Difficulty Class (DC), Proficiency Bonus, spell slot, cantrip, Challenge Rating, Experience Points (XP); STR DEX CON INT WIS CHA; lawful good … chaotic evil, unaligned; cp sp ep gp pp; Barbarian, Bard, Cleric, Druid, Fighter, Monk, Paladin, Ranger, Rogue, Sorcerer, Warlock, Wizard; SRD 5.1 "race", 5.2.1 "species". Reuse needs the SRD attribution statement (title, Wizards of the Coast LLC, the SRD URL, CC BY 4.0 with its URL) and no other attribution to Wizards.

## Code pages and fonts
- CP437 has é (82), £ (9C), ¢ ½ ¼ « » °, but no ‘ ’ “ ” – — … (CP).
- cp1252: … 85, ‘ ’ 91 92, “ ” 93 94, – 96, — 97, € 80, £ A3, é E9 (CP).
- Shift_JIS lead bytes 81-9F and E0-FC; GBK, Big5 and EUC-KR/UHC lead bytes lie in 81-FE (WW). cp1252 punctuation at 85 and 91-97 therefore falls in the lead range of all of them.
- Source code pages: 932 Japanese, 936 Simplified Chinese, 949 Korean, 950 Traditional Chinese, 1361 Johab, 51932 EUC-JP, 54936 GB18030 (MSCP).
- OFL fonts (GF licence field): Noto Sans/Serif, Source Sans 3, Fira Sans, PT Sans; pixel styles Press Start 2P, Silkscreen, VT323, Pixelify Sans, Tiny5; Departure Mono (OFL, its repository). GNU Unifont: GPLv2+ with font exception, also OFL 1.1 since 13.0.04 (unifoundry.com). m5x7: CC0 (managore.itch.io).

## Not yet confirmed
- Publisher-wide honorific policies (Viz, Yen Press, Seven Seas); Persona 4 and Yakuza "aniki" handling (search snippets only).
- That games usually drop pinyin tone marks or Hepburn macrons.
- The US em-dash rule in CMOS or MS-US (only MS-GB's contrast was checked).
- Steam client UI spelling; exact Steam "Library" / "Uninstall" strings; current Xbox save terms.
- Glyph coverage (curly quotes, em dash) of the pixel fonts listed.
- Johab byte ranges; whether any UK-spelling D&D edition exists.
- Vocabulary pairs mom/mum, pants/trousers, flashlight/torch, cell phone/mobile phone, movie theater/cinema beyond MS-GB's list.

## Sources
| Code | Source |
|---|---|
| MS-US | Microsoft Writing Style Guide (US house style): capitalization, punctuation, quotation marks, numbers, contractions, bias-free communication, global writing tips — https://learn.microsoft.com/en-us/style-guide/ |
| MS-GB | Microsoft English (UK) Localization Style Guide — https://aka.ms/english-uk-styleguide |
| NF-US | Netflix English (USA) Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/217350977 |
| NF-UK | Netflix English (UK) Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/30806198616339 |
| NF-GEN | Netflix General Requirements — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617 |
| NF-JA | Netflix Japanese Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215767517 |
| CLDR | Unicode CLDR JSON (numbers, ca-gregorian, delimiters; en and en-GB) — https://github.com/unicode-org/cldr-json ; plural rules — https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html |
| LCID | Microsoft language-pack table — https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/available-language-packs-for-windows |
| CMOS | Chicago Manual of Style via CMOS Shop Talk — https://cmosshoptalk.com/2020/10/20/commas-and-periods-with-quotation-marks/ , https://cmosshoptalk.com/2016/01/28/chicago-style-workout-1series-and-the-serial-comma/ |
| OXU | University of Oxford Style Guide (2014 copy) — https://warwick.ac.uk/fac/sci/lifesci/research/der/workshop/university_of_oxford_style_guide.pdf |
| GOVUK | GOV.UK A-Z style guide — https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/ |
| WP-SP | Wikipedia, American and British English spelling differences; Oxford spelling — https://en.wikipedia.org/wiki/American_and_British_English_spelling_differences , https://en.wikipedia.org/wiki/Oxford_spelling |
| STL | Steamworks supported languages — https://partner.steamgames.com/doc/store/localization/languages |
| ST | Steam client strings, steamui_english.json — https://github.com/SteamDatabase/SteamTracking |
| MC | Minecraft Java 1.21.4 en_us.json / en_gb.json — https://github.com/InventivetalentDev/minecraft-assets |
| PS / NI / XB | playstation.com/en-us and /en-gb support pages; Nintendo and Xbox support pages |
| SRD | D&D SRD 5.1 and 5.2.1, CC BY 4.0 — https://www.dndbeyond.com/srd |
| CP | Unicode mapping tables CP437, CP1252, CP932 — https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/ |
| WW | WHATWG Encoding Standard — https://encoding.spec.whatwg.org/ |
| MSCP | Microsoft code page identifiers — https://learn.microsoft.com/en-us/windows/win32/intl/code-page-identifiers |
| GF | Google Fonts METADATA.pb (licence field) — https://github.com/google/fonts |
| IGDA | IGDA LocSIG, Best Practices for Game Localization — https://igda.org/wp-content/uploads/2021/04/Best-Practices-for-Game-Localization-v22.pdf |
| W3C | W3C Internationalization, Text size in translation — https://www.w3.org/International/articles/article-text-size |
| ANN | Anime News Network, Answerman 2018-09-28 (honorifics) — https://www.animenewsnetwork.com/answerman/2018-09-28/.137444 |
| LOC | ALA-LC Japanese romanization table — https://www.loc.gov/catdir/cpso/romanization/japanese.pdf |
| MEXT | Council for Cultural Affairs romanization report (2025) — https://www.mext.go.jp/b_menu/activity/detail/2025/20250820_2.html ; summary https://swet.jp/news/article/hepburn_system_romanization_macrons_and_flexibility |
| NIKL | Revised Romanization of Korean — https://www.korean.go.kr/front_eng/roman/roman_01.do |
| WP-TW | Wikipedia, Romanization of Chinese in Taiwan — https://en.wikipedia.org/wiki/Romanization_of_Chinese_in_Taiwan |
| NAME | Kotaku on Japanese name order (2019) — https://kotaku.com/the-complex-problem-of-names-in-japanese-and-in-english-1834942214 |
| LOCX | Localizer interviews and studies — https://kotaku.com/ace-attorney-apollo-justice-janet-hsu-interview-1851226695 ; https://kotaku.com/yakuza-like-a-dragon-ishin-majima-kiryu-localization-1850263200 ; https://www.siliconera.com/localizing-persona-an-interview-with-atluss-yu-namba/ ; Mangiron 2021, https://doi.org/10.3390/arts10010009 ; https://www.gamedeveloper.com/game-platforms/analysis-the-implications-of-dialect-in-dragon-quest-iv |
| WXW | Wuxiaworld glossary (A Will Eternal) — https://www.wuxiaworld.com/novel/a-will-eternal/awe-glossary ; Fanlore MDZS — https://fanlore.org/wiki/MDZS |
| THOU | Macquarie Dictionary, thee and thou — https://www.macquariedictionary.com.au/a-short-guide-to-thee-and-thou/ ; https://www.alt-usage-english.org/pronoun_paradigms.html ; https://en.wikipedia.org/wiki/Thou |
