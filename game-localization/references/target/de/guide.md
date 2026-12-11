# German as the target language

What changes when the target is German. Default de-DE; de-CH is a derived build, de-AT only on request. Engine cases in parentheses come from the Japanese patches; German facts carry a source code from [notes.md](notes.md).

## 1. Scope and variants
- LANGIDs (VERSIONINFO): de-DE 0x0407 (default), de-AT 0x0C07, de-CH 0x0807, de-LU 0x1007, de-LI 0x1407; ANSI 1252, OEM 850 for all (LCID). Steam API `german`; UE3 `DEU` (`-LANGUAGE=DEU`); Infinity EE `lang/de_DE`.
- **de-DE by default.** Austrian and Swiss differences in games are spelling, typography and formats, not grammar.
- **de-CH, derived**: ß→ss, ẞ→SS, „“→«», ‚‘→‹›, 1'234.5 (RW §25 E2, CH). Written Swiss text is standard German, not dialect (Minecraft's de_ch is a dialect joke pack, MC).
- **de-AT on request**: Jänner (CLDR), optional Geschoß, Szepter, Zwetschke (RW word list); otherwise de-DE.
- Recording: glossary variant columns; `fixes.json` value a string or `{"de": ..., "ch": ...}`; `postfix.tsv`, then `postfix_ch.tsv` / `postfix_at.tsv`. A derived build needs no second meaning review: review the postfix diff and run the variant lints.
- **Spelling**: current official rules (1996/2006, revised 2011, 2017, 2024) (RW, RFDR). Old releases and fan translations use pre-1996 spelling (daß, Fluß); decide per title (normally current) and record it.
- Work folder `_de\`; readme `LIESMICH.txt` in German. Path test: user names like Jürgen or Weiß; Explorer shows "Dokumente" ("Eigene Dateien" on XP).
- **Leftover support**: search the exe for `de_DE`, `DEU`, `GER`, `german`, 0x407; English builds of games with a German release may keep a German slot or font.
- **Official German editions** give terms players know; never copy their text. Some changed terms or content (Wolfenstein II: "das Regime", "Kanzler", WOLF), so their lines may not match the English, and reporters may own that edition.

## 2. Encoding and character set
- **Letters**: ä ö ü ß Ä Ö Ü, seven beyond ASCII. Foreign letters (é ç ñ å) only if names use them.
- **Capital ẞ (U+1E9E)**: allowed beside SS since 2017; the 2024 rules list STRAẞE before STRASSE (RFDR, RW §25 E3). No legacy code page has it; many fonts lack it. **Default to SS in caps**; ẞ only where font, encoding and style sheet allow. Netflix forbids it (NF-DE, house style).
- **Symbols**: „ “ ‚ ‘, » « (books), « » ‹ › (Swiss), –, …, §, €, U+00A0. Straight " and - are acceptable fallbacks; decide once per title.

| Code page | German letters (CP) | Lacks |
|---|---|---|
| cp1252 | E4 F6 FC C4 D6 DC DF | ẞ; has „84 “93 ‚82 ‘91 –96 —97 …85 €80 |
| ISO-8859-1 | same | „ “ ‚ ‘ – … € |
| CP437 / CP850 | ä84 ö94 ü81 Ä8E Ö99 Ü9A ßE1 (E1 = β/ß in 437) | „ “ – … € |
| DIN 66003 | @§ [Ä \Ö ]Ü {ä \|ö }ü ~ß (DIN) | all else |

- **Scheme**: Unicode engines as-is (only atlas glyphs). Windows ANSI: cp1252, passing 1252 (or 28591 raw) instead of CP_ACP, which passes on a German PC and fails elsewhere or with the UTF-8 beta option (Divine Divinity, ToEE). DOS fonts: glyphs at the CP437/850 bytes; many fonts already have them, so check early. Custom maps: seven letters fit statically (MM2, Stronghold); reuse the cp1252 or CP437 byte when free. Do not use the DIN layout if `[ \ ] { | } ~ @` are control codes.
- **Case mapping**: ß has no one-byte capital; uppercase is "SS" (one byte longer) or ẞ; ẞ lowercases to ß (UCD). Byte tables leave ß in caps or map it wrong; the C locale leaves umlauts lowercase ("SCHLüSSEL"); `sub 0x20` works for Latin-1 ü→Ü only. Patch to a table with ß→SS and a bigger buffer, or a no-op.
- **Sorting**: dictionary order treats ä like a; phonebook order as ae; Austrian phonebook puts ä after a, ß after ss (CLDR).
- **Byte limits**: umlauts are 1 byte in cp1252/CP850, 2 in UTF-8. Initials collide (Krieger/Kleriker both "K").

## 3. Fonts and glyphs
- **High resolution and images**: Noto Sans/Serif, Source Sans 3, PT Sans/Serif, Fira Sans (OFL); check ẞ per font. Blackletter titles only with an OFL blackletter.
- **Pixel sizes**: draw the seven glyphs by hand in the game's style; most pixel fonts are ASCII-only. GNU Unifont covers 8x16.
- **Composition**: base vowel plus two dots at a per-letter offset. ß cannot be composed: own glyph with ascender and clear bowl, wider than most lowercase (own width entry).
- **Umlauted capitals need headroom** in 8 px cells. In order: shorten all capitals by a pixel; dots touching or inside the cap height; raise the line height; last resort AE OE UE in ALL-CAPS UI only, documented. Never in running text.
- Caps-only fonts: ß becomes SS in the text. Give U+00A0 the advance of a space if used.

## 4. Layout
- **Length**: about +30% for running text is lore (*unverified*; measure). IBM via W3C, % of English: ≤10 chars 200–300, 11–20 180–200, 21–30 160–180, 31–50 140–160, >70 130 (W3C).
- **Compounds cannot wrap** ("Eingabeverarbeitungsfunktionen", W3C); list every compound wider than its box.
- **Relocate by default**; in-place only where it fits. Pools fill fast; tail sharing breaks (MÄNNLICH vs WEIBLICH): split and relocate. Rebuild narrow fixed-length tables elsewhere and repoint every user; size buffers for the longest German string (Al-Qadim 0x12c→0x800).
- **German shortening first**: shorter synonym, verb instead of noun phrase, hyphen at a compound boundary.
- **Abbreviations** with a period: Ang., Vert., Max., Min., Anz., St. (Stufe); one per word, everywhere.
- **Breaking compounds**: soft hyphen U+00AD only if the engine shows it only at a break (many draw "-" or a box: test); else the engine's break code or a hand-placed hyphen in fixed text.
- **Hyphenation** (RW §84–§89): between compound parts (Heim-weg) and syllables; never split ck, ch, sch (Zu-cker); st may split (Wüs-te); no lone vowel (Abend, not A-bend); no misleading breaks (Ur-instinkt, not Urin-stinkt). E-Mail-Adresse may break after `-`; the hyphen is not repeated.
- **No-break spaces** in "z. B.", "50 %", "18:30 Uhr", number + unit: only if font and wrap handle U+00A0.
- **Subtitles** (NF-DE, house style): 2 × 42 characters, 17 cps (children 13); split words only at a hyphen; keep article + noun and names together; split long cues by time, not by font size.
- **Formats** (CLDR; only where the engine formats them):

| | de-DE | de-AT | de-CH |
|---|---|---|---|
| Number | 1.234,5 | 1 234,5 (MS: 1.234,5; pick one) | 1'234.5 |
| Currency | 12,50 € | € 12,50 | CHF 12.50 |
| Percent | 50 % | 50 % | 50% |
| Date | 31.12.2026; 31. Dezember 2026 | 31. Jänner 2026 | as de-DE |
| Time | 18:30; prose "18:30 Uhr" | same | same |

- Ordinals take a period (1., 2. Stufe), no second period at sentence end (RW).

## 5. Register and voice
- **Forms**: du, ihr (plural informal), Sie (formal); **Ihr/Euch/Euer** capitalized as old polite address to one person ("Habt Ihr Euch entschieden, Herr?"); **Er** to inferiors ("führe Er die Gäste herein"); Eure Majestät, Euer Gnaden (RW §65). Sie/Ihnen/Ihr capitalized, du/dein lowercase (RW §65, §66).
- **UI uses du** ("Wähle eine Klasse"), like PlayStation, Nintendo, Minecraft and German D&D (PS, NIN, MC, SRD). Sie is Microsoft's and the Steam client's house style (MS-DE, STEAM): only for a deliberately formal or software-like original. Never mix in the UI.
- **Narration** addressing the player follows the UI form (du; ihr for the party).
- **Sheet fields**: gender (or unknown), form toward the player and each companion, form used back, formality, quirks, the story point where a form changes. No dialect, archaic Ihr or slang without evidence.
- Pattern (*unverified*): fantasy NPCs Ihr to strangers, du among peers; modern settings Sie to strangers.
- **One form per speaker pair**; a switch is a plot beat and rewrites every verb, pronoun, possessive (du hast/dein/dich ↔ Sie haben/Ihr/Sie ↔ Ihr habt/Euer/Euch). English "you": du, ihr or Sie per scene; party lines usually ihr.
- **Gender**: a wrong gender changes role nouns and self-reference (Wirt/Wirtin, "ich bin Händlerin"). Characters keep their gender. Generic masculine where usage has it (Spieler, Händler); no gender star or participle nouns by default.
- **Player gender**: one string per gender ("ein wahrer Held / eine wahre Heldin", "Willkommen, Reisender / Reisende"); add a token if the engine lacks one.
- **Open relations** (cousin, friend, singular they): decide (Cousin/Cousine), record, write by hand.
- **Source registers**: thou and courtly speech → Ihr/Euch or Er; modern formal → Sie.

## 6. Runtime-assembled text
- **Gender and case pick the article**: "You found %s" → "Du hast einen Schild / eine Axt / ein Schwert gefunden"; "%s is broken" → "der Schild / die Axt / das Schwert ist zerbrochen"; der Ork, des Orks, dem Ork, den Ork.
- **Adjective endings follow the article**: ein langes / das lange / mit dem langen Schwert; "Magic %s" → magischer Ring / magische Rüstung / magisches Schwert.
- **Prepositions govern case and fuse** (im, zur, ans, vom): "in %s" → im Turm / in der Höhle / im Dorf.
- **Compounds replace "X of Y"** where usage does: Iron Sword → Eisenschwert; "Schwert des Feuers" may stay as a name. Material + noun templates need full item names.
- **Genitive -s without apostrophe**: Raistlins Stab; s/x/z names take one (Aristoteles' Schriften).
- **Plurals** (CLDR): "one" is exactly 1; 0 is plural ("0 Goldstücke"). Irregular forms (Schwerter, Äxte, Orks) need a plural column; dative plural adds -n (mit zwei Schwertern).
- Inserted nouns keep their capital; English lowercasing helpers break this. "it" → er/sie/es by the German noun. Lists: "A, B und C", no comma before und.
- **Strategy**: tags `m/f/n/pl` plus plural in item and name tables; draw-time tokens `{der}` `{den}` `{dem}` `{einen}`, endings `{-e/-en/-er/-es}`; whole-sentence keys; per-caller variants (core injection.md). "Gegenstand: %s" only when the template cannot be split.

## 7. Terms and conventions
- **Nouns capitalized**, incl. nominalized forms (das Speichern, etwas Neues). **Sentence case** for labels ("Spiel laden", not "Spiel Laden") (MS-DE).
- **Compounds** solid; English multi-word parts hyphenated throughout (Social-Media-Konto); Add-on, Check-in, Plug-in (RW §44, MS-DE).
- **Quotes**: „…“ with ‚…‘ (DUD, CLDR); »…« equally valid in books (WPQ); de-CH «…» ‹…› (CH); Netflix straight (house style).
- **Dash**: en dash with spaces; no em dash (MS-DE). **Ellipsis**: space before … for omitted words ("Mandarinen …"), none inside a word, no period after (RW §78); UI "Optionen …" (MC, STEAM); Microsoft no space (house style).
- **UI wording**: buttons infinitive or noun (Speichern, Spiel beenden, Zurück, Weiter); errors as statements ("Der Spielstand konnte nicht geladen werden.", "Fehler beim …"); no "Bitte" chains; no colon or period after headings; keys STRG, ENTF, EINGABE, UMSCHALT (MS-DE).

| English | German (notes.md) |
|---|---|
| Settings / Options / Controls | Einstellungen / Optionen / Steuerung |
| Continue | Weiter (Steam), Fortsetzen (Wesnoth) |
| Save / Load | Speichern / Laden (Spiel speichern, Spielstand laden) |
| Quit Game / Back to Game | Spiel beenden / Zurück zum Spiel |
| Singleplayer / Multiplayer | Einzelspieler / Mehrspieler |
| Achievements | Errungenschaften (Steam), Erfolge (Wesnoth) |
| Inventory / Key binds | Inventar / Tastenbelegung |
| HP / XP / Level | LP or TP / EP / Stufe |

- **D&D 5e** (SRD): Trefferpunkte, Rüstungsklasse (RK), Rettungswurf, Übungsbonus, Zauberplatz, Herausforderungsgrad, SG, EP; STR GES KON INT WEI CHA; 1W6 (more in notes.md). One edition per series. **Das Schwarze Auge**: TP is weapon damage, life is LE/LeP (WA).
- **Glossary entries carry gender and plural**; loanwords get a decided gender (die Quest, der Golem).
- **Short-word traps**: N/E/S/W → N/O/S/W; Space → Leertaste, not Weltraum; Save → Speichern, not Retten; Open → Öffnen, not Geöffnet; Back → Zurück, not Rücken; general-goods Plate → Teller, not Plattenpanzer; Scales → Waage; Divine Host → Heerschar; Bolts → Bolzen or Blitze.
- **Names**: shorten titles, keep names ("Magierin Pryss"); Drake → "Drache" is a replacement, not allowed.
- **False friends** (LH): aktuell ≠ actual, Gift ≠ gift, Handy ≠ handy, sensibel ≠ sensible; bekommen ≠ become, eventuell ≠ eventually (*unverified*). Calques: "Sinn machen" (ergibt Sinn), "in 2026" (im Jahr 2026).
- **Hotkeys**: from the German label (Beenden → B), unique per menu, preferably without umlauts; fixed keys shown "[Q] Beenden". **QWERTZ swaps Y and Z** (KBD): a scan-code game sees Z for the player's Y, so "Ja/Nein" must accept the key pressed. ä ö ü ß are direct keys, delivered by WM_CHAR; ẞ is AltGr+Shift+ß (MS-DE).
- **Typed answers**: if the compare can be hooked, accept English and German, case-insensitive, ae/oe/ue/ss for umlauts; else "der Bürgermeister (MAYOR)" plus "Antwort auf Englisch eingeben".

## 8. Review lints
```
(?<=[a-zäöüß,] )(Sie|Ihnen|Ihre?[mnrs]?)\b   formal forms mid-sentence in a du speaker
\b(du|dich|dir|dein\w*)\b                     du forms in a Sie or Ihr speaker
\b\w+en Sie\b                                 Sie imperative in a du UI
\b[A-ZÄÖÜ]\w+'s\b                             apostrophe genitive
(?<=\w )(Zum|Zur|Und|Oder|Mit|Für|Laden|Speichern|Beenden)\b   Title Case in labels
\b(der|die|das|ein|eine)\s+[a-zäöü]\w+\b     lowercase noun after article (review)
\b(Eisen|Feuer|Heil|Spiel|Level)\s+[A-ZÄÖÜ][a-zäöüß]+   split compound
\b(für|durch|gegen|ohne) dem\b|\bwegen dem\b  wrong case after preposition
\b(mit|von|aus|bei|nach|seit|zu) den \w+(?<![ns])\b   dative singular with "den"
\b(der|den|dem|des|die|das|ein|einen|einem|eine)\s+%s   fixed article before a slot
\b(fur|uber|zuruck|Schlussel|konnen|mussen|wahrend)\b   lost umlauts
\b(fuer|ueber|zurueck|Muenze|Schluessel|koennen)\b      ae/oe/ue fallback
\b(daß|muß|mußte|wußte|Fluß|Schloß|laß|Kuß)\b         pre-1996 spelling
\bgross(e[mnrs]?)?\b|\bStrasse\b              ss for ß in de-DE
ß                                             any ß in the de-CH build
„[^“\n]*"|"[^"\n]*“                           mixed quote styles
\b(the|and|you|your|with|this)\b              leftover English
\b(het|een|niet|ook)\b                        Dutch drift
\bich bin (der|ein) \w+(er|or)\b|\bals (Krieger|Händler|Magier)\b   masculine self-reference vs sheet
\bich bin (die|eine) \w+in\b                  feminine self-reference vs sheet
```
- False-friend pairs (EN source word + DE target word): actual/aktuell, eventually/eventuell, become/bekomm-, sensible/sensibel, gift/Gift. Count spellings of each term and abbreviation (EP vs XP).
- **Do not "fix"**: Strasse in de-CH, Jänner in de-AT, archaic Ihr/Euch/Er, the generic masculine, or gendered speech into neutral forms.

## 9. Drawn-text checks in tests
- **Count umlauts and ß** per string in the translation and drawn.txt (NFC; log code points in hex); any difference fails.
- **Mojibake**: `Ã¤ Ã¶ Ã¼ ÃŸ` = UTF-8 read as cp1252; `Σ ÷ ⁿ ▀` for ä ö ü ß = cp1252 read as CP437 (`õ ÷ ³ ▀` as CP850); `„ ” á` for ä ö ß = CP437/850 read as cp1252.
- **Dropped dots** (ü as u), ae/oe/ue fallbacks, ?, boxes; „ “ – … € missing from a CP437/850 font.
- **Clipped dots** on Ä Ö Ü and the top of ß: zoom at native size into one-line labels, buttons, small list rows and highlighted rows.
- **Test string** `ÄÖÜ äöüß „Test“ – … ẞ` once per font and size, incl. status and number fonts.
- **Uppercasing**: no lowercase ä or ß in caps; ß shows as SS (or ẞ).
- **Worst cases**: longest string and longest compound per box, longest names in templates.
- **Input**: type ä ö ü ß through WM_CHAR / SDL text input; press hotkeys as on QWERTZ.
- **Variant builds**: compare de-CH/de-AT too; no ß in the Swiss build.

## 10. Release checklist additions
- [ ] `LIESMICH.txt` in UTF-8 with BOM and CRLF.
- [ ] Zip entry names ASCII, or UTF-8 with the UTF-8 flag (never cp1252/850 names with the flag, or the reverse).
- [ ] VERSIONINFO 0x0407 (0x0C07 / 0x0807 for AT / CH builds).
- [ ] Every font and size has ä ö ü ß Ä Ö Ü (and „ “ – … » « ẞ if used).
- [ ] Every hotkey works on QWERTZ.
- [ ] Typed names and answers accept umlauts, or ae/oe/ue/ss work and the readme says so.
- [ ] Path test with an umlaut user name; save and profile folder names stay English.
- [ ] Readme states the variant and the address form (du/Sie); font credits and OFL.txt included.
- [ ] Bug reports: ask for the edition (German retail or English) and the keyboard layout.
