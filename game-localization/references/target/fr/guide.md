# French as the target language

What changes when the target is French. Default fr-FR, written so Belgian and Swiss players read it naturally; fr-CA (Québec) is a separate build on request. Engine cases in parentheses come from the Japanese patches; French facts carry a source code from [notes.md](notes.md).

## 1. Scope and variants
- LANGIDs (VERSIONINFO): fr-FR 0x040C (default), fr-BE 0x080C, fr-CA 0x0C0C, fr-CH 0x100C, fr-LU 0x140C (KB). Steam API `french`; UE3 `FRA` (`-LANGUAGE=FRA`); Infinity EE `lang/fr_FR`.
- **fr-FR by default.** Québec players read fr-FR games daily but notice France-only slang; make fr-CA only on request. Belgium and Switzerland share the written standard (septante/nonante only in written-out numbers).
- **Both variants**: glossary columns `en | fr | fr_ca | note`, a style sheet per variant, `out_fr/` `out_ca/`, `postfix_fr.tsv` / `postfix_ca.tsv`, a typography pass per variant; `fixes.json` value a string or `{"fr": ..., "ca": ...}`. Never mix variants in one build; review the adaptation diff.

| | fr-FR | fr-CA |
|---|---|---|
| space before ; ! ? | yes (no-break) | none (OQLF, MS-CA, MC) |
| space before : and inside « » | yes | yes |
| e-mail / weekend | e-mail, mail; week-end | courriel; fin de semaine (OQLF) |
| Minecraft wording | objet, jeter | item, dropper (MC) |

- Québec game text tolerates gamer anglicisms the OQLF discourages (MC); follow the game's register, not the agency list.
- **Spelling**: traditional or 1990 rectified (ognon, évènement, paraitre), both correct (AF, OQLF); choose per title and record it.
- Work folder `_fr\`; readme `LISEZMOI.txt`. Path test: user names like Hélène or François; Explorer shows "Documents" ("Mes documents" on XP).
- **Leftover support**: search the exe for `fr_FR`, `fr_CA`, `FRA`, `FRE`, 0x40C. Many 1990s–2000s games shipped a French edition; use it for terms, never copy its text.

## 2. Encoding and character set
- **Letters**: é è ê ë à â î ï ô û ù ü ÿ ç œ æ and capitals: 32 beyond ASCII. ÿ/Ÿ and æ/Æ are rare; **œ is not optional** (cœur, sœur, œuvre).
- **Capitals keep accents**, diaeresis and cedilla, À and all-caps included; only acronyms go without (OTAN) (AF, OQLF, NF-FR). "ETE" for ÉTÉ is a spelling error.
- **Punctuation**: « » with no-break spaces; apostrophe ’ or ' (one per title; it is in every elision); — or – for dialogue; …; °; €; U+00A0 and, for fr-FR print style, U+202F.

| Code page (CP) | Lacks |
|---|---|
| cp1252 | nothing (Œ 8C, œ 9C, Ÿ 9F) |
| ISO-8859-1 | œ Œ Ÿ, “ ” — …, € |
| ISO-8859-15 | “ ” — …; Œ œ Ÿ at BC BD BE, where Latin-1 fonts hold ¼ ½ ¾ |
| CP437 | À Â È Ê Ë Î Ï Ô Ù Û Ÿ œ Œ (has É Ç Ü Æ « ») |
| CP850 | œ Œ Ÿ |
| CP863 (DOS Canada) | œ Œ æ Æ ÿ Ÿ (À 8E, É 90, È 91, Ê 92, Ç 80) |

- U+202F is in no legacy code page; U+00A0 only in cp1252, 8859-1/-15 and Mac Roman (CP).
- **Scheme**: Unicode engines as-is (œ and U+202F are the usual atlas misses). Windows ANSI: cp1252, passing 1252 instead of CP_ACP (Divine Divinity, ToEE); check whether the code really uses Latin-1 or 8859-15. DOS: no code page has œ, so give œ/Œ their own slots; "oe" only if there is no room, documented. Many DOS games dropped accents on capitals; a patch should not. Custom maps: prefer cp1252 codes; if slots are scarce assign é à è ç ê ù â î ô first and compose the rest (MM2, Stronghold).
- **Case mapping**: `sub 0x20` works for most cp1252 letters (é E9 → É C9) but not œ 9C → Œ 8C or ÿ FF → Ÿ 9F; the C locale gives "éPéE".
- **Apostrophe as delimiter**: formats quoting with `'` (scripts, CSV/INI, SQL-like) break on l'épée; escape it or use ’.
- **Byte limits**: accents 1 byte in cp1252/CP850, 2 in UTF-8; no-break spaces 1 or 2–3. Initials collide (Guerrier/Gardien).

