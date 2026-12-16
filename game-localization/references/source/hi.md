# Hindi as the source language

Notes for translating a game **from Hindi** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Normalize before anything else.** Hindi text may be Unicode (logical order), a legacy font-hack encoding (Latin letters drawn as Devanagari, visual order), or Romanized Hindi in Latin letters. Convert everything to Unicode NFC Devanagari (or keep Romanized lines as they are, marked) before translating.
- **Encodings to try, by era:**
  - Font-hack encodings from DTP and old Windows software: Kruti Dev, DevLys, Chanakya and others put glyphs on ASCII/Latin-1 codes, need their font to display, and store the short-i ि and the reph in visual position (WPKD, LFU). Text looks like Latin garbage (`fgUnh` = हिन्दी). Each font family has its own table: identify the font name, then convert (LFU covers Kruti Dev 010).
  - ISCII (IS 13194, Windows code page 57002): rare in games; bytes A1-FA; Python has no codec, so convert with MultiByteToWideChar(57002) (computed).
  - Modern engines: UTF-8 (E0 A4 xx / E0 A5 xx) or UTF-16LE (xx 09).
  - Hindi has no Windows ANSI code page (WIN): a Windows game that shows Hindi either uses W APIs, its own glyph codes, or images.
- **Byte patterns** (search for these):

| Word | UTF-8 | UTF-16LE | ISCII 57002 | Kruti Dev |
|---|---|---|---|---|
| खेल (game) | E0 A4 96 E0 A5 87 E0 A4 B2 | 16 09 47 09 32 09 | B4 E1 D1 | `[ksy` |
| सहेजें (save) | E0 A4 B8 E0 A4 B9 E0 A5 87 E0 A4 9C E0 A5 87 E0 A4 82 | 38 09 39 09 47 09 1C 09 47 09 02 09 | D7 D8 E1 BA E1 A2 | `lgstsa` |
(computed from Windows code page 57002 and the LFU table)

- **Mojibake**: `à¤¹à¤¿à¤‚à¤¦à¥€` = UTF-8 हिंदी read as cp1252; `?????` = Hindi narrowed through an ANSI code page; Latin text with `f` before consonant letters = Kruti Dev.
- **Glyph-code text**: games that draw Devanagari themselves may store pre-shaped glyph IDs (conjunct glyphs, short-i before the consonant). Map them back through the game's own font table; never translate from rendered order.
- **Images**: Hindi menus and titles are often baked into images because the engine could not shape text; collect them with the image list.
- **Games**: most Indian-made PC games are written in English first and add Hindi later (Raji added Hindi subtitles in 2020 and voice in 2022, RAJI). Hindi source text is more likely to come from mods, fan translations, RPG Maker or mobile ports and Minecraft-style community files (MC).
- **Digits**: ०-९ (U+0966-096F) or ASCII; convert for the target. Numbers use Indian grouping (1,00,000) (CLDR).

## What Hindi does not mark (the translator must decide)
- **No articles**: तलवार is "a sword" or "the sword"; definiteness comes from context and word order.
- **No capitals**: names, places and titles are unmarked. कमल is a lotus or a man's name; शक्ति is "power" or a woman's name; अमर "immortal" or a name. Build the name list first.
- **Dropped subjects**: the verb ending carries person and gender (गया "he went", गई "she went").
- **कल / परसों**: कल means both "yesterday" and "tomorrow", परसों both "the day before yesterday" and "the day after tomorrow"; the verb tense decides.
- **Grammatical gender of things**: every noun is masculine or feminine (तलवार f., भाला m.); वह can be he, she or it. Do not turn objects into "she" or "he".

