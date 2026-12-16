# Arabic as the source language

Notes for translating a game **from Arabic** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Normalize before anything else.** Arabic in game data may be stored logically (reading order, base letters) or already shaped and reversed for display (presentation forms, visual order). Translate only logical text: convert presentation forms back to base letters (NFKC maps FB50-FEFF to U+06xx), undo the per-line reversal, rejoin lines, then translate (UCH9).
- **Encodings to try, by era:**
  - DOS: CP864 (IBM) stores shaped glyph codes (expect visual order; the order is not documented in the sources checked); CP720 and ISO-8859-6 / ASMO 708 store logical letters (CP, PYCP).
  - Windows: cp1256 (letters C1-FE interleaved with French à-ü; ، A1 ؟ BF). Mac Arabic for Mac ports (CP).
  - Modern engines: UTF-8 (letters D8 xx / D9 xx) or UTF-16LE (xx 06); pre-shaped text shows as FE xx / FB xx in UTF-16 (EF BA-BB xx in UTF-8).
- **Byte patterns** (search for these):

| Word | cp1256 | ISO-8859-6 | UTF-8 | UTF-16LE | Shaped, visual (UTF-16) |
|---|---|---|---|---|---|
| حفظ (save) | CD DD D9 | CD E1 D8 | D8 AD D9 81 D8 B8 | 2D 06 41 06 38 06 | FEC6 FED4 FEA3 |
| لعبة (game) | E1 DA C8 C9 | E4 D9 C8 C9 | D9 84 D8 B9 D8 A8 D8 A9 | 44 06 39 06 28 06 29 06 | FE94 FE92 FECC FEDF |
(computed from CP and UCD)

- **Mojibake**: `ط§ظ„ط¹ط±ط¨` = UTF-8 read as cp1256; `ÇáÚÑÈ` = cp1256 read as cp1252.
- **Engines and games**: Arabic-made PC games include Under Ash (Afkar Media, Syria, 2001, 3D GameStudio), Quraish (2005) (WPUA, WPQUR) and the Unity-based Unearthed: Trail of Ibn Battuta (Saudi Arabia, 2013) (WPUNE). Unity text may be fixer output (shaped, reversed, line breaks by hand; KONASH) or logical text converted at runtime (RTLTMP). If assets hold fixer output, ask for the developer's source sheets before rebuilding logical text.
- **Visual text** is reversed per line and wrapped for the original box: rejoin lines in logical order before translating.
- **Digits**: Arabic-Indic ٠-٩ (U+0660-0669), Persian ۰-۹ in Persian-made tools, or ASCII digits displayed as Arabic-Indic by Windows digit substitution (WIN). Normalize to the target's digits; do not copy byte values.

## What Arabic does not mark (the translator must decide)
- **Short vowels**: ordinary text omits harakat (ALREQ; NF-AR adds them only against ambiguity), so one spelling has several readings: كتب = kataba "he wrote", kutiba "it was written", kutub "books". Read from context; tag doubtful lines.
- **No capital letters**: names, titles and places are not marked. محمود could be a name or "praised"; أمل is "hope" or a woman's name. Build the name list from context and the glossary before translating.
- **No present-tense copula, dropped subject pronouns**: الباب مغلق = "the door (is) closed"; the verb carries the subject.
- **Definite article** ال is broader than English "the": generic nouns take it (الماء ضروري = "water is necessary").

## What Arabic marks that targets may lose
- **Gender of "you"**: أنتَ / أنتِ and every verb and suffix mark the addressee's gender; English loses it, Japanese and Korean need it resolved into speech style. Record the player's and each character's gender from these forms (WPGRAM).
- **Dual**: أنتما, سيفان (two swords), verb endings for two. English says "you two" or "both" only where it matters.
- **Feminine plural** (أنتنّ, verbs in -نَ) shows an all-female group.
- **Inanimate plurals** take feminine singular agreement (WPNOUN): هي can refer to "the swords"; do not render it as "she".
- **Register**: MSA vs dialect marks setting and class. Dialect lines (Egyptian, Levantine, Gulf, Maghrebi) carry flavour; choose one target strategy per character (REV).
- **Religious formulae**: إن شاء الله, الحمد لله, والله, بسم الله are everyday speech as well as piety. Translate by function ("hopefully", "thank God", "I swear"), keeping the religious colour where the target culture has an equivalent; never drop them from devout characters.

