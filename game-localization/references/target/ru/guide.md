# Russian as the target language

What changes when the target is Russian: a second script (66 letters, each a byte ≥ 0x80 or two UTF-8 bytes), longer and wider text, and cases, genders and plural forms around every placeholder. One standard variant. Sourced facts and codes: [notes.md](notes.md).

## 1. Scope and variants
- Tag `ru` / `ru-RU`; LANGID 0x0419 (VERSIONINFO); ANSI code page 1251, OEM 866 (KBD). Steam API `russian` (STEAM); UE3 folder `RUS`; Infinity EE `ru_RU`.
- One variant. Ukrainian and Belarusian are separate languages; their letters or words are errors (section 8).
- Work folder `_ru\`; test prefix `<ABBR>RU_TEST`.
- Readme `README_RU.txt` (ASCII name), UTF-8 with BOM, CRLF.
- Non-ASCII path test: Documents shown as `Документы`; Cyrillic user names (`Иван`) are common.
- Look for leftover Russian support (`ru_RU`, `RUS`, 0x419 in the exe): many games had an official Russian edition whose font already has Cyrillic. 1990s-2000s unlicensed and fan translations (Fargus, Zone of Games) exist for many titles (WPFAR, GOGFAN): terms only, no text without the authors' permission.

## 2. Encoding and character set
- **Letters**: А-Я, а-я plus Ё ё: 66 glyphs. Put Ё ё in every font even if the text writes ё only where needed (WPYO).
- **Symbols**: « » „ “ — – … №, U+00A0, U+2011 (unbreakable hyphen), U+202F (before г. in long dates, CLDR).
- **Not needed**: і ї є ґ ў, ѣ ѳ ѵ, unless a name or archaic inscription uses them.
- **Latin look-alikes** (А В Е К М Н О Р С Т Х а е о р с у х) are different code points; a Latin letter inside a Russian word breaks search, case mapping and sorting. Lint it.
- **Unicode engines**: as-is; a letter is 2 UTF-8 bytes (D0/D1 xx), so byte-limited fields hold half as many letters.

| Code page | А-Я | а-я | Ё / ё | « » — … № | Use |
|---|---|---|---|---|---|
| cp1251 | C0-DF | E0-FF | A8 / B8 | AB BB 97 85 B9; „ 84, “ 93, NBSP A0 | Windows ANSI text paths |
| CP866 | 80-9F | A0-AF, E0-EF | F0 / F1 | only № FC; keeps CP437 box drawing | DOS |
| KOI8-R | E0-FF | C0-DF | B3 / A3 | none | imported text only |
(CP, RFC1489, WP866; ISO-8859-5 and Mac Cyrillic are rare, positions in notes.md)

- **Custom mapping** (ASCII-only font): about 70 codes; use the high half at cp1251 or CP866 positions so files stay readable, minus the engine's special codes (core encoding-fonts.md, 2-3). Look-alikes may share Latin bitmaps, never codes. A 7-bit path needs an all-caps font, an escape code or a slot ring (Gold Box, Krynn, Wasteland). Never overwrite Latin glyphs with Cyrillic (old community technique, HABRH).
- **cp1251 traps**: я = 0xFF stops text where code compares a signed char with EOF or uses 0xFF as a sentinel; Ё ё are outside C0-FF, so `c >= 0xC0` misses them.
- **Case pairs** (patch every toupper / `& 0xDF` / ±0x20 site):
  - cp1251: +0x20, but Ё A8 ↔ ё B8 (+0x10).
  - CP866: А-П +0x20, Р-Я +0x50, Ё F0 ↔ ё F1; `& 0xDF` turns р-я into box drawing.
  - KOI8-R: lowercase C0-DF, capitals E0-FF; bit 7 stripped gives case-inverted Latin ("Привет" → "pRIWET") (RFC1489).
  - The C locale leaves Cyrillic lowercase: "МАГИЧЕСКИЙ меч" (HoMM1/2, ToEE, Dungeon Lords).
- **Pass 1251 instead of CP_ACP** (Divine Divinity, ToEE): CP_ACP works only on Russian Windows without the UTF-8 beta option.
- **Keyboard**: ЙЦУКЕН, KLID 00000419 (KBD). WM_KEYDOWN and scan codes carry the Latin key (Ф = VK_A); only WM_CHAR / SDL text input delivers Cyrillic, and only in the Russian layout (Alt+Shift or Win+Space switches).
- **Sorting**: cp1251 order is alphabetical except Ё ё; CP866 splits lowercase; KOI8-R is not alphabetical; collation puts ё with е (WPYO).
- **Initials**: one-byte codes avoid split letters, but class initials collide (Воин / Волшебник / Вор all В).

## 3. Fonts and glyphs
Free licenses only; credit them and ship OFL.txt (GF, TERM).
- **High resolution and images**: PT Sans / Serif / Mono, Noto Sans / Serif, Fira Sans, IBM Plex, Roboto, Rubik.
- **Pixel sizes**: hand-drawn Cyrillic in the game's style usually looks best. Free pixel fonts with Cyrillic: Press Start 2P (8x8), Pixelify Sans, Tiny5, Terminus (6x12 to 16x32), GNU Unifont (8x16). Silkscreen and VT323 lack Cyrillic.
- **Reuse look-alikes**: А В Е К М Н О Р С Т Х / а е о р с у х copy Latin glyphs. к м н т are not k m h t; lowercase в н т are small capitals. About 22 capitals and 26 lowercase must be drawn.
- **Wide**: Ж Ш Щ Ы Ю М ж ш щ ы ю м; a 5-6 px cell cramps them; give wider advances.
- **Headroom**: descenders Д Ц Щ д ц щ у р ф; marks on Ё Й. In 8 px shorten capitals one pixel, use one-pixel dots for Ё, or raise line height and fix what is placed from it (EoB1). Scaleform clipped descenders until ascent/descent were adjusted (HoMM6).
- **Upright shapes**: cursive т looks like m, и like u.
- **8 px floor**: if Ж Щ Ы are illegible, use the DOSBox overlay (core encoding-fonts.md, 6).

## 4. Layout
- **Length**: about +9% characters on average (ALC); labels up to 10 characters +100-200% (IBM); letters wider. Long words (Характеристики, Восстановление) do not shorten by rephrasing. Count pixels.
- **Abbreviations**, one per word in the glossary: Ур., макс., мин., шт., ед. (MC), ОЗ or HP, Сил Лов Тел Инт Мдр Хар, КД. Cut before a vowel (Хар., not Ха.); Хар-ки also exists. Standard: стр., см., и т. д., ч, мин, с, г., дн., КБ, МБ (MS-RU). Never two forms.
- **Breaking**: spaces. Hyphenation optional; if used: no single letter or vowelless group on a line, no break before ь ъ ы й, prefixes whole (под-бить), acronyms and "40%-ный" unsplit (WPPER).
- **Keep together** with U+00A0: number and unit (10 км), initials and surname, т. е.; "1-го" with U+2011; no-break space before a dash (WPPER).
- **Dialogue** starts with — ("— Иди, — сказал он."); never strand a dash at a line end.
- **Subtitles** (NF-RU): 2 lines of 42 characters, bottom-heavy; 17 cps adults, 13 children; ≤ 7 s; never split close pairs (хороший парень); "- " per speaker; numbers one to ten in words. Russian cues run long: split by time, not by font size.
- **Numbers**: 1 234 567,5 (comma, U+00A0 groups). CLDR groups four digits; NF-RU only from 10 000. Pick one.
- **Formats** (CLDR): 1 234,56 ₽; "50 %" (NF-RU "50%"); 31.12.2026, "31 декабря 2026 г." (genitive, lowercase); weekdays lowercase (пн); 18:30.
- **Ordinals**: 1-й, 2-я, 5-го, 10-му; none with dates (1 мая), Roman numerals or after the noun (таблица 25) (MEL).

## 5. Register and voice
- **ты**: close people, children, animals, contempt, prayer. **вы**: strangers, elders, superiors, groups. Verbs, possessives, imperatives follow (ты знаешь / твой / иди ↔ вы знаете / ваш / идите).
- **Polite вы to one person**: plural verb and short adjective (вы были правы), full adjective by gender (вы такая весёлая). Never "вы был".
- **UI**: lowercase вы, imperative Нажмите (STEAM, MC, PS, MS-RU). Courtesy capital Вы exists (WES) but fiction and most UIs use lowercase (TJ). A ты game keeps ты throughout.
- **Character sheet**: gender (or "unknown"), ты/вы toward the player and where it switches (вы → ты as a relationship grows), the player's form toward them, formality, quirks. A wrong gender breaks every first-person past tense and short adjective (пришёл / пришла, рад / рада).
- **Characters keep gender and voice.** Unknown gender: decide from evidence and record it; for shared speaker codes use present tense or wording the line allows, never slash forms.
- **Player character**: one string per player gender (ты нашёл / ты нашла; section 6); never plural вы to dodge gender (GPLAY's advice is house style).
- **Narration**: literary past tense; never addresses the party against the style sheet.
- **Archaic and royal**: Ваше Величество, сударь / сударыня, милорд; ибо, дабы, сей sparingly; gods and kings say ты. thee/thou → ты plus elevated words.
- **Colloquial** (чё, щас) only where the English is equally marked; eye dialect → light colloquial Russian, not misspellings.

## 6. Runtime-assembled text
- **Cases**: "You killed %s" accusative (волка, крысу); "with %s" instrumental (мечом); "in %s" prepositional (в Невервинтере). Nominative-only tables cannot fill these.
- **Agreement**: adjectives, participles, past tense: "%s сломан / сломана / сломано / сломаны".
- **Animacy**: masculine animate and all animate plurals take the genitive form as accusative (убил волка, взял меч; увидел волков, взял мечи). Tables need an animate flag.
- **Plurals** (CLDR one/few/many/other): 1, 21 монета; 2-4, 22 монеты; 0, 5-20, 11 монет; 1,5 монеты. "Выдано %s уровней" fails for 1, 2, 21 (MC bug). Use plural keys (gettext nplurals=3, ICU) or restructure: "Получено монет: %d" (MS-RU), "Уровень чар: %s" (MC), "осталось %1 дн.".
- **Player gender**: masculine and feminine string per token (BG/EE dialog/dialogF). No token: add one that reads the player's sex from game state at draw time.
- **"it"** → он / она / оно by the Russian noun (меч → он, секира → она).
- **Order**: Long Sword → Длинный меч; Sword of Fire → Меч огня / Огненный меч; Raistlin's Staff → Посох Рейстлина.
- **Fixes, in order**: (1) case-tagged tables `{nom, gen, dat, acc, ins, prep, gender, animate}`, templates call `{acc}`; (2) variants by gender/number (`{-ен/-на/-но/-ны}`); (3) nominative after a colon ("Получен предмет: %s"); (4) whole-sentence keys. Never slash forms ("нашёл(-ла)", "файл(-а, -ов)") or neutral "Пользователь %s ответил" (MS-RU house style).
- **Lists**: "A, B и C", no comma before и. **Item names mid-sentence**: lowercase (взял длинный меч).

## 7. Terms and conventions
- **House conventions** (style sheet, never mixed): ё everywhere (MC) or only where needed (все/всё, names; NF-RU), STEAM mixes, PS none; quotes « » with „ “ (CLDR) or straight inner quotes (MS-RU); — spaced in text, – unspaced in ranges; UI вы case; ОЗ/HP, ОМ/MP, Ур./Lvl; names transcribed, translated or Latin per category.
- **Capitalization**: first word only (Длинный меч, Сохранить игру); Title Case only in proper names (Забытые Королевства). Months, weekdays, nationalities lowercase; no capital after a colon.
- **Punctuation**: one …, no space before; acronyms without periods (ЦРУ); comma before что / который; "Note:" → "Примечание.", "Caution:" → "Внимание!" (MS-RU).
- **UI phrasing**: buttons infinitive or noun (Сохранить, Отмена); errors "Не удалось + infinitive"; "your" only where ownership matters.
- **Names**: practical transcription (WPTR): Turner → Тернер, Wood → Вуд, Whitefield → Уайтфилд, doubled consonants kept; traditional forms for historical names; nicknames translated only when meaning matters (NF-RU). One spelling (Рейстлин, not also Райстлин).
- **Glossary entries** carry gender, animacy and case forms (волк m. anim.: волка, волку, волком, о волке); postfix.tsv must cover every form (меч, меча, мечу, мечом, мече, мечи).

| English | Russian (sources in notes.md) |
|---|---|
| Settings / Continue | Настройки (MC also Параметры) / Продолжить |
| Save Game / Load Game | Сохранить игру / Загрузить игру |
| Quit / Quit Game | Выйти / Выйти из игры (Steam: Выход) |
| Back / Cancel / Done / Delete | Назад / Отмена / Готово / Удалить |
| Controls / Inventory / Achievements | Управление / Инвентарь / Достижения |
| Easy / Normal / Hard | Лёгкая / Нормальная / Сложная (agrees with сложность) |
| Armor / Damage / Victory / Defeat | Броня / Урон / Победа / Поражение |
| Experience level / Max Health | Уровень опыта / Максимальное здоровье |
| Hit points | очки здоровья (ОЗ), очки жизни, HP |

- **D&D** (Hobby World 5e, 2019-2021, via dnd.su): Хиты, Класс Доспеха, Бонус мастерства; Жрец, Следопыт, Плут, Чародей, Колдун, Волшебник; Дварф, Полурослик, Гном (gnome) (HW, DNDSU). Older games used гном for dwarf; one vocabulary per series.
- **Short-word traps**: E/N/S/W → В/С/Ю/З on a compass only; Space → Пробел (not космос); Save → Сохранить (not Спасти); Open → Открыть (not Открыто); goods Plate → тарелка (not латы), Scales → весы (not чешуя); Divine Host → воинство.
- **False friends**: accurate → точный, artist → художник, magazine → журнал, family → семья, decade → десятилетие, actual → настоящий, fabric → ткань, sympathetic → сочувствующий.
- **Hotkeys**: from the translated label (Выход → В), unique per menu. A Cyrillic key compared as a character works only in the Russian layout: accept both (Ф ↔ A) or show the Latin key, "[S] Сохранить". Scan-code games: show the key they expect.
- **Typed answers**: if the compare can be hooked, accept English and Russian, case-insensitive, ё = е; else show "мэр (MAYOR)" and "введите ответ на английском".

## 8. Review lints
```
[А-Яа-яЁё][A-Za-z]|[A-Za-z][А-Яа-яЁё]   mixed-script word
[іїєґўІЇЄҐЎ]|\b(що|це|але|дуже)\b   Ukrainian/Belarusian (та, як: by hand)
[A-Za-z]{4,}   leftover English (allowlist)
\.\.\.   three dots for …
 - | -- |(?<=\S)—(?=\S)   hyphen as dash; unspaced dash
