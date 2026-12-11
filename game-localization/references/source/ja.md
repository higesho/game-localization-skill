# Japanese as the source language

Notes for translating a game **from Japanese** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Encodings to try, by era**
  - PC-98, DOS and Windows games before ~2010: **Shift_JIS / CP932**. Lead bytes 81–9F, E0–EF (CP932 also ED–EE, FA–FC), trail 40–7E, 80–FC; half-width katakana are single bytes A1–DF (WP-SJIS, UMAP).
  - **0x5C trail bytes ("dame-moji")**: ソ 83 5C, 表 95 5C, 能 94 5C, 予 97 5C. Code that treats 5C as `\` (C escapes, paths, parsers) breaks them (WP-SJIS). Never search, replace or case-convert SJIS byte by byte.
  - **CP932 is not JIS:** 81 60 is U+FF5E in CP932 but U+301C (wave dash) in JIS tables; 81 5F, 81 61, 81 7C differ too (UMAP). CP932's NEC and IBM extensions (① 87 40, name kanji like 髙) are missing from JIS X 0208 fonts (WP-SJIS).
  - **EUC-JP** (bytes A1–FE; half-width kana 8E xx) in Unix/web-era tools. Modern: UTF-8 or UTF-16LE.
- **Byte patterns** for locating string tables:

| Word | CP932 | EUC-JP | UTF-8 | UTF-16LE |
|---|---|---|---|---|
| セーブ (save) | 83 5A 81 5B 83 75 | A5 BB A1 BC A5 D6 | E3 82 BB E3 83 BC E3 83 96 | BB 30 FC 30 D6 30 |
| 戻る (back) | 96 DF 82 E9 | CC E1 A4 EB | E6 88 BB E3 82 8B | 3B 62 8B 30 |

- **Mojibake:** `ƒZ[ƒu` is SJIS read as cp1252; runs of 繧 繝 縺 are UTF-8 read as CP932; `¥` for `\` means a JIS X 0201 font (WP-SJIS).
- **Engines and formats**
  - RPG Maker 2000/2003: LCF binary (RPG_RT.ldb, Map*.lmu), strings in the author's code page with no marker; EasyRPG LcfTrans extracts .po (LCF). XP/VX/VX Ace: Ruby Marshal .rxdata/.rvdata/.rvdata2, UTF-8, often packed in .rgssad/.rgss3a. MV/MZ: UTF-8 JSON in data/ (MZ), plus text in js/plugins.js.
  - WOLF RPG Editor: Data/*.dat, MapData/*.mps (WOLF), often packed in .wolf; 2.x is usually Shift_JIS.
  - KiriKiri/KAG: .ks and .tjs in .xp3 archives; Shift_JIS in KiriKiri2, UTF-8 in KiriKiri Z, UTF-16LE with BOM for both (KRZ).
  - NScripter: encrypted nscript.dat, .sar/.nsa archives, Shift_JIS only; English releases used ONScripter-EN (NS).
  - TyranoScript: HTML5, data/scenario/*.ks. Ren'Py: use the `tl/<language>` framework, not script edits (RENPY). Unity: TextMeshPro atlases hold only the glyphs the game uses.
- **Original fonts:** full-width square cells for kana and kanji, half-width for ASCII and half-width kana; 16 px (PC-98 16×16 kanji with 8×16), 12 and 24 px are common. Latin may exist only as full-width ＡＢＣ.
- **Lengths in bytes:** a 12-byte SJIS name field is 6 Japanese characters but 12 Latin letters.

## What Japanese does not mark (the translator must decide)
- **Subject and object are dropped** whenever clear. Recover them from honorific and giving verbs (くれる toward the speaker, あげる away).
- **Number:** no plural; たち is optional and means "X and company". **Definiteness:** no articles.
- **Gender:** no grammatical gender; 彼/彼女 are rare in dialogue. It comes from pronouns, speech and art. Decide per character, record it in the character sheet and keep it.
- **Tense:** past and non-past only. ～ている is progressive or resulting state (死んでいる = is dead).
- **Address:** names and titles replace "you".

## What Japanese marks that targets may lose
- **Keigo** (sonkeigo, kenjōgo, teineigo) and shifts between です/ます and plain speech show distance and mood. Map to T/V where the target has it; in English use word choice, titles and tone.
- **First-person pronouns as characterization:** 僕 (boyish), 俺 (rough male), あたし (casual female), わたくし (formal), わし (old man), 拙者 (samurai), own name (childish).
- **Role language 役割語** (Kinsui 2003): じゃ/わし sage, ですわ noble lady, ござる samurai (RL). Use the target's own stock voices.
- **Sentence-final particles** (よ ね ぞ ぜ わ かしら) carry gender and attitude.
- **Honorific suffixes** (-san, -kun, -chan, -sama, senpai) encode relationship; dropping one (呼び捨て) can be a plot point (HON).
- **Script choice:** katakana for robots or stilted speech, all-hiragana for children.
- **Furigana jokes:** ruby with a non-standard reading (強敵 read とも "friend") carries two meanings (JLREQ §3.3).

## Layout assumptions that break
- **No word spaces:** engines break at any character or rely on manual breaks. Latin targets need a word-wrap routine or hand wrapping.
- **Counted widths:** limits are N full-width characters (13 per subtitle line in NF-JA), boxes N × cell. Latin needs pixel measurement.
- **Kinsoku:** 。、」 and small kana may not start a line, 「 may not end one (JLREQ §3.1.7–3.1.8).
- **Vertical text** (縦書き) and **ruby** (JLREQ §2.3, §3.3): Latin targets usually need horizontal layout.
- **Full-width punctuation** and space U+3000 sit inside strings; convert them, except in strings the code compares.
- **Expansion:** 装備 becomes "Equipment", "Ausrüstung"; plan 2–4× room or abbreviations.
- **Text in images:** logos, graphic menus, sound effects in CGs.
- **Counters** (%d個, %d人) need the target's plural rules (CLDR: Japanese has only "other").

## Style features needing target equivalents
- **Onomatopoeia and mimetics** (ドキドキ, しーん): verbs, adverbs or the target's own sound words; drawn ones need retouching.
- **Dialects:** Kansai-ben (comic, merchant, blunt), Tōhoku (rural). Pick one target voice per character.
- **Wordplay** (dajare, pun names): adapt rather than footnote.
- **Names:** Western releases usually reverse the family-first order; since 2019 the government keeps it in English (NAME). Pick one order per project. Romanize in Hepburn (shi, chi, tsu, fu), not Kunrei (si, ti, tu, hu); the 2025 council report moves the official system to these common spellings (ROMA). Long vowels: Ryūji, Ryuuji or Ryuji; pick one. Trace katakana foreign names to the source spelling.
- **Honorifics:** fan translations often keep -san/-chan; official releases usually turn them into names, titles and tone. Follow what the target audience naturally reads; corporate guides are house style.
- **Ellipsis and tilde:** …… (two U+2026) is a pause, ―― a break, ～ a drawn-out playful vowel. Convert to target punctuation.

## Common LLM/MT misreadings
- Dropped subjects given to the wrong person; くれる/あげる direction reversed.
- Gender guessed from unisex names (Kaoru, Makoto, Hikaru) against speech evidence; a ボク-speaking girl turned into a boy.
- 僕/あたし/わし flattened to a neutral "I" with no voice left; keigo flattened; いただきます translated literally.
- Katakana loanwords read as English: マンション (apartment), テンション (excitement), クレーム (complaint); L/R guesses (ロード load/road/lord).
- Names translated as words (ヒカリ "light", サクラ "cherry blossom").
- 万/億 grouping: 1万 = 10,000, 1億 = 100,000,000, 3万5千 = 35,000.
- はい to a negative question confirms the negative ("Yes, I won't").

## Sources
- UMAP — Unicode mapping tables CP932, JIS0208, SHIFTJIS: https://www.unicode.org/Public/MAPPINGS/
- WP-SJIS — Wikipedia, "Shift JIS": https://en.wikipedia.org/wiki/Shift_JIS
- LCF — EasyRPG Tools (LcfTrans): https://github.com/EasyRPG/Tools
- MZ — RPG Maker MZ script reference, database (ja): https://rpgmakerofficial.com/product/mz/plugin/javascript/script_reference/database.pdf
- WOLF — Wolf Trans: https://github.com/elizagamedev/wolftrans
- KRZ — KiriKiri Z documentation: https://krkren.github.io/documents/casual_user.html
- NS — Wikipedia, "NScripter": https://en.wikipedia.org/wiki/NScripter
- RENPY — Ren'Py, "Translation": https://www.renpy.org/doc/html/translation.html
- JLREQ — W3C, Requirements for Japanese Text Layout: https://www.w3.org/TR/jlreq/
- NF-JA — Netflix Japanese Timed Text Style Guide (house style): https://partnerhelp.netflixstudios.com/hc/en-us/articles/215767517
- CLDR — Unicode CLDR plural rules: https://github.com/unicode-org/cldr-json
- RL — Wikipedia, "Role language": https://en.wikipedia.org/wiki/Role_language
- HON — Wikipedia, "Japanese honorifics": https://en.wikipedia.org/wiki/Japanese_honorifics
- NAME — Wikipedia, "Japanese name": https://en.wikipedia.org/wiki/Japanese_name
- ROMA — MEXT, 改定ローマ字のつづり方（答申）, 2025-08-20: https://www.mext.go.jp/b_menu/activity/detail/2025/20250820_2.html
