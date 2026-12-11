# Polish as the target language

What changes when the target is Polish: 18 extra letters in every font, longer text with long words, seven cases and gender agreement around every slot, player-gender strings. One variant: standard Polish (pl-PL). Sourced facts and codes are in [notes.md](notes.md); game titles in parentheses are cases from the Japanese patches whose lesson carries over.

## 1. Scope and variants
- Tag `pl` / `pl-PL`; LANGID 0x0415, VERSIONINFO code page 1250 (KBD; 1250 *unverified*); Steam API language `polish`; UE3 folder `POL` (`-LANGUAGE=POL`); Infinity EE `lang/pl_PL`. Leftover locale support shows as `pl_PL`, `PLK`, `POL` or 0x415 in the exe.
- No regional variants. Record in the style sheet instead: spelling edition (RJP rules from 1 Jan 2026 or earlier), stat set (PŻ or PW, section 7), courtesy capital Ty/Twój or not, quotes „ ” or straight, dialogue dash. Never mix within a text.
- Work folder `_pl\`; redirected files in `%LOCALAPPDATA%\<abbr>_PL`; test prefix `<ABBR>PL_TEST`.
- Readme in Polish with an ASCII name, `CZYTAJ.txt` (section 10).
- Non-ASCII path test: Documents shown as `Dokumenty`; user names like `Łukasz`, `Użytkownik`.
- Official Polish releases (CD Projekt's Baldur's Gate, 1999 (CHIP)) and community "spolszczenia" give the terms players know; never copy text, ask before reusing community work.

## 2. Encoding and character set
- **Set**: ą ć ę ł ń ó ś ź ż Ą Ć Ę Ł Ń Ó Ś Ź Ż (capitals needed: ALL-CAPS headings, Łódź), plus „ ” « » – — … and U+00A0. Straight quotes and hyphens are acceptable fallbacks; decide once. Fail the build on any unplanned character (LEGO SW).
- **Code pages** (CP, MAZ), order ą ć ę ł ń ó ś ź ż / Ą Ć Ę Ł Ń Ó Ś Ź Ż:

| Encoding | Bytes | Notes |
|---|---|---|
| cp1250 | B9 E6 EA B3 F1 F3 9C 9F BF / A5 C6 CA A3 D1 D3 8C 8F AF | „ ” – — … = 84 94 96 97 85 |
| ISO 8859-2 | B1 E6 EA B3 F1 F3 B6 BC BF / A1 C6 CA A3 D1 D3 A6 AC AF | differs for ą ś ź Ą Ś Ź; no „ ” – … |
| Mazovia | 86 8D 91 92 A4 A2 9E A6 A7 / 8F 95 90 9C A5 A3 98 A0 A1 | keeps all CP437 box glyphs; variants ś 9D, Fido ć/Ć 87/80 |
| CP852 | A5 86 A9 88 E4 A2 98 AB BE / A4 8F A8 9D E3 E0 97 8D BD | loses 20 CP437 box/block glyphs |
| CP437/850/1252 | ó only (Ó in 850, 1252) | cannot carry Polish |

- **cp1252 games**: switch the text path to cp1250 with a font that has the glyphs, or map letters to codes the font is given. **DOS**: Mazovia is the natural mapping for a CP437-derived font (state the variant); CP852 matters only for the VGA text-mode font.
- **Custom slots**: prefer the cp1250 codes when free (files stay readable as Central European). With few slots, fix codes for the frequent ę ą ó ł ż ś ć ń and composite or ring-assign the rest (core encoding-fonts.md, 2).
- **Never ship Polish without diacritics** ("bez polskich znaków"): ł→l can change the word (łapa / lapa).
- **Pass 1250 explicitly**, not CP_ACP: it works on Polish Windows and breaks on 1252 locales or the UTF-8 beta option (Divine Divinity, ToEE).
- **Case in cp1250**: `sub 0x20` works for ć ę ń ó but not ą/Ą B9/A5, ł/Ł B3/A3, ś/Ś 9C/8C, ź/Ź 9F/8F, ż/Ż BF/AF; it garbles Mazovia and CP852. C-locale toupper leaves Polish lowercase ("MIECZ żYWEGO OGNIA"). Patch every site to a Polish table or a no-op (HoMM1/2, Apocalypse). strcmp sorts Ł after Z.
- **AltGr input**: Polish players type ą ę ł with AltGr on the Polish (Programmers) layout 00000415; Windows reports AltGr as Ctrl+Alt (ALT, KBD). Scan-code games see Ctrl+Alt+A and may fire a hotkey. Read WM_CHAR and widen A-Z filters, or keep entry ASCII-only and say so. Never bind patch functions to Ctrl+Alt+letter.

## 3. Fonts and glyphs
All free-licensed; credit them and ship the licence text.
- **Shapes**: ą ę ogonek below-right; ł Ł stroke through the stem; ć ń ó ś ź acute (kreska); ż dot. ź and ż are distinct and both required. A Latin-1 font gives only ó.
- **Small bitmap fonts**: draw the 18 letters by hand in the game's style (cell, stroke, shadow). Latin-ext pixel fonts (Silkscreen, Press Start 2P, VT323) usually have Polish; check ą ę ł ź ż one by one. GNU Unifont covers 8x16.
- **Compositing** with scarce slots: base letter plus overlay: acute for ć ń ó ś ź, dot for ż, ogonek for ą ę, a short diagonal stroke for ł Ł.
- **Marks need room**, in order: shorten capitals by one pixel in the whole font; squeeze the mark to one pixel or let it touch; raise line height (fix everything positioned from it, EoB1). Never drop a mark ("zolw" for "żółw"); draw a narrower one. The ogonek needs a descender row.
- **High resolution**: Noto Sans/Serif, Lato, Source Sans 3, PT Sans/Serif, Fira Sans (FONT). GUST faces (Antykwa Toruńska, Antykwa Półtawskiego, Kurier, Iwona) are Polish designs under the GUST licence; read it first.
- **Metrics**: width entries for all 18; baselines must leave room for the ogonek (HoMM6).

## 4. Layout
- **Length**: +7-16% characters overall, +25-30% for labels up to 10 characters (OWN, on MC and STEAM); long words add wrapped lines beyond that. Budget IBM's +100-200% for buttons. Relocate rather than replace in place; tail-shared strings rarely share (MĘŻCZYZNA / KOBIETA).
- **One-letter words** a i o u w z do not end a line in lines over ~40 characters, never in titles and headings (PWN-P). Glue with U+00A0 or the engine's glue character, or make the wrap refuse "w␠" at line end.
- **Hyphens**: a break at a compound's hyphen repeats it (biało- / -czerwony) (PWN-Z); engines cannot, so never break there.
- **No English hyphenation**: turn it off or use Polish rules; never divide one-syllable words, acronyms, sz rz cz ch dz dż dź (RJP 5.1).
- **Unbreakable** with U+00A0: 20 000, 60 ml, 1945 r., tom 4 (PWN-P, MS).
- **Subtitles** (NF): 2 lines of 42, one line unless over 42, bottom-heavy; 17 cps adults, 13 children; never split adjective/noun, name/surname, nie/verb, preposition/noun; "- " for two speakers; split long cues by time, not by shrinking.
- **Numbers** (CLDR): decimal comma; U+00A0 grouping from five digits only (1234,5; 12 345,5); never comma or period for thousands; 50% without space; 1234,56 zł.
- **Dates and times**: 31.12.2026 (d.MM.y), 31 grudnia 2026 (genitive month), 11 XI 1918 (no periods with Roman months); months and weekdays lower case (RJP 8.2, 11.2.5). 18:30; 14.15 in prose and subtitles (NF).
- **Ordinals**: digit plus period (na 3. poziomie); "Poziom 3" is cardinal; no period after Roman numerals or hours (RJP 11.2.4).
- Touch number and date output only where the engine formats it itself.

## 5. Register and voice
- **Toward the player**: ty is the default in games and platform UI ("Możesz…", "Nie żyjesz!" (MC)). Courtesy capital Ty/Twój is optional (RJP 8.1.3): MS always, PS "Twoim", STEAM lower-case "twój" mid-sentence. Pick one per title.
- **Formal**: Pan / Pani with 3rd-person verbs ("Czego Pan sobie życzy?"), Państwo plural; wy for plural "you". Servants, guards, townsfolk may use Pan/Pani toward a noble or stranger; record it per character. Pan/Pani is gendered ("Pan przybył" / "Pani przybyła"): per-gender string.
- **Courtly and archaic**: Wasza Wysokość, Wasza Królewska Mość, "Panie!" to a lord; waść / waćpan (old gentry address, WIKT) only when the source's tone supports it. thee/thou maps here, not to plain ty.
- **Character sheet**: gender ("unknown" explicitly), address toward the player (ty / Pan-Pani / Wasza Wysokość), own formality, quirks. A wrong gender changes every self-referring past tense and adjective (byłem/byłam, gotowy/gotowa, sam/sama); a wrong address changes every verb and pronoun at the player (masz / ma Pan, twój / Pana).
- **Characters keep the gender the original gives them**; no impersonal or neutral rewording to dodge gender. One address form per NPC unless the story changes it; switching changes every verb, pronoun and possessive.
- **UI**: imperative 2nd singular for buttons (Zapisz, Usuń, Wybierz klasę); verbal nouns for progress (Zapisywanie…); impersonal -no/-to for reports (Zapisano grę (MC)). Sentence case: "Nowa gra", "Wczytaj grę".
- **MS house style** for software-like UI: "Nie można…" for Cannot/Failed to, "Niestety" not apologies, errors end with a period. Its gender-neutral rewording and "kupiłeś(-łaś)" are not used in dialogue.
- **Natural Polish**: drop needless pronouns ("Widzisz to?"); swój for the subject's own; active or -no/-to, not "został zrobiony przez"; right aspect (Zapisz, not "Zapisuj"); no calques ("robić sens", "na końcu dnia", "być w stanie" for every "can").
- **Profanity** at the original strength, uncensored (NF).

## 6. Runtime-assembled text
Seven cases; masculine personal (m1) / animate (m2) / inanimate (m3), feminine, neuter; plural masculine-personal vs other; past tense agrees in gender (GRAM).
- **Slot case**: "You found %s" → Znalazłeś %s (acc: miecz, tarczę); "No %s" → Brak %s (gen: miecza, tarczy); "with %s" → z %s (ins: mieczem); "in %s" → w %s (loc: w Krakowie, w jaskini). A nominative table fails most slots.
- **Agreement**: "%s died" → zginął / zginęła / zginęło / zginęli / zginęły; "%s is broken" → zepsuty / zepsuta / zepsute.
- **Plurals** (CLDR one/few/many/other): 1 moneta; 2-4, 22-24 monety (not 12-14); 0, 5-21, 25-31 monet; 1,5 monety. With 5+ the verb is neuter singular ("Zginęło 5 goblinów"); masculine-personal nouns take that pattern with every numeral ("dwóch strażników"). Plural keys where the engine has them, else "Monety: %d".
- **Names decline**: Raistlin → Raistlina, Raistlinowi, z Raistlinem. 's becomes a following genitive: Raistlin's Staff → Laska Raistlina.
- **"it"** → on / ona / ono by the Polish noun (miecz → on, tarcza → ona).
- **Fixes, best first**:
  1. Whole-sentence keys per case and gender (ICU `select` on gender outermost, `plural` inside, full sentences in each branch).
  2. Tagged tables: gender (m1/m2/m3/f/n/pl) and nom/gen/dat/acc/ins/loc/voc per name and item; templates name the case (`{item:acc}`, `{name:gen}`) and endings (`{zginął|zginęła|zginęło}`), resolved at draw time; translate %s arguments per caller (core injection.md).
  3. System-text devices: a head noun ("Gracz %s dołączył do gry", "Otrzymano przedmiot: %s") or a colon before the slot ("zabity przez: %s") (MC). Logs and system lines only; dialogue gets real sentences.
- **Player gender**: Znalazłeś / Znalazłaś, Jesteś gotowy / gotowa, Pan / Pani: one string per gender (BG's dialog/dialogF); without a token, read the player's sex from game state and pick at draw time. "Znalazłeś(-aś)" (STEAM, MS) is a fallback for system text only, never spoken lines.
- **Lists**: "A, B i C", no comma before i (core translation.md for reordering).
- **Word order**: adjective before the noun (długi miecz) unless the glossary fixes a term; reorder name+noun joins.
- **Hotkeys**: reassign from letters of the Polish label (Wyjdź → W, Opcje → O), unique per menu, never Polish letters (AltGr; MS forbids accented access keys). Hard-coded keys are shown: "[Q] Wyjdź".

## 7. Terms and conventions
| English | Polish | Source |
|---|---|---|
| Settings / Options / Controls | Ustawienia / Opcje / Sterowanie | STEAM, MC, WES |
| New Game / Continue | Nowa gra / Kontynuuj | STEAM, MC, WES |
| Save / Load Game | Zapisz / Wczytaj grę | WES, FLR, MC |
| Quit Game / Back to Game | Wyjdź z gry / Powrót do gry | MC, FLR |
| Delete / Cancel / Back | Usuń / Anuluj / Wstecz, Wróć | STEAM, MC |
| Inventory / Quests / Log | Ekwipunek / Zadania / Dziennik | MC, FLR |
| Achievements | Osiągnięcia | STEAM |
| Easy / Normal / Hard | Łatwy / Normalny / Trudny | MC, WES |
| HP / XP / MP (movement) | PŻ / PD / PR | WES |

- **Stat set**: games use PŻ (punkty życia); Polish D&D 5e uses PW (punkty wytrzymałości). One per title, stated in the readme.
- **D&D**: TM-Semic (2e), ISA (3e-4e), Rebel (5e) differ; one per series glossary (DND); Rebel 5e terms in notes.md.
- **Glossary rows** carry gender and case forms; postfix rules list inflected forms (miecz, miecza, mieczem).
- **Abbreviations** end in a consonant, keep the spelling (godz., not godź.); no period when the last letter matches (nr, dr); SMS-a (MS). Field set: poz., maks., min., godz., szt.
- **Capitalization**: sentence case labels; months and weekdays lower case; town inhabitants and brand products capitalized under the 2026 rules (Krakowianin, Xbox) (RJP).
- **Punctuation**: „ ”, inner « » (CLDR) or » « (NF); period after the closing quote. Prose dialogue lines start with a dash. En dash for ranges without spaces (2017–2021); one … or three dots, never four (MS). Comma before że, który, gdy, aby, żeby, bo, ponieważ; none before i/oraz unless closing an aside; lower case after a colon.
- **Short-word traps**: Space → Spacja, not kosmos; Save → Zapisz, not Ocal; Open → Otwórz, not Otwarte (shop sign); OK not Normalny; compass W reads as wschód (east): use Pn/Pd/Wsch/Zach or keep N/S/E/W; general-goods Plate → talerz, Scales → waga (core review.md).
- **False friends** (HLT): actually ≠ aktualnie, eventually ≠ ewentualnie, pension ≠ pensja, lunatic ≠ lunatyk, data ≠ data (date), novel ≠ nowela, obscure ≠ obskurny, carnation ≠ karnacja.
- **Names**: shorten the title, keep the name (Trinket Mage Pryss → Magini Pryss, not Magini Błyskotek; core review.md).
- **Typed answers**: if the compare can be hooked, accept English and Polish, case- and diacritic-insensitive (zolw = żółw); otherwise "burmistrz (MAYOR)" and "wpisz odpowiedź po angielsku".

## 8. Review lints
```
\b\w+łem\b|\b\w+łbym\b|\b(gotowy|sam|pewien|zmęczony)\b  # male self-reference (flag for female speakers)
\b\w+łam\b|\b\w+łabym\b|\b(gotowa|sama|pewna|zmęczona)\b  # female self-reference (flag for male speakers)
\b\w+łeś\b|\b\w+łaś\b|\bPani?\b  # player-gender forms: line must be split per gender
\((-|-?a|-?aś|-?łaś)\)  # bracket gender forms in dialogue
\bPan(i|a|u)?\b[^.?!]{0,20}\b(masz|jesteś|możesz|chcesz)\b  # Pan/Pani with a 2nd-person verb
\b([2-4]|[2-9][2-4])\s+\w+(ów|ych)\b  # 2-4 with genitive plural (check glossary forms)
\b([5-9]|1\d|[2-9][015-9])\s+\w+[yi]\b  # 5+ with nominative plural (check glossary forms)
\b(brak|bez|do|od|dla|z|ze|w|we|na|o|przy)\s+%\w  # slot after a case-governing preposition: needs a case tag
\b(sie|moze|juz|takze|wiecej|prosze|dziekuje|zloto|zycie|zolw|swiat|wyjscie)\b  # missing diacritics (many = pipeline fallback)
[řěůčšžťďňý]  # Czech/Slovak drift (allow names)
[а-яё]  # Cyrillic lookalikes inside Latin words
\bje\b  # "je" for "jest"
[^,\s]\s+(że|któr\w+|aby|żeby|gdy|ponieważ)\b  # missing comma (mimo że, chyba że: comma before the pair)
,\s+(i|oraz|lub)\b  # comma before i/oraz/lub (fine only closing an aside)
[“"]  # English or straight quotes where the sheet says „ ”
\b(Nowa Gra|Wczytaj Grę|Wyjdź Z Gry)\b  # Title Case labels (extend per title)
(?<![.!?]\s)\b(Stycz|Lut|Mar|Kwie|Maj|Czerw|Lip|Sierp|Wrze|Paźdz|Listop|Grud|Poniedział|Wtor|Środ|Czwart|Piąt|Sobot|Niedziel)\w*  # capitalized month or weekday
\b(aktualnie|ewentualnie|pensj\w*|lunatyk\w*|nowel\w*|sympatyczn\w*|ordynarn\w*)\b  # false-friend candidates (check EN)
(?<![.!?]\s)\b(Ty|Twój|Twoj\w+|Tobie|Ciebie|Cię)\b  # courtesy capital: count against lower-case forms and the sheet
\b(HP|PW|PŻ)\b  # stat sets mixed in one title

Also: one speaker using ty-verbs (masz, jesteś, twój) and Pan/Pani in different lines; self-reference gender against the sheet; slots without a case tag; 5+ with a non-neuter verb; counts of each spelling variant of a name or term including inflected forms.

## 9. Drawn-text checks in tests
- **Per character after NFC**: count Polish letters per string in the translation and drawn.txt; any difference fails. Flag dropped marks (ą→a, ł→l, ż→z), ź/ż swaps, ?, boxes, blanks.
- **Mojibake** of "zażółć gęślą jaźń": `zaÅ¼Ã³Å‚Ä‡` UTF-8 read as cp1252; `zaĹĽĂłĹ‚Ä‡` UTF-8 as cp1250; `za¿ó³æ gêœl¹` cp1250 as cp1252; `gę¶l± jaĽń` ISO 8859-2 as cp1250 (the reverse silently loses ś ą ź); box-drawing glyphs for letters: Mazovia/CP852 read as CP437, or cp1250 as CP852.
- **Glyph test string** `ZAŻÓŁĆ GĘŚLĄ JAŹŃ zażółć gęślą jaźń` placed temporarily in reachable text for every font and size (title, menu, dialogue, small status/number font), read at native size.
- **Clipped marks**: zoom into the cell's top and bottom rows for Ć Ń Ó Ś Ź Ż and the ogonki; the ł stroke visible at small sizes; check buttons, tight list rows, and selection bars redrawn over marks.
- **Uppercasing**: all-caps headings and names show Polish capitals (no lowercase ż ł, no wrong character from `& 0xDF`).
- **Line ends**: no one-letter word at line end; no break at a hyphen.
- **Overflow and truncation**: longest string per box, max-digit numbers, longest names in templates; strings drawn shorter than the translation (fixed buffers).
- **Assembled sentences**: 1, 2, 5, 12, 22 of one item; a feminine and a masculine-personal name.
- **Typed input**: Polish letters via WM_CHAR / SDL text are accepted, stored, drawn; Ctrl+Alt+letter (AltGr) fires no hotkey.
- **Both player genders** through gendered dialogue.

## 10. Release checklist additions
- [ ] Section 9 done: all 18 letters in every font and size, marks unclipped, all-caps, slot sentences, both player genders.
- [ ] Hotkeys from letters of the Polish labels, unique per menu, no Polish letters; or the original key shown when the code compares it.
- [ ] Typed input takes Polish letters via AltGr, or accepts spellings without diacritics and the readme says so.
- [ ] VERSIONINFO language 0x0415, code page 1250.
- [ ] Non-ASCII path test with `Dokumenty` and `Łukasz`; save-folder and profile names stay English (BG2EE).
- [ ] Tested on a 1252 system locale and with the UTF-8 beta option if any path uses CP_ACP.
- [ ] `CZYTAJ.txt` in UTF-8 with BOM, CRLF. Zip names ASCII where possible; Polish names stored UTF-8 with the UTF-8 flag (Python zipfile), never cp1250/cp852 bytes with the flag or UTF-8 without it.
- [ ] Readme states PŻ or PW, how the player is addressed, and how to type names if Polish letters cannot be entered.
- [ ] Font credits (Lato, Noto, GUST licence if used) and OFL.txt included.