## What Hindi marks that targets may lose
- **Three levels of "you"**: आप (respect), तुम (familiar), तू (intimate, contemptuous, or prayer) (WPHG). English loses it; Japanese, Korean, German and French need it mapped to their own registers. A switch from आप to तुम between two characters is a plot event; note it.
- **Honorific plural**: a respected single person takes plural agreement (राजा आए हैं = "the king has come", one king; वे can be "he/she" said with respect). MT often renders it as plural.
- **Gender in the first person**: मैं थक गई = a woman speaking. Record each character's gender from these forms, including the player character's if the game has per-gender strings.
- **Kinship terms**: चाचा (father's younger brother), ताऊ (father's elder brother), मामा (mother's brother), फूफा, मौसी, बुआ, भैया, दीदी. English "uncle/aunt/brother" flattens them; keep the relation in the glossary and use it where it matters (and as address: दीदी to an unrelated older woman is respect, not kinship).
- **Honorifics and titles**: -जी (गुप्ता जी, माँ जी), साहब, बाबू, सर. Translate by function (Mr./Ms., -san, Herr), do not drop them.
- **Register**: Sanskritized Hindi (formal, religious, official), Persian-Urdu vocabulary (courtly, poetic, everyday), English mixing (modern, urban, young) mark setting and character. Carry the contrast with the target's own means. Dialect (Bhojpuri, Haryanvi, Bambaiya) marks origin and class.
- **Compound verbs and echo words**: खा लिया (ate it up, finished), रो पड़ा (burst into tears); चाय-वाय ("tea and such"). Translate the nuance, not each word.

## Layout assumptions that break
- **Line height**: Devanagari UIs use tall lines for marks above and below; Latin and CJK targets look loose but fit. The reverse matters more: fixed boxes sized for Devanagari may be too short for languages that expand (German, Russian).
- **Shaping code**: code that shapes Devanagari or forces Devanagari fonts must not touch Latin or CJK targets; fonts made for Hindi may lack accented Latin letters, Cyrillic or CJK.
- **Wrap**: Hindi wraps at spaces; CJK targets need their own break rules (core/encoding-fonts.md, 8).
- **Length**: Hindi runs about the same width as English at the same em in matching fonts (computed in target/hi/notes.md); German and Russian overflow.
- **Numbers**: लाख = 100,000 and करोड़ = 10,000,000 (CLDR compact forms). "5 लाख" is 500,000, "2 करोड़" 20 million; convert to the target's units. Dates dd-MM-yyyy (WIN); times with बजे ("8 बजे" = 8 o'clock).

## Names and transliteration
- **Several systems**: IAST and ISO 15919 (scholarly, with diacritics), Hunterian (official Indian place names, no diacritics), and popular spellings (WPHUNT). Games use popular spellings: pick one per name and record it in the glossary.
- **Schwa deletion**: Hindi drops the inherent final and many medial "a" vowels that Sanskrit keeps: राम = Ram (not Rama), अर्जुन = Arjun, कमला = Kamla (WPSCHWA). Use the Hindi pronunciation for Hindi characters and the Sanskrit form only where the source means the classical figure.
- Retroflex and aspirated consonants (ट ठ ड ढ, ख घ) have no direct match in most targets; follow the established popular spelling (Bheem, Thakur) rather than inventing one.
- **Romanized Hindi** in chat, names and mods follows no standard ("kya", "kyaa", "kia"); read it aloud to identify words.

## Common LLM/MT misreadings
- Font-hack (Kruti Dev) or visual-order text taken for English or random letters; always convert to Unicode first.
- Honorific plural rendered as plural; आप rendered as "you all"; grammatical gender of objects rendered as "he/she".
- कल / परसों translated with the wrong tense; lakh and crore converted wrongly or left as "lakh" in non-Indian targets.
- English words written in Devanagari (सेटिंग्स, लेवल, मिशन) read as Hindi words or mistranslated; transliterated English should come back as the original English term.
- Compound verbs translated word by word (खा लिया → "ate took"); echo words kept as nonsense.
- Religious and cultural phrases: हे भगवान ("oh God"), राम राम (a greeting), इंशाअल्लाह, जय श्री कृष्ण used as everyday hello; translate by function and keep the faith's colour where the target has a natural equivalent; भगवान may mean God in general or a specific deity, decided by context.
- Precomposed and decomposed nukta letters (क़ U+0958 vs क + ़) or ं vs ँ spellings break glossary matching: normalize first.

## Sources
- UCH12 — Unicode Standard, ch. 12 (Devanagari): https://www.unicode.org/versions/latest/core-spec/chapter-12/
- CLDR — Unicode CLDR JSON (hi numbers, compact forms): https://github.com/unicode-org/cldr-json
- WIN — Windows NLS GetLocaleInfoEx (hi-IN code pages, date format): https://learn.microsoft.com/windows/win32/api/winnls/nf-winnls-getlocaleinfoex
- WPKD — Wikipedia, "Kruti Dev": https://en.wikipedia.org/wiki/Kruti_Dev
- LFU — legacy-fonts-to-unicode 1.0.0 (npm, MIT/Apache-2.0), Kruti Dev table: https://www.npmjs.com/package/legacy-fonts-to-unicode
- MC — Minecraft Java 1.21.4 hi_in.json (community): https://github.com/InventivetalentDev/minecraft-assets
- RAJI — Spieltimes, Raji Hindi subtitles (2020): https://www.spieltimes.io/news/raji-an-ancient-epic-on-pc-comes-with-hindu-subtitles/
- WPHG — Wikipedia, "Hindustani grammar": https://en.wikipedia.org/wiki/Hindustani_grammar
- WPHUNT — Wikipedia, "Hunterian transliteration": https://en.wikipedia.org/wiki/Hunterian_transliteration
- WPSCHWA — Wikipedia, "Schwa deletion in Indo-Aryan languages": https://en.wikipedia.org/wiki/Schwa_deletion_in_Indo-Aryan_languages
