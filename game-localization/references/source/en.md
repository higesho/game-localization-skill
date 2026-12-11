# English as the source language

Notes for translating a game **from English** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice (most from localizing about 100 English PC games into Japanese) and should be checked per title.

## Finding and extracting text
- **Encodings by era**
  - DOS games: ASCII plus the CP437 upper half for box drawing and a few letters (é 82, £ 9C, ½ AB); no curly quotes, en/em dash or ellipsis (CP). Graphics-mode games ignore CP437 and draw from their own font table, whose layout is the real encoding.
  - Windows games: cp1252 (curly quotes 91–94, dashes 96 97, … 85) or plain ASCII (CP); modern engines UTF-8 or UTF-16LE (every second byte 00 for English).
  - A plain `strings` scan finds most text, which makes it easy to miss what is *not* plain: packed formats such as 7-bit and 6-bit alphabets (Krynn, Gold Box), two-letter dictionaries (Westwood, DragonStrike), XOR or +N byte shifts (Menzoberranzan, Dungeon Hack), text in save files and text baked into images.
- **Fonts in the original**: small bitmap fonts with 96–128 glyphs (8×8, 8×16, or proportional with a width table); some are uppercase-only; the high half is often free, or used for control, color and hotkey codes. There is rarely room for another script without relocation or a new font.
- **Strings the code uses as data**: English words double as command keywords (END, CLOSE), file-name parts, cheat codes and sort keys. Find every strcmp target before translating.

## What English does not mark (the translator must decide)
- **Formality and the addressee of "you"**: no T/V distinction, no speech levels, and "you" is the same in singular and plural. Japanese, Korean, German, French, Spanish, Portuguese, Italian, Russian, Polish and Turkish must choose per relationship; record it in a character sheet.
- **Gender**: "you", "I", "friend", "cousin", "teacher", "the player", "they" (singular or plural) leave gender open, and adjectives and verbs never agree. Targets with grammatical gender need a decision per character and per inserted noun.
- **Relative age and kinship**: "brother", "sister" do not say older or younger, which Japanese, Korean and Chinese require.
- **Speaker identity in speech style**: English rarely shows gender, age or status through grammar; Japanese role language and Korean endings will add it, so the sheet must say who is speaking.
- **Plural categories**: English has only "one" and "other" (CLDR), so code that appends "s" or picks between two strings cannot serve Russian or Polish (one/few/many) or languages without plurals.

## What English marks that targets may lose
- **Articles and definiteness** (a / the): absent in Japanese, Korean, Chinese, Russian, Polish and Turkish; the information must be carried by word choice or dropped deliberately.
- **Number** on every noun (sword / swords): CJK targets usually leave it unmarked.
- **Capitalization**: proper names, Title Case labels, ALL CAPS for shouting or emphasis. Scripts without case need another device (brackets, emphasis marks, font weight).
- **Spelling play**: puns on spelling, rhymes, alliteration in spell and item names, acronyms, eye dialect ("gonna", "ya", "ain't") that marks class or region.

## Layout assumptions that break
- **Width**: English UI strings are short. Translations into European languages run 30–40% longer, short labels far more (IGDA; W3C cites IBM's +200–300% for strings up to 10 characters). CJK text has fewer characters but each is about twice as wide and may need more line height (W3C).
- **One byte per character**: buffers, record fields, `%c%c%c` initials, "first N letters" fields and `strncpy` limits sized for ASCII cut multibyte text mid-character.
- **Space-based word wrap**: Japanese and Chinese have no word spaces and need break-anywhere wrapping with line-start/line-end rules; Thai also lacks spaces.
- **Case and character handling**: ASCII toupper/tolower, `& 0xDF`, signed `char` with `movsx`, A–Z input filters, A–Z sorting.
- **Code-built grammar**: `"%s's"`, appending "s", "a" vs "an" chosen by code, fixed word order in `sprintf("%s %s %s")`. Every one needs a template with the target's own order and agreement.
- **Hotkeys** taken from the first letter of the English label, often hard-coded in the key handler.

## Style features needing target equivalents
- **Register** is shown by vocabulary, contractions and sentence length, not grammar: a knight's formal speech and a thief's slang use the same grammar. The target must map them to its own register system.
- **Archaic English** (thou, thee, thy, ye; hath, -est) marks age, religion or royalty; targets use their own archaic or elevated styles.
- **Dialect and eye dialect** mark region and class; choose a target strategy once per character instead of reproducing misspellings.
- **Idioms and phrasal verbs** (give up, put up with, rolls her eyes), sarcasm and understatement.
- **Names that are words** (Stone, Hawk) and descriptive titles: decide which are names to keep and which are meanings to translate; keep personal names intact when titles are shortened.
- **Profanity** has a fairly fine scale (damn → hell → shit → fuck); match the strength, not the literal meaning.

## Common LLM/MT misreadings
- **Polysemy**: "Haste is requested" (hurry) read as the Haste spell; "So I gathered" (so it seems) read as collecting; "more than one space" (squares) read as outer space; "Space" the key vs outer space; "Save" as rescue; "Open" as a shop sign vs a verb.
- **-ing and -ed words** that can be verb, adjective or noun (MS-WT): "Loading Screen", "Cursed Items", "Fighting Words".
- **"it"** given the English referent's gender instead of the target noun's.
- **Singular "they" and plural "you"** read the wrong way, changing who is addressed.
- **Short deduplicated strings** lose context: E/N/S/W, OK, Back, Open; review them with their screen.
- **Capitalized ordinary words taken as names**: list processing that treats capitalized words as items turned "Save and Quit" into "Save, Quit".
- **Onomatopoeia and spelled sounds** ("Hawk! Ptooo!", hawking and spitting) read as words.
- **Literal idioms** and false friends in each target.

## Sources
- CP — Unicode mapping tables CP437, CP1252: https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/
- CLDR — Unicode CLDR language plural rules: https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html
- IGDA — IGDA LocSIG, Best Practices for Game Localization: https://igda.org/wp-content/uploads/2021/04/Best-Practices-for-Game-Localization-v22.pdf
- W3C — W3C Internationalization, Text size in translation: https://www.w3.org/International/articles/article-text-size
- MS-WT — Microsoft Writing Style Guide, Writing tips for global content (house style): https://learn.microsoft.com/en-us/style-guide/global-communications/writing-tips