## Layout assumptions that break
- **Mirrored UI**: right-aligned text, right-to-left menus, progress bars and arrows. Latin targets need LTR alignment, unmirrored icons and left-to-right lists.
- **Hard-coded reversal**: code that reverses strings or shapes glyphs for Arabic must be bypassed for Latin and CJK targets, or the target text comes out backwards.
- **Width**: ALC measured Arabic about 6% shorter than English by volume; English fits roughly, German and Russian overflow.
- **Plurals and numbers**: six CLDR categories (zero, one, two, few, many, other); targets need their own logic (CLDR). Dates may follow the Hijri calendar and regional month names (كانون الثاني = January in the Levant) (CLDR).

## Names and transliteration
- **No single romanization**: ALA-LC, DIN 31635, ISO 233, BGN/PCGN and UNGEGN coexist; popular spellings (Mohammed, Muhammad) are ad hoc (WPROM). Games use simple English-style spellings without diacritics: pick one, record it in the glossary.
- Keep al- linked to the noun with a hyphen (al-Hakim) or drop it in English-facing names; keep Abd al- / Abdul as one style. Sun letters are pronounced assimilated (ash-Shams) but many games write al-Shams (WPSUN).
- **Arabizi**: chat text writes Arabic in Latin letters with digits for missing sounds: 2 = hamza, 3 = ʿayn, 7 = ḥāʾ (WPROM). Player names and community translations may use it.

## Common LLM/MT misreadings
- Shaped or reversed input (presentation forms, visual order) is read as gibberish or reversed words; always feed logical NFC text.
- Unvocalized homographs read the wrong way (passive vs active, plural vs verb); names taken as common nouns and vice versa.
- Dual rendered as plural ("swords" for سيفان); feminine "you" lost; feminine singular agreement for things read as "she".
- Long و-chains (and… and… and…) copied into English run-ons; English needs sentence breaks.
- Religious formulae translated literally everywhere, or dropped everywhere; honorific blessings after names (ﷺ U+FDFA, رحمه الله) translated in full in UI text.
- Mixed digits (٣ and 3) or Persian letters (ی ک) in the source break search and glossary matching; normalize first.

## Sources
- UCH9 — Unicode Standard 18.0, ch. 9 (Arabic): https://www.unicode.org/versions/Unicode18.0.0/core-spec/chapter-9/
- UCD — Unicode Character Database (ArabicShaping, UnicodeData): https://www.unicode.org/Public/UCD/latest/ucd/
- CP — Unicode mapping tables CP1256, CP864, 8859-6, APPLE/ARABIC: https://www.unicode.org/Public/MAPPINGS/
- PYCP — Python codecs (cp720): https://docs.python.org/3/library/codecs.html
- WIN — Windows NLS GetLocaleInfoEx (digit substitution): https://learn.microsoft.com/windows/win32/api/winnls/nf-winnls-getlocaleinfoex
- ALREQ — W3C, Arabic & Persian Layout Requirements: https://www.w3.org/TR/alreq/
- CLDR — Unicode CLDR JSON (ar plurals, dates): https://github.com/unicode-org/cldr-json
- NF-AR — Netflix Arabic Timed Text Style Guide (house style): https://partnerhelp.netflixstudios.com/hc/en-us/articles/215517947
- REV — Arabic Video Game Localization: A PRISMA-ScR Scoping Review: https://immi.se/index.php/intercultural/article/view/10.36923.jicc.v26i3.1528
- ALC — Alconost text-length study (2016): https://gameworldobserver.com/2016/06/20/localization_guidelines
- KONASH — Arabic Support for Unity: https://github.com/Konash/arabic-support-unity
- RTLTMP — RTLTMPro: https://github.com/pnarimani/RTLTMPro
- WPUA — Wikipedia, "Under Ash" (read via search results; direct fetch failed): https://en.wikipedia.org/wiki/Under_Ash
- WPQUR — Wikipedia, "Quraish (video game)" (via search results): https://en.wikipedia.org/wiki/Quraish_(video_game)
- WPUNE — Wikipedia, "Unearthed: Trail of Ibn Battuta": https://en.wikipedia.org/wiki/Unearthed:_Trail_of_Ibn_Battuta
- WPGRAM — Wikipedia, "Arabic grammar": https://en.wikipedia.org/wiki/Arabic_grammar
- WPNOUN — Wikipedia, "Arabic nouns and adjectives": https://en.wikipedia.org/wiki/Arabic_nouns_and_adjectives
- WPSUN — Wikipedia, "Sun and moon letters": https://en.wikipedia.org/wiki/Sun_and_moon_letters
- WPROM — Wikipedia, "Romanization of Arabic": https://en.wikipedia.org/wiki/Romanization_of_Arabic
