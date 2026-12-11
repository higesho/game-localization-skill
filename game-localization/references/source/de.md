# German as the source language

Notes for translating a game **from German** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Encodings to try, by era**
  - DOS: CP437 or CP850; both put ä ö ü Ä Ö Ü ß at 84 94 81 8E 99 9A E1 (CP). CP850 is still the OEM code page of German Windows (LCID).
  - 7-bit systems and old printers: DIN 66003 (ISO 646-DE), where `[ \ ] { | } ~ @` mean Ä Ö Ü ä ö ü ß § (DIN). Text that shows `Gr|~e` or `Zur}ck` is DIN 66003.
  - Windows: cp1252 (ä E4, ö F6, ü FC, ß DF, „ 84, “ 93); Amiga and Atari games often used ISO-8859-1-like layouts or their own (*check per title*). Modern engines: UTF-8 or UTF-16LE.
- **Byte patterns** for locating string tables:

| Word | cp1252 | CP437/850 | UTF-8 | DIN 66003 |
|---|---|---|---|---|
| Zurück (back) | 5A 75 72 FC 63 6B | 5A 75 72 81 63 6B | 5A 75 72 C3 BC 63 6B | 5A 75 72 7D 63 6B |
| Größe (size) | 47 72 F6 DF 65 | 47 72 94 E1 65 | 47 72 C3 B6 C3 9F 65 | 47 72 7C 7E 65 |

  Plain-ASCII words (Spielstand, Laden, Speichern, Optionen, Beenden) are easier first anchors.
- **Mojibake tells you the encoding:** `Ã¤ Ã¶ Ã¼ ÃŸ` is UTF-8 read as cp1252; `Σ ÷ ⁿ ▀` is cp1252 read as CP437; `„ ” á` for ä ö ß is CP437/850 read as cp1252.
- **Fonts in the original** are Latin fonts: proportional or fixed-width bitmap fonts with a few extra glyphs at the code-page positions, or atlases. Many fonts made for German lack characters other targets need (Polish, Turkish, Cyrillic, CJK); plan glyph supply, not just encoding.
- **Strings with umlauts compared in code** (keywords, file names built from text, save names) may contain bytes ≥ 0x80; signed-char handling in the original may already be patched for them, which helps targets with Latin-1 letters but not multibyte ones.
- **Which text is the original:** in a game from a German studio, German may be the master language and the shipped English a translation of it. Check before using the English as a crib.

## What German does not mark (the translator must decide)
- **Aspect:** no progressive form; "Ich esse" is "I eat" or "I am eating". Perfect and simple past differ more by region and register than by meaning (spoken South German prefers the perfect).
- **Who "man" is:** the generic subject "man" (one/you/people/they) needs a choice per target.
- **Sie at sentence start:** "Sie" can be formal you, she, or they; only the capital mid-sentence and the verb form disambiguate (RW §65). At the start of a sentence, decide from context.
- **ihr/Ihr:** you (plural, informal), her (dative), their, or archaic polite you (capitalized Ihr, RW §65 E1).
- **Generic masculine:** "die Spieler", "ein Händler" may include women; targets with their own conventions need a decision, not an automatic feminine form.

## What German marks that targets may lose
- **Address:** du (close), ihr (plural), Sie (formal), archaic Ihr and Er (RW §65 E1). English "you" loses the distinction; keep it in a character sheet and convey it by tone, names and titles. Targets with T/V distinction (fr, es, it, pt, ru, pl, tr) can map it, but their thresholds differ.
- **Grammatical gender** of nouns (der Mond m., die Sonne f., das Mädchen n.): personified objects and animals take the noun's gender ("die Katze … sie"), which may not be the animal's sex. Don't infer a character's sex from a neuter noun (das Mädchen, das Kind).
- **Case** makes word order free: "Den Drachen tötete der Ritter" (object first) means the knight killed the dragon.
- **Compounds** pack relations a target must spell out: Drachentöterschwert (sword of the dragon slayer), Feuerballzauber.
- **Modal particles** (ja, doch, halt, eben, mal, denn, wohl) carry attitude without changing truth conditions and have few equivalents in many languages (WP-MP). Render by tone, not words.

