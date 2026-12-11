# Italian as the target language

What changes when the target is Italian. Default it-IT, which Swiss Italian players read too; it-CH differs in formats and a few words. Engine cases in parentheses come from the Japanese patches; Italian facts carry a source code from [notes.md](notes.md).

## 1. Scope and variants
- LANGIDs (VERSIONINFO): it-IT 0x0410 (default), it-CH 0x0810; ANSI 1252, OEM 850 (LCID). Steam API `italian`; UE3 `ITA` (`-LANGUAGE=ITA`); Infinity EE `lang/it_IT` (BG EE ships `dialog.tlk` and `dialogf.tlk` there, BG).
- **it-IT by default.** An it-CH build is a postfix pass for formats (12'345.50, CHF) and a few words (Natel, azione = special offer) (CH), not a second translation.
- Regional speech is a per-character choice recorded in the sheet, used sparingly, never the default voice.
- Work folder `_it\`; readme `LEGGIMI.txt`. Path test: user names like Niccolò, Mosè or D'Angelo (an apostrophe in the path); Explorer shows "Documenti".
- **Leftover support**: search the exe for `it_IT`, `ITA`, `ITALIAN`, 0x410; many 1990s PC games had Italian releases, and some English builds still ship Italian files. Use them for terms, never copy their text.

## 2. Encoding and character set
- **Letters**: à è é ì ò ù and À È É Ì Ò Ù: 12 beyond ASCII. **È matters most**: every sentence starting "È" needs it. Occasional í ó ú (some publishers mark closed vowels), î (principî), foreign names (Müller); budget them only if the script uses them.
- **Accents** (UNITO): grave on à ì ò ù and open è (è, cioè, caffè); acute on closed é (perché, né, affinché, ventitré). Capitals keep them: È, LUNEDÌ.
- **"E'" for È** is a keyboard workaround (no È key, KBD; SOLO), still found in shipped games (BG2 EE mixes ~1,200 "E'" with ~2,600 "È" and writes "CAPACITA'", BG). **Write È whenever the font can carry it.** Fall back to E' only with no free slot and no headroom, then everywhere (CITTA', PIETA'), recorded in the glossary and readme. Never É for È.
- **Apostrophe**: everywhere (l'arma, un'ascia, dell'oro, po'). ASCII ' (safe in every font) or ’ (needs a glyph, breaks code that splits on '): one per build.
- **Symbols**: « » then “ ” (CLDR), …, – and — (dialogue and asides in books), º ª for ordinals (° is a common stand-in), €, U+00A0.

| Code page (CP) | Lacks |
|---|---|
| cp1252 | nothing (À C0 È C8 Ì CC Ò D2 Ù D9; “ ” ‘ ’ — … at 93 94 91 92 97 85) |
| ISO-8859-1 | “ ” ’ — … (the typographic apostrophe is the usual casualty) |
| CP437 | À È Ì Ò Ù (Í Ó Ú Î); has à 85 è 8A é 82 ì 8D ò 95 ù 97, É, « » º ª |
| CP850 | nothing (À B7, È D4, Ì DE, Ò E3, Ù EB; lowercase at CP437 bytes) |

- **Scheme**: Unicode engines as-is (only atlas glyphs). Windows ANSI: cp1252, passing 1252 (or 28591) instead of CP_ACP (Divine Divinity, ToEE). DOS: CP850 is Italy's default code page (DOS); fonts derived from CP437 usually have the lowercase letters, so the job is adding five capitals (or just È) in free slots. Custom maps: 12 static slots (MM2, Stronghold); prefer cp1252 or CP850 bytes. A 7-bit or 6-bit packed alphabet has no room: an escape code, or the E' fallback recorded per title (Krynn).
- **Case mapping**: the C locale gives "CITTà"; `sub 0x20` works for Latin-1 (è E8 → È C8) but garbles CP437 and custom codes.
- **Apostrophe as delimiter**: formats quoting with `'` (SQL-like tables, INI, script literals, CSV) break on l'arma; escape it, use ’, or check the parser.
- **Input**: the Italian keyboard types à è ì ò ù directly, é with Shift+è, no accented capitals (KBD); scan-code readers get the US key (è arrives as `[`).
- **Byte limits**: accents 1 byte in cp1252/CP850, 2 in UTF-8. Initials collide (Chierico/Cavaliere both "C").

## 3. Fonts and glyphs
- **High resolution**: Noto Sans/Serif, Source Sans 3, PT Sans/Serif, Fira Sans, Titillium Web (OFL) cover the set and punctuation.
- **Pixel sizes**: draw the few glyphs by hand in the game's style; many pixel fonts are ASCII-only. GNU Unifont covers 8x16.
- **Composition**: only two accent shapes (grave, acute), so drawing base letter plus accent at a per-letter offset is cheap.
- **Accented capitals need headroom** (È À in 8 px cells). In order: shorten all capitals by a pixel; one-pixel or touching accents; raise the line height; last resort the E' fallback, consistent and documented. Never drop the accent silently (CITTA).
- **Apostrophe width**: give ' and ’ a narrow advance, or "l' arma" looks spaced.

## 4. Layout
- **Length**: running text +15–25% (TFX); short labels far more (W3C: an Italian short string ~300%; IBM +200–300% up to 10 characters). Short English commands become phrases ("Inventory" key → "Apri o chiudi l'inventario", MC).
- **Relocate by default**; in-place only where it fits. Tail sharing breaks (MALE inside FEMALE; MASCHIO not inside FEMMINA): split and relocate. Size buffers for the longest Italian string.
- **Abbreviations**: cut after a consonant with a period, at least two letters removed (Impostaz., Liv., Att., Dif., Esp., Q.tà) (MS-IT); PF, PE, CA, FOR DES COS INT SAG CAR. One per word, everywhere; avoid where possible.
- **Line breaking**: space-based wrap works; no kinsoku and no break spaces. **Never break after an elision apostrophe** (l' | arma): patch a wrap that treats `'` as a break point. Games rarely hyphenate Italian; English hyphenation patterns break Italian syllables (ca-sa, ar-ma), so turn hyphenation off.
- **Subtitles** (NF-IT, house style): 2 × 42 characters, 17 cps (children 13); "- " per speaker; numbers 1–10 in words. Split long cues by time.
- **Formats** (CLDR; only where the engine formats them):

| | it-IT | it-CH |
|---|---|---|
| Number | 1234,5 ; 12.345,5 (no grouping for 4 digits) | 12'345.5 (ASCII apostrophe) |
| Currency | 1.234,56 € | CHF 1'234.56 |
| Percent | 50% | 50% |
| Date | 31/12/26; 5 dicembre 2026 | 31.12.26 |
| Time | 18:30 (prose also 18.30, UNITO) | 18:30 |

- Months and weekdays lowercase.
- **Ordinals**: 1º, 1ª; the official D&D text prints both "5º livello" and "1° livello" (DND): prefer º, accept ° where the font lacks it.
- **Numbers select the article**: l'8, l'11, dell'80% (CLDR ordinal category "many": 8, 11, 80, 800); "il %d° livello" fails for 8 and 11.

## 5. Register and voice
- **Forms**: tu (default toward the player and among peers); **Lei** formal singular, 3rd-person verb, capitalized Lei/La/Le in formal writing; **voi** as courtesy singular (historical, courtly, rural or southern speech; fantasy nobles and servants); Loro (formal plural) rare and stiff; Vostra Maestà, Vostra Grazia (TR-ALL).
- **UI uses tu** ("Premi Invio", "Vuoi continuare?"), like Steam, PlayStation, Minecraft, current Microsoft and the Wizards D&D glossary (STEAM, PS, MC, MS-IT, DND). The older impersonal infinitive ("Selezionare un file") reads like a manual: only for software-like UI, recorded in the style sheet.
- **Narration** addressing the player follows the UI form (tu; voi to the party).
- **Sheet fields**: gender (or unknown), form toward the player (tu / voi / Lei) and each companion, formality, regional colouring if any, quirks. No gendered agreement, voi, dialect or slang without evidence.
- **Medieval fantasy default**: tu among companions and commoners, voi toward and between nobles and superiors (BG2 EE: ~11,000 tu strings, ~830 voi, BG). Lei in a fantasy court reads as modern.
- **One form per speaker pair**; a switch is a story beat and rewrites every verb, possessive, clitic and imperative: hai / avete / ha; tuo / vostro / Suo; ti / vi / La; vieni / venite / venga. Lei is easily misread as "she" and voi as plural: tag each line with its addressee.
- **Gender**: a wrong gender changes every self-referring adjective and participle (stanco/stanca, sono andato/andata, grato/grata). Characters keep their gender; no slash endings, schwa or "Ti diamo il benvenuto" rewrites by default.
- **Player gender**: one string per gender (sei stato/stata, benvenuto/benvenuta, amico mio / amica mia), in NPC lines and the player's own. BG2 EE ships dialogf.tlk for this (~7,700 of 103,600 strings differ, BG); Minecraft's "Sei morto/a!" is an engine limit, not a model. Add a token if the engine lacks one.
- **Open relations** (cousin, friend, singular they): decide, record, write by hand.

## 6. Runtime-assembled text
- **The article depends on the next word's first sounds**, not only gender (TR-ART):

| Next word | m. sing. | m. pl. | indef. m. |
|---|---|---|---|
| consonant | il | i | un |
| s+consonant, z, x, gn, ps, semivowel i | lo | gli | uno |
| vowel | l' | gli | un (no apostrophe) |

- Feminine: la / l' / le; una / un'. Examples: il cavaliere, lo scudo, lo zaino, lo gnomo, l'arco, gli elmi, i guanti; un'ascia but un elmo. An adjective in front moves the choice: l'elmo but il vecchio elmo.
- **Foreign words** take the article of their sound: il widget, l'host (h ignored), il Web, il whisky; often masculine, but la password (MS-IT, TR-ART).
- **Articled prepositions fuse**: del dello dell' della dei degli delle; al allo all'…; nel nello nell' nella…; dal…; sul…. "Il potere di %s" and "Sei entrato in %s" need the noun's article class.
- **Agreement**: "%s è rotto" fails for la spada (rotta); "%s è stato distrutto/a".
- **Plurals** (CLDR): one = exactly 1, 0 is plural ("0 monete"), exact millions take "di". Invariable nouns (i file, le città) still change the article. Without plural keys: "Monete: %d". ICU: `select` outermost, `plural` inside, a full sentence per branch.
- **Word order**: Long Sword → Spada lunga; Sword of Fire → Spada di fuoco; Raistlin's Staff → Bastone di Raistlin. Capitalization of item names mid-sentence: pick one style (section 7).
- "it" → lo/la by the Italian noun. Lists: "A, B e C".
- **Strategy**: tags `m/f/mp/fp` plus article class (`il/lo/l'`, `la/l'`) in item and name tables; draw-time tokens `{il}` `{del}` `{nel}` `{un}` `{-o/-a}`; whole-sentence keys; per-caller variants (core injection.md). Generate tags by script from the translated noun's first letters and glossary gender; hand-check exceptions (pn, foreign words, l'hobgoblin).

## 7. Terms and conventions
- **Elision and truncation** (TR-ART, UNITO): l'arma, un'ascia (feminine only), dell'oro, un elmo; plural articles are not elided (no "gl'"); po' (not pò); qual è (no apostrophe). Euphonic d only before the same vowel (ed Enrico, ad Arturo; "ad esempio" is set); BG has 609 "ad un", common but avoid.
- **Capitalization**: days, months, languages, nationalities lowercase; labels and headings in sentence case ("Nuova partita"); lowercase after a colon (MS-IT). Older games used Title Case ("Salvataggio Rapido", "Spada Lunga", BG); choose one style per title.
- **Quotes**: « » then “ ” (CLDR); Netflix uses " " (house style); BG uses straight " (BG). Decide once. The em dash is normal in books; Microsoft's ban is house style.
- **UI wording**: imperative (Salva, Esci, Riprendi la partita); progress "Salvataggio in corso…", "Caricamento..."; errors "Non è possibile + infinitive" (MS-IT avoids "Impossibile…"), verb dropped where natural ("Memoria insufficiente"); no Please/Sorry. Keys INVIO, ESC, MAIUSC, BARRA SPAZIATRICE, CANC (MS-IT); Minecraft writes Invio, Maiusc sin. (MC).

| English | Italian (notes.md) |
|---|---|
| Settings / Options / Controls | Impostazioni / Opzioni / Comandi |
| Continue / Resume / Back | Continua / Riprendi / Indietro |
| Save / Load / Quick Save | Salva / Carica / Salvataggio rapido |
| Back to Game / Quit Game | Riprendi la partita / Esci dal gioco |
| Achievements | Achievement (Steam), Progressi (MC) |
| Inventory / Journal | Inventario / Diario |

- **Player jargon** takes -are verbs (killare, droppare, lootare); PG, PNG for NPC (CR-GDR).
- **D&D**: 5e (DND) Punti Ferita, Classe Armatura, Tiro salvezza, Grado di sfida (GS), CD, Trucchetto, FOR DES COS INT SAG CAR; 2nd edition as in the Italian Infinity games (BG) THAC0, PE, Tiri-salvezza, Neutrale Puro. One edition per series. Orc → Orco, Ogre stays Ogre (BG): keep them distinct.
- **Glossary entries carry gender and article class** (lo scudo, l'ascia, gli elmi).
- **Short-word traps**: N/E/S/W → N/E/S/O; Space → Barra spaziatrice, not spazio; Save → Salva (also "rescue"); Open → Apri, not Aperto; Light → luce or leggero; general-goods Plate → piatto, not armatura a piastre; Scales → bilancia; Divine Host → schiera; Bolts → quadrelli or fulmini; push/pull → spingere/tirare (lever puzzles).
- **Names**: shorten titles, keep names ("Maga Pryss"); Drake → "Drago" is a replacement, not allowed.
- **False friends** (FF): attualmente, eventualmente, libreria (Steam's game "Libreria" is fine), sensibile, pretendere, parenti, argomento, fattoria (full list in notes.md).
- **Calques**: redundant subject pronouns ("Tu hai trovato"), possessives with body parts ("Alza la tua mano"), passive everywhere, "realizzare" for notice, "fa senso"; indicative where written Italian needs the subjunctive ("Credo che sia").
- **Hotkeys**: from the Italian label (Esci → E, Opzioni → O), unique per menu, no accented letters, avoid g (MS-IT); fixed keys shown "[Q] Esci".
- **Typed answers**: accept E' and unaccented spellings too where the compare can be hooked.

## 8. Review lints
```
\b(il|i|del|al|dal|nel|sul|un)\s+(s[bcdfghlmnpqrstvz]|z|gn|ps|x)   il scudo, un zaino
\b(lo|uno|dello|allo|dallo|nello|sullo)\s+[bcdfghlmnpqrtv][aeiou]   lo cavaliere
\bun'\s*[a-z]|\bun\s+[aeiou]           un'/un before a vowel: check noun gender
\bl'\s*[bcdfghlmnpqrstvz]|\b(il|la|lo)\s+[aeiouàèéìòù]   l' before consonant, la arma (lo iato is correct)
\bgl'|qual'è|\bun pò\b|\bpò\b          elision errors
\b(perchè|poichè|benchè|affinchè|nè)\b    grave for acute
(^|[.!?]\s+|["«]\s*)E'\s|[A-Z]{2,}[AEIOU]'(\s|$)   E' fallback where the font has È
\b(ed|ad|od)\s+[^aeiouAEIOU\s]         euphonic d before a consonant or other vowel
\b(perche|citta|puo|gia|piu|cosi|liberta|verita)\b   lost accents
\bsono (stato|andato|pronto|stanco|grato|sicuro)\b   masculine self-agreement vs sheet
\b(siete|avete|potete|volete)\b        voi forms: compare with tu forms in one speaker
\b(Lei|Suo|Sua|La prego)\b             Lei forms: compare with the sheet
\b(del|dello|della|nel|nella|al|allo|alla|sul|dal)\s+%s   fused article before a slot
\b(y|pero|muy|también|usted|hechizo|ahora|não|você)\b|ñ|¿|¡|ción\b|ção\b   Spanish/Portuguese drift
^(Tu|Io)\s+\w+                         redundant subject pronoun
\b[A-Z][a-z]+ [A-Z][a-z]+ [A-Z][a-z]+\b   Title Case inside sentences (allowlist names)
\b(the|and|you|your|with)\b            leftover English
```
- False-friend pairs (EN + IT in one unit): actually/attualmente, eventually/eventualmente, library/libreria (review), sensible/sensibil-, pretend/pretend-, parents/parenti, realize/realizz- (review: "realizzare un sogno" is fine).
- Many lost-accent hits mean an ASCII step in the pipeline: fix the encoding, not the lines.
- **Do not "fix"**: "ad esempio", "un po'", "qual è", un elmo, a recorded E' fallback, courtesy voi, Title Case if the style sheet chose it.

## 9. Drawn-text checks in tests
- **Count accented letters and apostrophes** per string in the translation and drawn.txt (NFC); any difference fails.
- **Mojibake**: `Ã¨ Ã© Ã  Ã²` = UTF-8 read as cp1252; box-drawing characters where accents belong = cp1252 read as CP437/850.
- **Dropped accents** (è as e, perché as perche); grave capitals missing from CP437 fonts; ’ drawn as a box or ? when the font lacks it.
- **Clipped accents** on È (every sentence-initial È), À, Ì, Ò, Ù: zoom at native size into labels, buttons and highlighted rows.
- **Test string** `ÀÈÉÌÒÙ àèéìòù l'un'po' «»` once per font and size.
- **Uppercasing**: CITTÀ, not CITTA or CITTà. **E' fallback**: if chosen, no stray È; if not, no E' where the font shows È.
- **Input**: type accented letters through WM_CHAR / SDL text input.

## 10. Release checklist additions
- [ ] `LEGGIMI.txt` in UTF-8 with BOM and CRLF; zip entry names ASCII (no accents or apostrophes), or UTF-8 with the UTF-8 flag.
- [ ] VERSIONINFO 0x0410 (0x0810 for an it-CH build).
- [ ] Every font and size has à è é ì ò ù À È É Ì Ò Ù (and í ó ú î º ª « » ’ “ ” if used).
- [ ] Typed names and answers accept accents, or unaccented and E' spellings work and the readme says so.
- [ ] Path test with an accented or apostrophe user name (D'Angelo); save and profile folder names stay English.
- [ ] Readme states Italian (it-IT), the address form toward the player (normally tu), and any E' fallback; font credits and OFL.txt.