"[^"]*"|“[^“”„]*”   straight or English quotes
:\s+[А-ЯЁ][а-яё]   capital after colon
\b[А-ЯЁ][а-яё]+ [А-ЯЁ][а-яё]+   Title Case (allowlist names)
(?<=[а-яё,] )В(ы|ас|ам|ами|аш\w*)\b   mid-sentence Вы (if lowercase chosen)
\w+\(-?\w*(,\s*-\w+)*\)   slash forms нашёл(-ла)
\bвы\s+(был|была|было|готов|готова|прав|права)\b   polite вы, singular agreement
\bя\s+(был|пришёл|сделал|нашёл|готов|рад|должен|уверен)\b   masculine self (vs sheet)
\bя\s+(была|пришла|сделала|нашла|готова|рада|должна|уверена)\b   feminine self (vs sheet)
\b(ты|тебя|тебе|твой|твоя|твоё|твои)\b   ты and вы forms toward one listener
\b(вы|вас|вам|ваш|ваша|ваше|ваши)\b   in one speaker's lines: flag the mix
(\d+|%d|\{\w+\})\s+[а-яё]+   number + noun: check CLDR category
\b(в|с|к|о|у|от|до|из|без|для|нет)\s+(%s|\{\w+\})   slot after a case-governing word
(%s|\{\w+\})\s+(убит|найден|сломан|получен)[аоы]?\b   agreeing participle after a slot
\b(ее|еще|идет|пришел|нашел)\b   е for ё (if ё everywhere)
аккуратн|артист|магазин|фамили|декад|симпатичн|актуальн|фабрик   false friend (if EN cognate)
```
Also: one abbreviation per term; spelling variants of names across case forms (name_scan.py, glosscheck.py); "?" or dropped letters mean an ASCII fallback in the pipeline.

**Review focus**: add types agreement / case / plural. Free word order hides subject/object swaps: check case endings, not position. Seen: "rolls her eyes" → катает глаза (закатывает); "Haste is requested" → "Запрашивается Ускорение"; "more than one space" → "больше одного пробела". Fixing register means every pronoun, verb, imperative and possessive in the line. Do not "fix" style-sheet choices (ё, quotes, ОЗ, lowercase вы). Reject neutral or slash rewrites, a shared player-gender line rewritten into one gender, a runtime fragment forced into one case, and calques ("делает смысл", "your" everywhere, passive chains).

## 9. Drawn-text checks in tests
- **Count Cyrillic letters** per string in the translation and drawn.txt; any difference fails.
- **Mojibake**: `РџСЂРё` (UTF-8 as cp1251); `Ïðèâåò` (cp1251 as Latin-1: A-family API on non-Russian Windows); box drawing (cp1251 as CP866); case-inverted text (KOI8-R); ?, boxes or Latin letters (missing glyph, ASCII fallback).
- **Stops** at the first я (0xFF sentinel) or first Cyrillic byte (signed check); only Ё ё missing (range from 0xC0).
- **Test string** per font and size: `АБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯ абвгдеёжзийклмнопрстуфхцчшщъыьэюя «»—…№` and "Съешь же ещё этих мягких французских булок, да выпей чаю".
- **Clipping**: zoom on Й Ё marks and descenders in buttons, tight list rows and highlighted rows.
- **All caps**: no lowercase Cyrillic or box drawing in headings.
- **Truncation**: strings drawn shorter than the translation (fixed buffer, first-N-bytes), besides overflow.txt.
- **Agreement**: numbers 1, 2, 5, 11, 21, 0; masculine, feminine and plural nouns in each template; male and female player.
- **Input**: Cyrillic names and answers via WM_CHAR; every hotkey in both layouts.

## 10. Release checklist additions
- [ ] All 66 letters and the punctuation used, in every font and size (small number and tooltip fonts too).
- [ ] Marks and descenders unclipped; all-caps text correct.
- [ ] Hotkeys unique per menu and working in both layouts (or the Latin key shown).
- [ ] Typed input takes Cyrillic, or the English answer is accepted and the readme says to switch layout.
- [ ] Plural, case and gender forms checked (1/2/5/11/21, m/f/pl nouns, both player genders).
- [ ] `README_RU.txt` UTF-8 with BOM (old Notepad shows cp1251 mojibake otherwise), CRLF; mentions ё, ты/вы or ОЗ choices only if surprising.
- [ ] Zip names ASCII; Cyrillic only as UTF-8 with the UTF-8 flag (Python zipfile sets it); never cp866/cp1251 names flagged as UTF-8.
- [ ] VERSIONINFO language 0x0419.
- [ ] Path test with `Документы` and a Cyrillic user name; W-series APIs (HoMM3); save-folder names stay English (BG2EE).
- [ ] Tested on a non-Russian system locale and with the UTF-8 beta option if anything uses CP_ACP.
- [ ] Batch files with Cyrillic lines run via PowerShell with `chcp 65001`.
- [ ] Font credits and OFL.txt.
