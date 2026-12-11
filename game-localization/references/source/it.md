# Italian as the source language

Notes for translating a game **from Italian** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Encodings to try, by era**
  - Windows games: **cp1252** (à E0, è E8, é E9, ì EC, ò F2, ù F9, È C8) (CP). Italian Windows reports ANSI 1252, OEM 850 (LCID).
  - DOS games: **CP850** (the default for Italy, with 437 as the alternative) (DOS) or CP437. Lowercase letters share bytes in both (à 85, è 8A, é 82, ì 8D, ò 95, ù 97); only capitals differ (CP850 È D4, À B7; CP437 has none) (CP). Custom game fonts may use any layout; check the font table.
  - Modern engines: UTF-8 (à = C3 A0, è = C3 A8, é = C3 A9, È = C3 88) or UTF-16LE (E0 00, E8 00).
- **Byte patterns** (search for these to locate string tables):

| Word | cp1252 | CP850 | UTF-8 | UTF-16LE |
|---|---|---|---|---|
| Città | 43 69 74 74 E0 | 43 69 74 74 85 | 43 69 74 74 C3 A0 | 43 00 69 00 74 00 74 00 E0 00 |
| perché | 70 65 72 63 68 E9 | 70 65 72 63 68 82 | 70 65 72 63 68 C3 A9 | ... 68 00 E9 00 |
| Difficoltà | ... 74 E0 | ... 74 85 | ... 74 C3 A0 | ... 74 00 E0 00 |

  ASCII words like "Salva", "Carica", "Opzioni", "Esci", "Nuova partita" find most UI tables directly.
- **ASCII workarounds in old text:** capitals written as E' A' (and sometimes lowercase e' a' for è à) in fonts without accented letters; shipped Italian text still mixes E' and È (BG). Normalize E' → È, CITTA' → CITTÀ before machine reading, or "e'" may be read as "e" (and) + apostrophe.
- **Fonts in the original:** Latin proportional or fixed-width bitmap fonts with the Italian letters added in the high half; no full-width cells, no ruby, no vertical text. Wrapping is space-based. Width tables and boxes were sized for Italian, which is usually longer than English.
- **Elision splits words with an apostrophe** (l'arma, dell'oro, un'ascia, po') (UNITO). Tokenizers, dedup keys and glossary matching must treat "l'" as a separate token, and both ' and ’ appear.

## What Italian marks that targets may lose
- **Gender** on articles, adjectives and past participles: "sono stata", "sei il benvenuto / la benvenuta". A speaker's or the player's gender is often visible only in these endings; record it in the character sheet before translating into English, which drops it. Games may keep separate strings per player gender (BG2 EE Italian ships a female string table differing in about 7,700 strings) (BG).
- **Address form:** tu, voi (older courtesy form, still used in the south and in historical settings), Lei (formal), Loro (formal plural, rare) (TR-ALL). English "you" loses all of it; targets with T/V systems (de, fr, es, pt, pl, ru, tr) must map them, not reset them. Japanese and Korean need a speech level per pair of speakers.
- **Number of "you":** voi can be one person (courtesy) or several. Decide from the scene.
- **Diminutives and alterations** (libretto, libraccio, tavolino) carry size and attitude (MS-IT); render the attitude, not just "small".
- **Tense and mood:** the subjunctive and the passato remoto in narration signal register and style; English flattens both.

## What Italian does not mark (the translator must decide)
- **Subject pronouns are usually dropped** (pro-drop; MS-IT notes Italian uses far fewer pronouns than English). "È andato via" can be he/it/you (Lei); recover the subject from context, speaker and verb ending.
- **Third-person "si"** is impersonal, passive or reflexive ("Si apre la porta": the door opens / one opens the door).
- **Possessives without owner:** "suo" is his, her, its, or your (Lei). Decide from context.
- **Definiteness** is marked, but Italian uses the article where English does not ("la magia", "gli elfi" = magic, elves in general); do not translate it as "the".

## Layout assumptions that break with other targets
- Boxes and buttons sized for Italian usually give room for English, but not for German-length compounds or for CJK at a larger point size.
- CJK and Thai targets need a new encoding, a large glyph set and line breaking without spaces; a space-based Italian wrap will not break CJK text at all.
- Fixed byte fields sized for cp1252 letters overflow with UTF-8 or double-byte targets.
- Number and date code may hard-code Italian formats (1.234,5; dd/MM/yy; 18.30) (CLDR, DOS); targets need their own.
- Uppercase tables built for Italian may not cover other accented or non-Latin letters.

## Style features that need equivalents
- **Register shifts** tu ↔ voi ↔ Lei are characterization (respect, distance, mockery). Keep the relation even where the target has no pronoun system.
- **Regional speech** (Roman, Neapolitan, Sicilian, Venetian, Milanese) marks origin and class; subtitling practice labels it rather than reproducing it (NF-IT SDH: [in romanesco]). Choose a target-language register, not a fake dialect.
- **Titles and honorifics:** dott., ing., avv., sig., sig.ra (NF-IT), Don, Donna, Messere, Vostra Signoria. Keep or adapt per setting.
- **Wordplay** often hangs on gender, articles or double senses (orco = orc and fairy-tale ogre); flag puns for a stronger model.
- **Interjections:** beh, mah, boh, eh, uffa, magari, mica, ormai; translate by function.
- **Names** need no transliteration, but meaningful names (Mangiafuoco, Lucignolo) may need translating; keep accents in names (Niccolò).

## Common misreadings by LLMs and MT
- "Lei" (you, formal) read as "she", and "La/Le" clitics of courtesy read as "her" (TR-ALL); capitalization helps but is often missing.
- Voi read as plural when it is a courtesy singular.
- Dropped subjects assigned to the wrong person; "suo" given the wrong owner.
- False friends in reverse: attualmente = currently, eventualmente = possibly, libreria = bookshop, sensibile = sensitive, pretendere = demand, parenti = relatives, camera = room, morbido = soft, educato = polite (FF).
- "e'" (old spelling of è) read as "e" = and; "pò" or "po" misread; "ne" / "né" / "ci" / "vi" clitics mistranslated.
- "si" passive translated as reflexive ("the door opens itself").
- Regional or old forms (codesto, desso, ella, egli, vossignoria) taken as errors or as names.

## Sources
| Code | Source |
|---|---|
| CP | Unicode mapping tables CP437, CP850, CP1252 — https://www.unicode.org/Public/MAPPINGS/VENDORS/ |
| DOS | MS-DOS 6.22 help, COUNTRY — https://infania.net/misc/dos622help/country.html |
| LCID | Windows CultureInfo it-IT / it-CH; [MS-LCID] — https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/ |
| CLDR | Unicode CLDR JSON (it, it-CH) — https://github.com/unicode-org/cldr-json |
| MS-IT | Microsoft Italian Localization Style Guide — https://aka.ms/italian-styleguide |
| NF-IT | Netflix Italian Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215349898 |
| TR-ALL | Treccani, "pronomi allocutivi" — https://www.treccani.it/enciclopedia/pronomi-allocutivi_(Enciclopedia-dell'Italiano)/ |
| UNITO | A. Romano, Vademecum ortografico dell'italiano (Univ. di Torino) — https://www.lfsag.unito.it/materiale/Vademecum_orto_it_AR2016.pdf |
| BG | Baldur's Gate II EE, shipped `lang/it_IT` dialog.tlk / dialogf.tlk |
| FF | https://www.thinkinitalian.com/italian-false-friends/ |