## 3. Fonts and glyphs
- **High resolution**: Noto Sans/Serif, Source Sans 3, PT Sans/Serif, Fira Sans (OFL) cover the set; check œ, Ÿ and U+202F in any other font.
- **Pixel sizes**: draw glyphs by hand in the game's style; many pixel fonts are ASCII or Latin-1 only (no œ). GNU Unifont covers 8x16.
- **Composition**: base letter plus ´ ` ^ ¨ ¸ at a per-letter offset; œ and æ need real glyphs, wider than o.
- **Accented capitals need headroom**: É È Ê À Ô clip in 8 px cells, Ï needs two dots, Ç a descender row. In order: shorten all capitals by a pixel; one-pixel or touching marks; raise the line height; last resort, ALL-CAPS UI only, drop marks on capitals (French norms forbid it: document it).
- **Spaces**: U+00A0 gets a space's advance, U+202F about half; add both to atlases if used. Watch the cedilla when ascent/descent change (HoMM6).

## 4. Layout
- **Length**: running text +15–25% (about 20%), short titles far more (EXP); IBM +100–200% up to 10 characters. Articles lengthen labels ("Map" → "Carte du monde").
- **Relocate by default**. Tail sharing breaks (MALE sits inside FEMALE; MASCULIN not inside FÉMININ). Size buffers for the longest French string.
- **Abbreviations**: Niv., Max., Qté, Att., Déf., PV, PM, PX/XP, FOR DEX CON INT SAG CHA. Cut inside the word → period (Niv.); ending with the last letter → none (Mme, Qté); accents kept (OQLF).
- **Spaces before punctuation**: an ordinary space before `: ; ! ?` or inside `« »` lets the wrap push `!` or `»` to the next line. Use U+00A0 (or U+202F) as glue; if font or wrap cannot, map it to the engine's glue code or a private code drawn as a space.

| | France | Québec | Switzerland |
|---|---|---|---|
| before ; ! ? | U+202F (print, WP); U+00A0 common | none (OQLF) | as France |
| before : / inside « » | U+00A0 | U+00A0 | as France (‹ › inner) |
| before % and currency | 50 %, 5 000 € | 50 %, 37,83 $ | 50% (CLDR) |

- **Typography by script** (typo.py) after merge: the model writes plain spaces; one script inserts no-break spaces, apostrophes and … per variant.
- **Breaks**: after a hyphen is fine (arc-en-ciel); never after an apostrophe (l’|épée); keep 5 000 €, 18 h 30 and "M." + name together.
- **Subtitles** (NF-FR, NF-CA, house style): 2 × 42 characters, 17 cps (children 13); "- " per speaker; never split article or adjective from noun, first from last name, subject pronoun, auxiliary or negation from the verb (NF-GEN).
- **Formats** (CLDR; only where the engine formats them):

| | fr-FR | fr-CA | fr-BE | fr-CH |
|---|---|---|---|---|
| Number | 1 234,5 (U+202F) | 1 234,5 (U+00A0) | 1 234,5 | 1'234,5 (CLDR 49) |
| Currency | 1 234,56 € | 1 234,56 $ | 1 234,56 € | 1 234.56 CHF |
| Date | 31/12/2026 | 2026-12-31 | 31/12/26 | 31.12.26 |
| Time | 18:30; prose 18 h 30 | 18 h 30 | 18:30 | 18:30 |

- A missing space glyph is worse than an ordinary space. Long date "31 décembre 2026", months lowercase.
- **Ordinals**: 1er, 1re, 2e; 1ers, 2es; never "2ème", "2nde", "2nd" (AF, OQLF).

## 5. Register and voice
- **Forms**: tu (close, children, comrades, insults), vous (polite singular, every plural), Votre Majesté / Sire for royalty, "on" for "we" in speech.
- **UI and narration use vous** ("Appuyez sur une touche", "Vous voyez une porte."), like Steam, PlayStation, Nintendo, Minecraft and official D&D (STEAM, PS, NIN, MC, SRD). UI agreement with the player is masculine by convention ("Vous êtes connecté") unless the game knows the gender (mort / morte; Minecraft's "mort(e)" is an engine limit).
- **Dialogue per relationship**: companions and peers usually tutoient; servants, shopkeepers and strangers vouvoient the hero; kings and gods may tutoyer subjects. Not every NPC vouvoie or tutoie by default.
- **Sheet fields**: gender (or unknown), tu/vous toward the player and each companion, the story point where it changes, formality, quirks. No gendered agreement, slang or archaic speech (Messire, inversions, passé simple) without evidence.
- **One form per speaker pair**; a switch to tu is a story beat (FNAC). It rewrites every verb, possessive, pronoun and imperative: tu as / ton / te / prends ↔ vous avez / votre / vous / prenez. A plural vous must not be taken for polite singular.
- **Gender**: a wrong gender changes every self-referring adjective and participle (fatigué/fatiguée, je suis allé/allée). Characters keep their gender; no doublets, point médian or iel by default.
- **Player gender**: one string per gender (prêt/prête, le bienvenu / la bienvenue, ami/amie); add a token if the engine lacks one.
- **Open relations** (cousin, friend, singular they): decide (cousin/cousine), record, write by hand.

## 6. Runtime-assembled text
- **Elision**: "le %s" fails for épée (l'épée), "de %s" for Arnaud (d'Arnaud), "que %s" for Elsa. Mandatory for le, la, je, me, te, se, ce, de, ne, que, jusque before a vowel or mute h; si only in s'il/s'ils; none before aspirated h (le héros, la hache), huit, onze, oui or digits; ma/ta/sa → mon/ton/son before a vowel (OQLF).
- **Contractions**: du, des, au, aux ("au château / à la tour / à l'auberge / aux mines"); Le Caire → au Caire.
- **Agreement**: "%s est cassé" fails for l'épée (cassée); articles, adjectives and participles follow the noun.
- **Plurals** (CLDR): 0 and 1 are singular ("0 pièce d'or"); exact millions take "de". Without plural keys: "Pièces d'or : %d". ICU: `select` outermost, `plural` inside, a full sentence per branch (ICU).
- **Word order**: Long Sword → Épée longue; Fire Sword → Épée de feu; Raistlin's Staff → Bâton de Raistlin. French uses the article where English repeats "your".
- "it" → il/elle by the French noun. Lists: "A, B et C".
- **Strategy**: tags `m/f/mp/fp` plus `v` (vowel or mute h) in item and name tables; draw-time tokens `{le}` `{du}` `{au}` `{un}` `{-e}`; whole-sentence keys; per-caller variants (core injection.md). Write the natural sentence.

## 7. Terms and conventions
- **Capitalization**: only the first word and proper nouns ("Nouvelle partie", "Le Seigneur des anneaux"); months, weekdays, languages lowercase. "les Elfes" as a people is a style choice; record it.
- **Quotes**: « » with no-break spaces; inner “ ” or « » (CLDR fr; fr-CA ” “; fr-CH ‹ ›). Netflix France uses " " (house style). Semicolons and em dashes are normal French; Microsoft's ban is house style.
- **Abbreviations**: M., Mme, Mlle, Dr, no (after a noun), not "Mr" or "No."; abbreviated titles only about someone, not to them (OQLF).
- **UI wording**: buttons infinitive or noun (Sauvegarder, Charger une partie, Quitter); instructions in the vous imperative; errors "Impossible de…", "… introuvable." (MS-FR, common in games).

| English | French (notes.md) |
|---|---|
| Settings / Options / Controls | Paramètres / Options / Contrôles |
| Save Game / Load Game | Sauvegarder la partie / Charger une partie |
| Continue / Quit Game / Delete | Continuer / Quitter la partie / Supprimer |
| Controller | Manette (Steam: Contrôleur) |
| Achievements | Succès (Steam), Trophées (PS) |
| Inventory / Key bindings | Inventaire / Assignation des touches |
| HP / XP | PV / XP (D&D: PX) |

- **D&D 5e** (SRD): points de vie, Classe d'armure (CA), jet de sauvegarde, bonus de maîtrise, sort mineur, Facteur de puissance (FP), DD, PX; Halfelin, Roublard, Occultiste; 2024 rules: espèce. AD&D-era games keep TAC0. One edition per series. Official State terms (CULT) are recommendations; use them where players do.
- **Glossary entries carry gender and elision class** (la hache; l'épée; le héros).
- **Short-word traps**: N/E/S/W → N/E/S/O; Space → Espace (key), not outer space; Save → Sauvegarder, not Sauver; Open → Ouvrir, not Ouvert; general-goods Plate → assiette, not armure de plates; Scales → balance; Divine Host → armée céleste; Bolts → carreaux or éclairs.
- **Names**: shorten titles, keep names ("Mage Pryss"); Drake → "Dragon" is a replacement, not allowed.
- **False friends** (*unverified*): actuellement, éventuellement, réaliser ("notice" = se rendre compte), librairie, définitivement, caractère (personnage). Calques: "faire du sens", "prendre une marche", "être supposé de".
- **Hotkeys**: from the French label (Quitter → Q), unique per menu, no accented letters; fixed keys shown "[Q] Quitter". **AZERTY** swaps A/Q and Z/W: scan-code WASD sits on ZQSD, so printed key names must name the key pressed; digits need Shift (KB, WP). Québec uses Canadian French QWERTY, Switzerland Swiss French QWERTZ.
- **Typed answers**: accept the unaccented spelling too where the compare can be hooked.

## 8. Review lints
```
\S[!?;:](?!\d)                        fr-FR: missing space (skip URLs, 18:30, tokens)
 [!?;:»]|« \S                         ordinary space where a no-break space belongs (fr-FR)
