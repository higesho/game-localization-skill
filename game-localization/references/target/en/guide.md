# English as the target language

What changes when the target is English, translated from Japanese, Chinese, Korean or a European language. en-US and en-GB are treated equally; neither is the default: pick one per title (section 1). Engine lessons come from about 100 English-to-Japanese patches (titles in parentheses), applied in reverse. Sourced facts and codes: [notes.md](notes.md).

## 1. Scope and variants
- Tags `en`, `en-US`, `en-GB`; Windows LANGID 0x0409 / 0x0809 (LCID).
- Steam has one English (API `english`, Web API `en`), no US/UK split (STL); UE3 folder `INT`; Infinity EE `en_US`; Minecraft `en_us` and `en_gb` (MC).
- **Choose the variant before translating** (series' existing English, publisher, audience) and record its conventions in the style sheet: spelling, quotes, serial comma, dash, dates, vocabulary. Never mix (color and colour in one text reads as careless).
- **Both variants:** translate once, derive the other with a spelling pass (`postfix_gb.tsv` / `postfix_us.tsv`: whole word, case- and plural-preserving), review vocabulary by hand (section 7). Two builds or a switch.
- Work folder `_en\`; test prefix `<ABBR>EN_TEST`.
- Readme `README.txt`, UTF-8 with BOM, CRLF; states variant, honorific and romanization policy.
- Non-ASCII path test: English Windows shows `Documents`; test an accented user name (`José`) and, for CJK games, source-encoded file and save names on a 1252 system.

## 2. Encoding and character set
- **Character set:** printable ASCII plus the chosen typography: ’ ‘ “ ” (or straight), — (US) or spaced – (UK), … (or three dots). By decision: é ï (café, naïve), £ €, ×, ō ū if romanization keeps macrons. Fail the build on anything else (usual culprits: curly quotes, dashes, full-width punctuation pasted from the source).
- **Code pages:** CP437 has é £ ½ « » ° but no ‘ ’ “ ” – — …; cp1252 has them at 85 and 91-97 (CP); Latin-1 lacks 80-9F.
- **CJK double-byte text path (the common case): keep English bytes plain ASCII.** The draw loop reads a lead byte and always consumes the next. cp1252 punctuation (85, 91-97) lies in the lead range of Shift_JIS (81-9F, E0-FC), GBK, Big5 and CP949 (81-FE) (WW) and swallows the next letter. Use ' " - ... there, or map typographic punctuation to custom single-byte codes the routine draws.
- **Freed space:** with English in place, the kanji/hanzi/hangul glyph table, its cache and the half-width katakana slots (Shift_JIS A1-DF) can hold a Latin font and codes for ’ “ ” — … é, if no source text left (kept names, debug text, save strings) needs them.
- **Unicode and cp1252 games:** English fits. **DOS fonts:** some lack lowercase.
- **Instead of CP_ACP** (English players run 1252): convert any source text that stays (kept names, file names) with the source code page passed explicitly, 932, 936, 949, 950, 1361, 51932, 54936 (MSCP), or 1252 for European sources (Divine Divinity, ToEE). Better: make every translated string ASCII or UTF-16. Source-encoded file names go through W APIs (HoMM3).
- **Traps:** a stray lead byte from truncation eats the next character or the terminator (MM2, MM3, Stronghold); bytes below 80 used as color, name or wait codes (Gold Box, Krynn): list them before inserting letters; full-width ASCII (Ａ U+FF21, U+3000) in the source: normalize on extraction; fields sized for 2-byte characters ("first 2 characters of the class") cut English words: assert at build time.

## 3. Fonts and glyphs
Distributed glyphs only from free fonts; never MS Gothic, SimSun, Gulim or other OS fonts.
- **Options, best first:** (1) the game's own half-width font, if it has lowercase, readable shapes and a width table (many Japanese DOS/Windows games carry 8x16 ASCII beside 16x16 kanji); (2) a new proportional Latin font in the game's style with per-glyph advances, drawn through the game's routine so color and shadow come free (HoMM4, Divine Divinity); (3) full-width Latin (Shift_JIS 82 60...): spaced out, twice as wide, test builds only.
- **High resolution and images:** Noto Sans / Serif, Source Sans 3, PT Sans, Fira Sans (GF).
- **Pixel sizes:** hand-drawn glyphs in the game's style look best. Free options: Press Start 2P, Silkscreen, VT323, Pixelify Sans, Tiny5 (OFL, GF), Departure Mono (OFL), m5x7 (CC0), GNU Unifont 8x16 (GPLv2+ with font exception, or OFL). Check lowercase, curly quotes and dashes first.
- **Descenders:** square CJK cells have no descender row; g j p q y need one.
- **OS fonts by name:** a CJK game asking GDI for MS Gothic or SimSun gets a substitute on an English system; request a Latin font explicitly.

## 4. Layout
- **Length:** about 1.5 times the characters of Japanese (IGDA); a CJK character is about two Latin characters wide (W3C), so pixel width is often close but short labels grow (攻撃 4 bytes → Attack 6). Byte limits hold more often than pixel widths: measure in pixels. From German, French, Spanish or Portuguese, English is usually shorter (IGDA).
- **Cell arithmetic** (`count × 16`, column counters, cursor positions in cells) needs a real width function.
- **Wrap:** replace break-anywhere CJK wrap (with kinsoku) by a pixel-measured wrap that breaks at spaces and after hyphens only. Strip source break spaces (U+3000, padding) and manual breaks every N full-width characters; keep breaks only where the layout needs them.
- **No hyphenation;** shrink or abbreviate a long name. U+00A0 (Mr. Smith, 10 km) only if font and wrap handle it.
- **Vertical source text** (tategaki) becomes horizontal, often an image rebuild.
- **Abbreviations:** HP, MP, SP, Lv, EXP or XP, ATK, DEF, STR...; one per term in the glossary.
- **Subtitles:** ≤2 lines of 42 characters, one line unless longer, bottom-heavy; 20 cps adults, 17 children; 5/6 s to 7 s; break after punctuation or before conjunctions and prepositions; never split article/noun or first/last name (NF-US, NF-UK, NF-GEN). A 13-character Japanese line (NF-JA) usually needs splitting by time.
- **Numbers** (only where the engine formats them): 1,234.5 in both (CLDR); rewrite 万 grouping (3万 → 30,000).

| Item | en-US | en-GB |
|---|---|---|
| Short date | 12/5/26 | 05/12/2026 |
| Long date | December 5, 2026 | 5 December 2026 (no "th": GOVUK, OXU) |
| Time | 6:30 PM | 18:30; 12-hour with lowercase am/pm |
| Currency | $1,234.56 | £1,234.56 |
| Prose numbers | zero-nine in words (MS-US) | one-nine (MS-GB) |

- **Ordinals:** 1st 2nd 3rd 4th, 11th 12th 13th, 21st (CLDR); generate them where the source builds 第3.

## 5. Register and voice
No T/V, no speech levels: register lives in vocabulary, contractions, sentence length and address (sir, ma'am, my lord, Your Majesty).
- **Character sheet fields:** gender (or "unknown"), age group, status, source markers (keigo or speech level, first-person pronoun 僕/俺/儂/拙者/本座, endings, 您/你, 반말/존댓말), chosen English voice (archaic, clipped, flowery, folksy, formal), address toward the player and others, honorific handling, dialect, profanity level.
- **Role language → English voices:** one voice per character, kept in every line. Do not map one source dialect onto one English accent wholesale (Kansai speakers in Yakuza Ishin); choose by status and formality. Regional accents for regions (Dragon Quest IV DS) are a project decision (LOCX).
- **Archaic:** thou (subject), thee (object), thy / thine (before vowels and alone), ye (plural); thou art / hast / canst, -est in the 2nd person singular; he hath / doth, -eth (THOU). If it cannot be kept correct, use formal modern English.
- **Gender:** characters keep the gender the original gives them (he/she, sir/ma'am, lord/lady). Where the source leaves it unmarked, decide from evidence and record it; no default neutral rewording. Player-gender lines get one string per gender (he/she, his/her, sir/ma'am); add a gender token in the patch if the engine lacks one.
- **Plural "you"** (あなたたち, 你们, 너희): "you all", "both of you" or rephrase where it matters.
- **Profanity keeps its strength and intent** (NF-US, NF-UK); mild-looking source words can carry strong force (くそ, 他妈的, 씨발). Never soften, moralize or add politeness.
- **Honorifics: two schools; pick one per title** (ANN, LOCX):
  - **Keep** -san, -sama, -kun, -chan, senpai, sensei; hyung, oppa, noona, unnie, -ssi, -nim; shixiong, shijie, gege: stories set in Japan, Korea or China where relationships matter, fan translations, the Yakuza series. Explain unfamiliar terms once.
  - **Adapt** into English relations (Mr. Tanaka, Master, Senior Brother, Big Bro, the name alone, my lord): stories set elsewhere, children's titles, fully localized series (Ace Attorney). Wuxia sect titles become "Senior Brother", "Elder", "Sect Leader"; "martial brother" misled readers into reading blood brothers (WXW).
  - A rule may mix ("keep senpai, drop -san"); accidents may not.
- **UI:** imperatives ("Press any key"), contractions fine, no routine "Please" (MS-US).

## 6. Runtime-assembled text
- **Articles:** CJK sources have none. "%sを手に入れた" → "You got a Potion / an Ether / 3 Potions / the Silver Key / some gold". Tag each noun (indefinite article, plural form, uncountable, proper) and resolve `{a}` / `{the}` at draw time. a/an follows the sound (an hour, a unicorn): store it per item.
- **Plurals:** "one" is exactly 1 ("1 day", "0 days", "1.5 days") (CLDR). Counters (3個, 5명, 3只) become plurals; irregular plurals need a field (Knives, Mice, Sheep); otherwise "Potions: %d" or "Potion ×%d".
- **Pronouns and possessives** (`{he}`, `{his}`) from the actor's gender and number; one rule for names ending in s (James's / James').
- **Word order:** CJK puts modifiers first, the verb last: "%s の %s" is "Sword of Fire" or "Fire Sword"; "%s を %s に使った" needs a per-template translation.
- **Remove source grammar code:** particle pickers (を/が; 을/를, 이/가 by final consonant), Chinese 了 / 的 appended by code, honorifics inserted by code.
- **Capitalize a sentence-initial insert** ("%s attacks!") at draw time; fix item-name capitalization (Potion vs potion) once.
- **Lists:** "A, B and C" with the style sheet's serial-comma rule, only when every item is translated.
- **Shared fragments:** with source-keyed lookup, adding an article or plural to a one-word fragment changes every other use; use tags and whole-sentence keys, not flattened wording.

## 7. Terms and conventions
- **Spelling** (WP-SP): US -ize, -or, -er, -se, single l (defense, traveler, canceled), license and practice as verbs too. UK -ise in most press (GOVUK, OXU, MS-GB) or Oxford -ize with -our/-re; licence (noun) / license (verb), practise (verb), programme (not software). Word lists in section 8.
- **Vocabulary:** mom/mum, pants/trousers, flashlight/torch, cell phone/mobile phone, movie theater/cinema, "Monday through Wednesday" / "to" (MS-GB).
- **Fixed spellings:** keys and compared strings keep the code's spelling; SRD terms are US-spelled (Armor Class): in en-GB keep them as names or respell all (SRD).
- **Quotes:** US double first, single inside, periods and commas inside (CMOS, NF-US). UK books single first (OXU); NF-UK and MS-GB double; UK puts full stops and commas outside unless part of the quote. Curly in games and books; straight is Microsoft house style. 「」 become quotes only for quotations; add none the source lacks.
- **Serial comma:** CMOS and MS-US yes; MS-GB and OXU no, unless needed for clarity.
- **Dashes:** US em dash; UK spaced en dash (MS-GB, OXU). One … or three dots; no …… or "!?!?".
- **Capitalization:** Title Case for menu items, buttons and screen titles in games and platforms ("Save and Quit to Title": MC; "Manage Downloads": ST); sentence case for messages. MS-US sentence-style labels are house style, for software-like UI only.
- **Game and UI terms:** Settings (Steam, PlayStation) / Options (Minecraft); Achievements (Steam) / Trophies (PlayStation); saved data (PS) / save data (Nintendo) / saved games (Xbox); Quit Game, Back to Game, Save and Quit to Title (MC); Controls, Controller (sources in notes.md).
- **D&D:** SRD terms (list in notes.md); reusing SRD text needs its CC BY 4.0 attribution statement (SRD).
- **Romanization:** Japanese modified Hepburn (shi, chi, tsu, fu, ji; Ken'ichi), long vowels as macrons, doubled or bare (Ryūji / Ryuuji / Ryuji): pick one (LOC, MEXT). Korean Revised Romanization (Hong Gil-dong) except established spellings (Kim, Lee, Park) (NIKL). Chinese Hanyu Pinyin without tone marks; Wade-Giles only for older works or established Taiwanese names (Kaohsiung) (WP-TW). One spelling per name in game, glossary and readme.
- **Name order:** given-family is traditional for Japanese names; Japan's government has asked for family-first since 2019-2020 (NAME). Korean and Chinese stay family-first. Decide once.
- **Loan names** in katakana or Hangul trace back to the intended original (ワーウルフ → Werewolf, a German- or Latin-looking name → its real spelling); check official English art, manuals, logos, ROM data. Names that are words (Hana, 小龙) stay names unless the original treats them as titles.
- **Short-word traps:** 決定 Confirm/Decision, 戻る Back/Return, compass letters; a general-goods 皿 is a plate, not plate armor (ui_short.py, keyfix.json).
- **Hotkeys:** from the translated label (Quit → Q, Options → O), unique per menu, marked in the label; keep source number or cursor keys working; hard-coded keys shown as "[Q] Quit".
- **Typed answers** in kana or hanzi: accept the English answer case-insensitively in a hooked compare, or offer multiple choice; riddles on source wordplay (kanji parts, homophones) need an English riddle with the same answer.

## 8. Review lints
```
[぀-ヿ㐀-鿿가-힯]          leftover kana, han, hangul (allowlist kept names)
[！-～　]|[、。「」『』【】・～‥]|……       full-width forms, CJK punctuation
\b(colour|armour|honour|favour|behaviour|centre|theatre|defence|offence|grey|traveller|cancelled|licence|catalogue|programme)s?\b   UK forms in en-US
\b(color|armor|honor|favor|behavior|center|theater|defense|offense|gray|traveler|canceled|catalog)s?\b|\bmom\b   US forms in en-GB (allow SRD names)
\b\w+(is(e|ed|es|ing)|isation)\b                    -ise in en-US or Oxford text (review: realise, organise)
-(san|sama|kun|chan|dono|senpai|sensei|ssi|nim)\b|\b(oppa|hyung|noona|unnie|shixiong|shijie|gege)\b   honorifics where the sheet says adapt
\ba [aeiouAEIOU]|\ban [^aeiouAEIOU\W]                a/an by letter (review: a unicorn, an hour)
\b1 [A-Za-z]+s\b|\b(the the|a a|an an)\b            "1 items", doubled words
\bthee (is|are|art|hast)\b|\bthou (are|is|has|have|was)\b|\byou (art|hast|dost)\b|\b(he|she|it) \w+est\b   broken archaic grammar
It can't be helped|do (our|my|your) best|[Aa]s expected of|Is that so\?|…huh   translationese (count per speaker)
!\?|\?!|\.{4,}|…{2,}|(?<=\S) {2,}(?=\S)              doubled marks, ellipses, padding spaces
```
Also: he/him/his near a female character's name (and the reverse), "it" for a person, "the guards … he"; one name in several romanizations (ou/ō/oo/o, uu/ū/u, shi/si, tsu/tu, ji/zi, n'/n); a term abbreviated two ways (STR vs Str.); a reviewer switching variant or honorific policy.

## 9. Drawn-text checks in tests
- **Swallowed letters** after punctuation or at a line start (a byte read as a lead byte). Script: any character of the translation missing from drawn.txt, or any non-ASCII character in drawn.txt the translation lacks, fails.
- **Stray CJK glyphs** where a quote, dash or ellipsis belongs; full-width letters where half-width were planned.
- **Mojibake** from source text that stayed (names, file names) on a 1252 system: `ƒ` `‚` `ã` runs.
- **Wrap and spacing:** words split mid-word, a line starting with a space, double spaces from padding, full-cell letter spacing, gaps from a missing width entry; check the longest paragraph per box.
- **Truncation:** strings drawn shorter than the translation (fixed buffer, first-N-bytes field); longest string per box, maximum digits, longest names in templates.
- **Descenders** clipped in square cells: list rows, highlighted rows, single-line labels.
- **Glyph test string** in every font and size: `The quick brown fox jumps over the lazy dog 0123456789 ‘’“”—…` plus é or ō if used.
- **Assembled text** with a singular, a plural, a vowel-initial item, a female and a male actor.
- **Typed input** from an English keyboard (WM_CHAR / SDL text input); run on a 1252 locale and the source locale.

## 10. Release checklist additions
- [ ] Every font and size, small fonts included, passes the section 9 checks.
- [ ] Typed input (names, answers, save names) works from an English keyboard, or the English answer is accepted and the readme says so.
- [ ] One spelling variant (lint clean); honorific and romanization policy applied everywhere; the readme states all three.
- [ ] `README.txt` UTF-8 with BOM, CRLF; ASCII names in the zip. Source-encoded names that must stay are stored as UTF-8 with the UTF-8 flag, never Shift_JIS/GBK names with the flag.
- [ ] VERSIONINFO 0x0409 or 0x0809.
- [ ] Tested on a 1252 locale with an accented user name; save-folder and profile names stay in the source form and still open (BG2EE); the readme says if anything needs the source locale.
- [ ] Font credits and licenses (OFL.txt, Unifont, m5x7); SRD attribution if SRD text is reused.
