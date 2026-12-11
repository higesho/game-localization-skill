# Spanish as the target language

What changes when the target is Spanish. Spain Spanish (es-ES, castellano) and Latin American Spanish (es-419) are variants of one target, treated equally; neither is the default: choose per project (section 1). Engine lessons come from about 100 English-to-Japanese patches (titles in parentheses). Sourced facts and codes: [notes.md](notes.md).

## 1. Scope and variants
- Tags `es`, `es-ES`, `es-419` (`es-MX`, `es-AR`... for regional builds). Windows LANGID 0x0C0A es-ES, 0x080A es-MX, 0x580A es-419 (Windows 8.1+) (LCID).
- Steam: two languages, `spanish` (Web API `es`) and `latam` (`es-419`) (STEAMLANG). UE3 folders `ESN` (Spain) / `ESM` (Latin America); Infinity EE ships `es_ES` only; Minecraft `es_es`, `es_mx`, `es_ar` and more (MC). Many PC games ship one Spanish, usually Spain's.
- **Decide es-ES, es-419 or both before translating.** A text mixing vosotros and ustedes, or ordenador and computadora, reads as an error. State the variant in the readme.
- **es-419** is normally the neutral variety of Latin American dubbing: Mexican-based, tú and ustedes, no strong regionalisms (WP-NEU, NF-ES). "Neutral" here is regional vocabulary, not gender-neutral language. A Rioplatense voseo build (like Minecraft `es_ar`) is a separate choice.
- **Both from one source:** glossary columns `en | es_es | es_419 | note`, a style sheet and output folder per variant (`out_es/`, `out_419/`). Adapt with a stronger model and the section 7 table, never by word substitution alone (vosotros → ustedes changes verbs, clitics os → los/les/se, possessives vuestro → su); then a postfix pass that also changes the article (el ordenador → la computadora). `fixes.json` values: a string or `{"es": ..., "419": ...}`. Two packages or a switch.
- Work folder `_es\`; test prefix `<ABBR>ES_TEST`.
- Readme `LEEME.txt` (ASCII name, not LÉAME), UTF-8 with BOM, CRLF.
- Non-ASCII path test: Documents shows as `Documentos`; user names with accents and ñ (`Núñez`).

## 2. Encoding and character set
- **Letters** (one orthography for all variants, RAE/ASALE 2010): á é í ó ú ü ñ and capitals Á É Í Ó Ú Ü Ñ: 14 glyphs beyond ASCII. Capitals keep their accents (ÁRBOL, ÑANDÚ). ü appears in güe/güi (pingüino).
- **¿ and ¡ are required** on every question and exclamation, and may open mid-sentence ("Si sales ahora, ¿quieres guardar?").
- **Symbols:** ª º (1.º, 1.ª, n.º; º U+00BA, not °), quotation marks (section 7), raya — for dialogue and asides, … (or three dots), € for es-ES. Straight ASCII quotes and hyphens are acceptable fallbacks; decide once.

| Code page | Missing Spanish characters (CP) |
|---|---|
| CP437 | Á Í Ó Ú only (positions of the rest in notes.md) |
| CP850 | none (Á B5, Í D6, Ó E0, Ú E9, the rest at CP437 positions); CP858 adds € at D5 |
| cp1252 | none (¿ BF, ¡ A1, ñ F1, Ñ D1); € “ ” — … at 80 93 94 97 85 |
| ISO-8859-1 | letters all present; no € “ ” — … |
| Mac Roman | none |

- **Unicode engines:** as is; only atlas glyphs may be missing.
- **cp1252 / Latin-1 games:** every letter and ¿ ¡ fit; check which of the two the code uses before using € “ ” — ….
- **DOS bitmap fonts:** keep CP437 and add Á Í Ó Ú in free slots, or use CP850. A custom mapping needs only 14 letters plus ¿ ¡; prefer cp1252 or CP437 codes.
- **Code page instead of CP_ACP:** pass 1252 (or 28591) explicitly (Divine Divinity, ToEE); CP_ACP works on Spanish Windows and breaks on other locales or with the UTF-8 beta option.
- **Traps:**
  - C-locale toupper leaves accents lowercase ("ESPADA MáGICA", "ARAñA"); `sub 0x20` works for Latin-1 (ñ F1 → Ñ D1) but garbles CP437 and custom codes.
  - Code that capitalizes after `.?!` or splits sentences there does not know ¿ ¡; it may capitalize the ¿ or treat ¡ as a letter. Code treating bytes ≥ 0x80 as word characters glues ¿ to the previous word.
  - strcmp sorts Á Ñ after Z (Spanish: ñ after n); byte limits count accents, ñ, ¿ ¡ as 2 in UTF-8; one-byte initials collide (Clérigo/Caballero → "C").
  - Keyboards: Spanish (0000040A) and Latin American (0000080A) layouts have an Ñ key and accent dead keys (KBD). Scancode or WM_KEYDOWN games never see á; read WM_CHAR, or keep entry ASCII-only and say so (Nuñez → Nunez).

## 3. Fonts and glyphs
- **High resolution and images:** Noto Sans / Serif, Source Sans 3, PT Sans / Serif, Fira Sans (all cover Latin-1).
- **Small pixel sizes:** hand-draw the extra glyphs in the game's style; many free pixel fonts are ASCII-only; GNU Unifont covers 8x16.
- **Compose when slots are scarce:** base letter plus acute, tilde or diaeresis at a per-letter offset. At small sizes make ñ's tilde clearly different from an acute. ¿ ¡ are ? ! rotated 180° with the dot moved above.
- **Accented capitals need headroom.** In order of preference:
  1. Shorten all capitals by one pixel so marks fit.
  2. Squeeze the mark to one pixel high, or let it touch the letter.
  3. Raise the line height and fix everything positioned from it (EoB1).
  4. Last resort: no accents on capitals in ALL-CAPS UI only, never on Ñ (ANO for AÑO changes the meaning), never in running text; document it in the readme and glossary.
- **¿ and ¡ descend** below the baseline in many fonts; the cell needs a descender row. After any metric change check ¿ ¡ and ñ's tilde (HoMM6).

## 4. Layout
- **Length:** running text commonly 20-30% longer than English (unverified; measure); short labels far more: up to 200-300% of the English length for ≤10 characters, 130% over 70 (IBM figures via W3C). Relocation is the normal path (core injection.md); tail-shared strings rarely survive (MASCULINO / FEMENINO).
- **Wrap:** space-based wrapping works; no inserted break spaces.
- **Keep the marks attached:** never end a line with ¿ or ¡, never start one with a closing ? !; if the wrap breaks at any non-letter byte, glue ¿ ¡ to the following word.
- **Raya dialogue** ("—Vete —dijo él—.") never breaks between the raya and its word.
- **Hyphenation:** prefer shorter wording; if hyphenating, only between syllables.
- **Non-breaking spaces** ("50 %" in es-ES, "1.º piso") are optional, only if font and wrap handle U+00A0.
- **Abbreviations** keep accents: Niv. or Nv., Máx., Mín., Cant.; house choices Atq., Def. Hit points PV (many games) or PG (official D&D); experience PX; magic points PM. One per word in the glossary.
- **Subtitles:** ≤2 lines of 42 characters, one line when possible, pyramid shape; 17 cps adults, 13 children; never split article/noun, noun/adjective, first name/surname, verb/auxiliary, verb/clitic or negation. Dual speakers, numbers, italics: notes.md (NF-ES).
- **Numbers, dates** (only where the engine formats them; CLDR unless noted):

| Item | es-ES | es-MX / es-419 | es-AR, es-CO |
|---|---|---|---|
| Number | 1234,5 / 12.345,5 | 1,234.5 | 1.234,5 |
| Currency | 1234,56 € | $1,234.56 | $ 1.234,56 |
| Percent | 50 % (no-break space) | 50% | 50% |
| Time | 18:30 | 6:30 p. m. | 18:30 (AR), 6:30 p. m. (CO) |

- The RAE/ASALE norm admits only a thin space for thousands (DPD); real usage and CLDR use the dot in Spain. Pick one per title.
- **Dates** D/M/Y everywhere; long form "5 de diciembre de 2026"; month and weekday names lowercase.
- **Ordinals:** 1.º, 2.ª, 1.er, 3.er (DPD). 1ro, 2do are common in Latin American informal writing but not advised by the RAE.

## 5. Register and voice
- **Forms:** tú; usted (formal, 3rd-person verb); vosotros (Spain's informal plural); ustedes (formal plural in Spain, every plural in the Americas, Canarias and western Andalucía); vos (Rioplatense and parts of Central America, informal singular); reverential vos (archaic: "vos sois", os, vuestro); vuestra merced; Vuestra Majestad (DPD).
- **Character sheet fields:** gender (or "unknown"), address toward the player (tú / usted / vos / vuestra merced; vosotros or ustedes for the party), own formality, quirks. No gendered self-agreement, coarse slang, voseo or archaic vos without evidence.
- **An NPC addresses the player the same way in every line** unless the story changes it (tú tienes / tu / te ↔ usted tiene / su / lo, le, se). "su" is ambiguous: use de él / de ella / de usted when it matters.
- **UI and system text:** games and platforms in Spain and Latin America address the player with tú ("Puedes guardar…", "Pulsa Intro") (STEAM, PS, MC). Microsoft products that use usted (MS-NEU) are house style; do not copy them into a game.
- **Archaic speech:** vos + 2nd-person plural verb, os, vuestro, adjectives agreeing with the real person ("Vos, señora, sois generosa") (DPD); never mixed with "tú eres" in one speaker.
- **Rioplatense builds:** voseo in the present and imperative (tenés, podés, mirá), tú-forms in most other tenses; te and tu stay (DPD, MC).
- **Leísmo:** le for a male person as direct object is accepted, mostly in Spain ("A tu marido no le he visto"); not for things; no laísmo or loísmo (DPD). MS-ES "Le ayudarás", MS-MX "Lo ayudarás". Fix one per variant.
- **Gender:** characters keep the gender the original gives them; player-gender lines get one string per gender (cansado/cansada, bienvenido/bienvenida, "¿Estás seguro/segura?"); add a gender token in the patch if the engine has none. A mixed party takes the generic masculine ("Bienvenidos"), the unmarked form (RAE-AD); no doubling, @, x, -e endings or "alumnado"-style rewording by default (MS-ES house policy). Where English leaves gender open (cousin, friend), decide (primo/prima) and record it.

## 6. Runtime-assembled text
- **Agreement:** "%s está roto" fails for a feminine item (la espada está rota); el/la/los/las/un/una, adjectives and participles follow the inserted noun.
- **el before stressed a-/ha-:** el hacha, el arma, el águila, un alma, but las hachas, esta arma, la afilada hacha; adjectives stay feminine (el hacha oxidada) (DPD). Tag these nouns `f-el`; do not derive the article from gender alone.
- **Contractions:** a + el = al, de + el = del, only with masculine singular el: "Vas a %s" → al castillo / a la torre. None when El is part of a name (de El Cairo) (DPD).
- **y → e** before /i/ (Fuerza e Inteligencia; not before a diphthong: madera y hierro); **o → u** before /o/ (7 u 8) (DPD). Resolve at draw time from the next word, or rephrase.
- **Plurals (CLDR):** "one" is exactly 1 ("0 monedas", "1,5 monedas"); "many" for exact millions ("1 millón de monedas"). Noun plurals: poción/pociones (accent drops), luz/luces. Singular/plural keys or "Monedas: %d".
- **Ordinal apocope:** el primer nivel (1.er), el tercer piso; la primera puerta (CLDR ordinal "one" for 1 and 3).
- **Word order:** Long Sword → Espada larga; Sword of Fire → Espada de fuego; Raistlin's Staff → Bastón de Raistlin. Spanish capitalizes only the first word of titles and item names.
- **"it"** → él/ella by the Spanish noun, or a null subject ("está rota").
- **Lists:** "A, B y C" (e before /i/), only when every item is translated.
- **Strategy:** tags `m/f/mp/fp` plus `f-el` on item and name tables, variables `{el}` `{del}` `{al}` `{un}` `{-o/-a}` resolved at draw time, whole-sentence keys; never rephrase to dodge agreement.

## 7. Terms and conventions
| Concept | es-ES | es-419 (neutral) |
|---|---|---|
| plural you (informal) | vosotros tenéis, os, vuestro | ustedes tienen, los/les/se, su |
| imperative plural | ¡Id!, ¡Venid!, ¡Atacad! | ¡Vayan!, ¡Vengan!, ¡Ataquen! |
| computer | ordenador, el PC | computadora (MX), computador (CL, CO), equipo, la PC (MX) |
| mouse / controller | ratón / mando | mouse / control |
| settings | Ajustes (PS), Parámetros (Steam) | Configuración (PS), Configuraciones (Steam) |
| upload | cargar | subir (Steam), cargar (PS) |
| video / item | vídeo / objeto | video / ítem (MX), objeto |
| take, grab | coger | tomar, agarrar (coger is vulgar in much of the region: DLE) |
| speech: OK / car / phone / juice | vale / coche / móvil / zumo | está bien / carro, auto / celular / jugo (unverified) |

Same in both: Logros, Opciones, Guardar partida, Eliminar, Inventario, Contraseña (sources in notes.md).
- **UI forms:** infinitive buttons (Abrir, Guardar); tú-imperative instructions ("Elige una clase"); gerund progress ("Cargando…"); errors without please or sorry, short sentences ("Disco lleno. No se puede guardar el archivo.") (MS-ES, MS-MX); sentence-case labels; nationalities, languages, months, weekdays lowercase.
- **Quotes:** “ ” then ‘ ’ (CLDR, most screen text); « » first in normative print (MS-ES); NF-ES " ". Choose once per title.
- **Orthography:** solo and the demonstratives (este, ese) without accent (RAE-AD); guion, ion, truhan without accent (DPD). Record the choice if a series used sólo.
- **D&D 5e** (Spain Spanish; full list in notes.md): Puntos de golpe (PG), Clase de Armadura (CA), Tirada de salvación, FUE DES CON INT SAB CAR, Mediano, Explorador, Brujo, Hechicero (DND). Two official vocabularies (acción adicional / valor de desafío vs acción de bonificación / índice de desafío): pick one per series, never mix.
- **Usage over recommendation:** game texts say "Equipar" and "equipar la espada"; keep the standard "equipar a alguien con algo" in narrative prose (FUNDEU).
- **False friends** (UPR): actual, asistir, realizar (realize = darse cuenta), embarazada (embarrassed = avergonzado), casualidad, colegio, envolver, fábrica.
- **Calques:** English Title Case; overused ser-passive ("fue asesinado por" where "lo mató" is natural); possessives where Spanish uses the article ("levanta la mano"); a subject pronoun on every verb.
- **Short-word traps:** compass N/S/E/O (O = Oeste); Space key vs espacio; Save → Guardar (Salvar = rescue); Open → Abrir, not Abierto (shop sign); "OK" → "Normal".
- **Hotkeys:** from the translated label (Salir → S, Opciones → O), unique per menu, never Ñ or accented letters; hard-coded keys shown as "[Q] Salir".
- **Typed answers:** if the compare can be hooked, accept English and Spanish, case-, accent- and ñ/n-insensitive; otherwise show the keyword, "el alcalde (MAYOR)", and "escribe la respuesta en inglés".

## 8. Review lints
```
¿[^?]*$|^[^¿]*\?|¡[^!]*$|^[^¡]*!                          unpaired ¿ ? or ¡ ! (QPAIR; run per sentence)
\b(vosotr[oa]s|vuestr[oa]s?|ordenador(es)?|coger|cog[ei]\w*|zumo|coche|vídeo)\b   es-ES words in es-419
\bos\b|\b\w+(áis|éis)\b|^(Id|\w+[aei]d)\b                    vosotros forms in es-419 (review: país, Usted, Verdad)
\b(ratón|mando|vale|móvil)\b                                 es-ES in es-419 (review: animal, UI, speech)
\b(computador(a)?|celular|carro|jugo|agarr\w+)\b|\bvideo\b  es-419 words in es-ES (video if the sheet chose vídeo)
\b(vos|tenés|podés|querés|sabés|sos|mirá|vení|decí)\b        voseo in a tú build (the reverse in a Rioplatense build)
\b(não|você|também|muito|obrigad[oa]|perché|molto|anche)\b|\w+ções?\b|\be\s+[^iIhH]   Portuguese/Italian drift
\bla\s+(agua|arma|alma|hacha|águila|aula|área|hambre)\b      should be el
\b(este|ese|aquel)\s+(agua|arma|hacha|alma)\b               should be esta/esa/aquella
\ba el\b|\bde el\b                                           al/del (unless El is part of a name)
\by\s+(i|hi)[^aeoué]|\bo\s+h?o                               y → e, o → u
\b(tambien|despues|aqui|accion|numero|pequeno|espanol|senor|ano)\b|\w+(cion|sion)\b   missing accents or ñ (ano: read every hit)
\b(sólo|éste|ésta|ése|ésa|guión|1º|1ro|2do)\b                orthography against the style sheet
(al|del|el|la) %s|%s (está|es|fue) \w+[oa]s?\b              agreement around a slot
\b(cansad|segur|list|nuev|encantad)[oa]\b                    self-agreement: check the speaker's gender
```
Also: tú and usted in one speaker's lines; usted in a tú style sheet; a false-friend pair in one unit (actually/actualmente, embarrassed/embarazad-...); one term abbreviated two ways (FUE vs FUER); reviewer "corrections" that switch variant (ordenador → computadora) or replace the generic masculine with doubling or neutral wording.

## 9. Drawn-text checks in tests
- **Lost or garbled characters:** compare NFC-normalized text character by character; any difference in the count of accented letters, ñ, ¿ and ¡ per string between translation and drawn.txt fails. Look for a dropped mark ("año" drawn as "ano"), a missing ¿ ¡ (filtered as unknown or swallowed as a control code), a replacement glyph (?, box, blank), letters the code page lacks (CP437: Á Í Ó Ú).
- **Mojibake:** `Ã¡ Ã© Ã± Â¿` (UTF-8 read as cp1252); box-drawing characters where accents belong (cp1252 read as CP437/850).
- **Clipped marks:** zoom into the top and bottom rows of the cell for Á É Í Ó Ú Ñ Ü and ¿ ¡ below the baseline, in single-line labels, buttons, tight list rows and highlighted rows.
- **Glyph test string** in every font and size: `ÁÉÍÓÚÜÑ áéíóúüñ ¿¡ ªº «»`.
- **Uppercasing:** all-caps headings and names keep accented capitals and Ñ.
- **Wrap:** no line ends with ¿ or ¡; raya stays with its word.
- **Typed input** with accents and ñ through WM_CHAR / SDL text input: accepted, stored, drawn.
- **Both variants** if both ship.

## 10. Release checklist additions
- [ ] Every font and size, small fonts included, passes the section 9 checks (letters, capitals, ¿ ¡, ª º « » if used).
- [ ] Typed input accepts accents and ñ, or the patch accepts unaccented spellings and the readme says so.
- [ ] Hotkeys from translated labels, unique per menu, no Ñ or accented key letters.
- [ ] Readme `LEEME.txt` (ASCII name) in UTF-8 with BOM, CRLF; states es-ES, es-419 or both (and how to choose). Accented names inside the zip only as UTF-8 with the UTF-8 flag, never cp1252/cp850 names with it.
- [ ] VERSIONINFO 0x0C0A, 0x080A or 0x580A.
- [ ] Non-ASCII path test with `Documentos` and a user name with ñ; save-folder names stay English (BG2EE).
- [ ] Font credits and OFL.txt included.