[   ][!?;]                  fr-CA: any space before ! ? ;
\.\.\.                                three dots (use …)
\d+(ème|eme|ième|nde?|st|th)\b|1ère   wrong ordinals
\bMr\b|\bNo\.                         use M., no
\b(le|la|de|que|ne|je|me|te|se|ce)\s+[aeiouyéèêàâîôûœh]\w*   missing elision (review: le héros)
\bsi\s+ils?\b|\b(de|à)\s+les?\b       si il, de le, à les
\b[A-ZÉ][a-zé]+ [A-ZÉ][a-zé]+\b       Title Case (allowlist names)
(?<=\w )(Lundi|Janvier|Anglais|Français)\b   capitalized weekday, month, language
\b(ETE|Etat|Ecran|Epee)\b|^A\s        unaccented capitals
\b(coeur|soeur|oeil|oeuvre)\b         oe for œ
\b(etre|deja|tres|apres)\b            lost accents
\b(tu|ton|ta|tes|te)\b|-toi\b         tu forms in a vous speaker or in UI
\b(vous|votre|vos)\b                  vous forms in a tu speaker
\bje suis (prêt|désolé|allé|fatigué)\b   masculine self-agreement vs sheet
\b(le|la|du|au|un|une)\s+%s           fixed article before a slot
\b(clavard\w*|magasiner|cellulaire|présentement)\b   Québec usage in fr-FR
\b(week-end|mail|portable)\b          France usage in fr-CA
\b(ognon|nénufar|paraitre|entrainer)\b   rectified spelling (reverse list if 1990 chosen)
'.*’|’.*'                             mixed apostrophes
\b(the|and|you|your|with)\b           leftover English
```
- False-friend pairs (EN + FR in one unit): actually/actuellement, eventually/éventuellement, realize/réalis-, library/librairie, definitely/définitivement, character/caractère.
- Many unaccented capitals or "oe" hits mean an ASCII step in the pipeline: fix the encoding, not the lines.
- **Do not "fix"**: no space before ! in fr-CA, fin de semaine in fr-CA, week-end in fr-FR, either standard spelling (évènement / événement), le héros.

## 9. Drawn-text checks in tests
- **Count accented letters** per string in the translation and drawn.txt (NFC); any difference fails.
- **Mojibake**: `Ã© Ã¨ Ã§ Ã  Å“` = UTF-8 read as cp1252; box-drawing characters where accents belong = cp1252 read as CP437/850.
- **Dropped marks** (é as e, œ as oe or a box); capitals missing from the code page (CP437 lacks À È Ê Ô…; CP850 and Latin-1 lack œ Œ Ÿ).
- **Clipped marks**: É È Ê À Ô Î Ï above the cap height, the Ç cedilla below the baseline; zoom at native size into labels, buttons and highlighted rows.
- **Test string** `ÀÂÆÇÉÈÊËÎÏÔŒÙÛÜŸ àâæçéèêëîïôœùûüÿ « » ’` once per font and size.
- **No-break spaces**: a box or gap means a missing U+00A0/U+202F glyph; a line starting with `!` `?` `:` `;` `»` means the wrap broke at an ordinary space.
- **Uppercasing**: no lowercase é in caps. **Input**: type accents through WM_CHAR / SDL text input; press hotkeys as on AZERTY. Compare each variant build.

## 10. Release checklist additions
- [ ] `LISEZMOI.txt` in UTF-8 with BOM and CRLF; zip entry names ASCII, or UTF-8 with the UTF-8 flag.
- [ ] VERSIONINFO 0x040C (0x0C0C for a fr-CA build).
- [ ] Every font and size has all 32 letters, « » ’ … and the no-break spaces used.
- [ ] No line starts with `!` `?` `:` `;` `»`; no box where a no-break space belongs.
- [ ] Every hotkey works on AZERTY; printed key names match the keys pressed.
- [ ] Typed names and answers accept accents, or the unaccented spelling works and the readme says so.
- [ ] Path test with an accented user name; save and profile folder names stay English.
- [ ] Readme states the variant (fr-FR, fr-CA or both) and the spelling (traditional or 1990); font credits and OFL.txt.