## Layout assumptions that break
- **German text is long**, so the original layout has generous boxes. Shorter targets (English, CJK) fit easily; equally long or longer targets (Finnish, Russian, Polish) still need overflow checks.
- **Wrapping at spaces and hyphens:** German UIs may contain soft hyphens (U+00AD) or hand-placed hyphens inside compounds; strip them before translating, or they turn into stray "-" in the target.
- **Fixed-width cells** for Latin letters cannot hold CJK full-width glyphs; widths computed as "characters × cell" break.
- **Noun capitalization** is spelling, not emphasis: targets must not copy capitals into running text. Strings built by uppercasing (ß → SS) may already have lost information.
- **Quotes and numbers** come in German form („…“, »…«, 1.234,5, 31.12.2026); convert to the target's locale, especially decimal commas in stats.

## Style features needing target equivalents
- **Register per character** (du/Sie/Ihr, archaic Er), see above.
- **Dialect and regional speech:** Bavarian, Berlin, Low German, Swiss German, Austrian forms mark origin or comedy; choose one target strategy per character. Austrian standard words (Jänner, Geschoß, Szepter: RW, CLDR) are regional, not errors.
- **Inflectives** in comics and chat: "seufz", "grübel", "*kopfschüttel*" (the "Erikativ", after the translator Erika Fuchs) (WP-INF). Translate as the target's own action words or sound effects.
- **Wordplay** on compounds and homonyms (Bank: bench/bank; Schloss: castle/lock; Kiefer: jaw/pine).
- **Names:** speaking names built from German words (Eisenfaust, Grimmbart) are usually translated or adapted; ordinary personal and place names are kept. Romanize umlauts as ae/oe/ue and ß as ss only where the target cannot show them (Jürgen → Juergen); ß becomes ss (Weiß → Weiss), never B.
- **Fantasy German terms** may come from Das Schwarze Auge or German D&D: "TP" is damage in DSA but hit points (Trefferpunkte) in German D&D; LE/AE are life and astral energy (WA, SRD). Map to the target's established game terms, not literally.

## Common LLM/MT misreadings
- Separable verbs: the prefix sits at the end ("Er gab das Schwert zurück" = he gave the sword back); long sentences hide it, and the meaning flips (an-/ab-, auf-/zu-).
- Verb-final subordinate clauses and object-first order read as subject-first.
- False friends read backwards: aktuell = current, eventuell = possibly, also = so/therefore, bekommen = get, Gift = poison, Handy = mobile phone, sensibel = sensitive, bald = soon, fast = almost, Chef = boss (LH covers aktuell, Gift, Handy, sensibel).
- Homographs distinguished only by gender: der See (lake) / die See (sea), der Leiter (leader) / die Leiter (ladder), die Steuer (tax) / das Steuer (helm).
- Sie/sie and Ihr/ihr confused at sentence start; formal Sie rendered as "they".
- Modal particles translated word by word ("doch" as "but", "mal" as "times").
- Compounds split wrongly (Staubecken: Stau-becken "reservoir" vs Staub-ecken "dusty corners").
- Austrian/Swiss forms "corrected" to de-DE, or Swiss "ss" read as a typo.

## Sources
- CP — Unicode/Microsoft mapping tables CP437, CP850, CP1252: https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/
- LCID — [MS-LCID] and .NET CultureInfo (de-DE ANSI 1252, OEM 850): https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/
- DIN — Wikipedia (de), "DIN 66003": https://de.wikipedia.org/wiki/DIN_66003
- RW — Amtliches Regelwerk der deutschen Rechtschreibung 2024: https://www.rechtschreibrat.com/DOX/RfdR_Amtliches-Regelwerk_2024.pdf
- CLDR — Unicode CLDR JSON (de-AT months): https://github.com/unicode-org/cldr-json
- WP-MP — Wikipedia (de), "Modalpartikel": https://de.wikipedia.org/wiki/Modalpartikel
- WP-INF — Wikipedia (de), "Inflektiv": https://de.wikipedia.org/wiki/Inflektiv
- WA — Wiki Aventurica, "Trefferpunkte", "Lebensenergie": https://de.wiki-aventurica.de/wiki/Trefferpunkte
- SRD — Wizards of the Coast, Systemreferenzdokument 5.1 (DE): https://media.wizards.com/2023/downloads/dnd/SRD_CC_v5.1_DE.pdf
- LH — lernhelfer.de, "False Friends": https://www.lernhelfer.de/schuelerlexikon/englisch/artikel/false-friends
