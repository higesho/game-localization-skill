# German target notes (sourced)

Facts that guide.md relies on, each with a source code from the table at the end. Where sources disagree, both are given; the guide says which it follows. Items marked *unverified* or listed under "Not yet confirmed" are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the German a German, Austrian or Swiss player expects: grammatical gender, the speaker's own forms, the address forms of the setting. Inclusive-language guidance in vendor style guides (gender star, neutral rewording, "-schaft"/"-kraft" substitutes) is not adopted as a default; characters keep the gender the original gives them, and player-gender lines get one string per gender.

**Corporate style guides are house style, not the culture.** MS-DE and NF-DE describe Microsoft's and Netflix's house styles. Microsoft's German software style addresses the user with Sie, while PlayStation, Nintendo, Minecraft and the German D&D rules address the player with du; Netflix forbids the capital ẞ, which the official orthography allows. The default is what speakers read and write: games published for German-speaking players, platform UIs, books and comics, player communities, Duden and the Council for German Orthography. Reference works: Duden (Rechtschreibung, Grammatik, Richtiges und gutes Deutsch), Wahrig; Österreichisches Wörterbuch for Austria; the Schreibweisungen (CH) for Switzerland.

## Spelling
- Standard: the official rules of 1996, in force since 2006, revised 2011, 2017 and 2024 (RW, RFDR). Valid in Germany, Austria, Switzerland, Liechtenstein, South Tyrol and German-speaking Belgium (RW). MS-DE: the 2024 changes bind schools and administration from 1 July 2024, transition to 31 July 2027.
- ß after a long vowel or diphthong (Maß, Straße, groß); ss after a short vowel (Fluss, dass; pre-1996 "Fluß", "daß") (RW §25). Old game text and older translations use the pre-1996 spelling.
- Where ß is unavailable, write ss; in Switzerland and Liechtenstein ss may always be written (Straße – Strasse) (RW §25 E2). Swiss federal texts contain no ß (CH). Austria keeps ß and has its own variants (Geschoß beside Geschoss, Szepter, Zwetschke: RW word list; month Jänner: CLDR de-AT).
- Capital ẞ: allowed since 29 June 2017 beside SS (RFDR); the 2024 rules list ẞ first: Straße – STRAẞE – STRASSE (RW §25 E3). NF-DE (house style): always SS, never ẞ (device support). Unicode's default uppercase of ß is "SS"; ẞ lowercases to ß (UCD).
- Pronouns: Sie/Ihr (formal) capitalized; du/ihr/dein/euer lowercase (capitals optional in letters) (RW §65, §66). Older address forms are capitalized too: "Habt Ihr es Euch überlegt…", "führe Er die Gäste herein" (RW §65 E1); Seine Majestät, Eure Exzellenz (§65 E2).
- Hyphenation: by syllables; ck and ch/sch never split (Zu-cker, la-chen); st may be split (Wüs-te); no single vowel letter split off (Abend, not A-bend); avoid misleading breaks (An-alphabet, Ur-instinkt) (RW §84–§89). Compounds break between their parts (Heim-weg) (§85).
- Compounds with English multi-word parts are hyphenated throughout: Social-Media-Konto (RW §44, via MS-DE). Particle compounds lowercase the particle: Add-on, Check-in, Plug-in (MS-DE on the 2024 changes).
- Ellipsis: with a space when whole words are left out ("Mandarinen …"), none for part of a word ("D…!"); no final period after it (RW §78). Platform UI: "Optionen …" (MC), "Ladevorgang läuft …" with a no-break space (STEAM). MS-DE (house style): no space in UI ("…eingeben…").
- Dashes: the Gedankenstrich is an en dash with spaces; MS-DE says the em dash is not used in German documentation.
- Ordinals: a period (1., 2.); no second period when the sentence ends with one (RW).

## Quotation marks
- „…“ with ‚…‘ inside is the standard form (DUD; CLDR delimiters for de, de-AT, de-CH). »…« (pointing inward) is equally valid and dominates in book printing; newspapers mostly use „“ (WPQ).
- Switzerland: «…» with ‹…› inside; »« is not allowed in federal texts (CH). CLDR still lists „“ for de-CH; Swiss school handwriting uses „“ (WPQ). The guide uses «» for de-CH builds.
- NF-DE (house style): straight "…" and '…' in subtitles. MS-DE: „“ recommended, straight quotes acceptable.

## Locale formats
| Item | de-DE | de-AT | de-CH |
|---|---|---|---|
| Number (CLDR) | 1.234,5 | 1 234,5 (no-break space) | 1'234.5 (ASCII apostrophe) |
| Currency (CLDR) | 1.234,56 € | € 1 234,56 | CHF 1'234.56 |
| Percent (CLDR) | 50 % (no-break space) | 50 % | 50% |
| Short / medium date | 31.12.26 / 31.12.2026 | same | same |
| Long date | 31. Januar 2026 | 31. Jänner 2026 | as de-DE |
| Time | 18:30 (prose 18:30 Uhr, 7 Uhr: NF-DE) | same | same |
- MS-DE: Germany, Austria and Luxembourg group thousands with a period (9.999,99 €); Switzerland and Liechtenstein use an apostrophe and a decimal point (199.95). CH (federal texts): thin fixed space in groups, four-digit numbers ungrouped (1234, 22 333), apostrophe obsolete; decimal comma except money (Fr. 23.50). The guide follows CLDR for game UI.
- Plurals (CLDR): "one" = exactly 1 (integer); "other" for everything else, including 0 and 1,5. Ordinal plural category: "other" only.
- Collation (CLDR): standard German sorts ä with a (secondary difference); the "phonebook" variant sorts ä as ae; the Austrian phonebook sorts ä after a and ß after ss.

## Text expansion
- IBM figures quoted by W3C (target as % of English): up to 10 characters 200–300%; 11–20 180–200%; 21–30 160–180%; 31–50 140–160%; over 70 130% (the 51–70 row reads 151–170% as printed) (W3C).
- W3C: "views" → "-mal angesehen" is 2.8× longer; "Input processing features" → "Eingabeverarbeitungsfunktionen" cannot wrap.

## Encodings and Windows
| Code page | German letters | Notes |
|---|---|---|
| CP437 | ä ö ü Ä Ö Ü ß = 84 94 81 8E 99 9A E1 | E1 is the shared β/ß glyph; no „ “ – … € |
| CP850 | same bytes as CP437 | Windows OEM code page for every German locale (LCID) |
| cp1252 | E4 F6 FC C4 D6 DC DF | „ 84, “ 93, ‚ 82, ‘ 91, – 96, — 97, … 85, € 80 |
| ISO-8859-1 | same letters as cp1252 | no „ “ ‚ ‘ – … € |
| DIN 66003 (7-bit) | @→§ [→Ä \→Ö ]→Ü {→ä \|→ö }→ü ~→ß | old printers and 7-bit text (DIN) |
| any legacy | no ẞ (U+1E9E) | (CP) |
- Windows LCIDs: de-DE 0x0407, de-CH 0x0807, de-AT 0x0C07, de-LU 0x1007, de-LI 0x1407; neutral de 0x0007; ANSI 1252, OEM 850 (LCID).
- Keyboards: German QWERTZ (KLID 00000407), German (IBM) 00010407, Swiss German 00000807 (KBD). Y and Z swap places versus US; ä ö ü ß are direct keys, so WM_CHAR carries them without dead keys; ẞ is AltGr+Shift+ß (MS-DE).

## Address and UI conventions
- Platforms addressing the player with du: PlayStation ("Markiere ein Spiel…", PS), Nintendo ("So löschst du…", NIN), Minecraft ("Du bist gestorben!", MC), the German D&D rules (SRD: du about 3,300 times).
- With Sie: the Steam desktop client ("Bitte geben Sie Ihre E-Mail-Adresse ein"; about 1,000 Sie vs 2 du, STEAM) and Microsoft software (MS-DE: Sie; du for users under 18).
- MS-DE (house style): no English Title Case; compounds of up to three parts written solid; error phrases "… kann nicht …" / "… konnte nicht …", "Fehler beim …"; key names STRG, ENTF, EINGABE, UMSCHALT.

## Subtitles (NF-DE, house style)
- At most 2 lines of 42 characters; one line unless longer than 42; bottom-heavy; split words only at an existing hyphen.
- Reading speed: adults 17 characters/second, children 13 (SDH 20 / 17).
- Two speakers: hyphen without a space, one per line ("-Tut mir leid." / "-Schon gut.").
- Italics for voices through devices when the speaker is not in the scene, voice-over, lyrics, foreign words.
- Numbers one to twelve in words, 13 upwards in digits; 50.300 with a period from five digits; "8:30 Uhr", "7 Uhr"; a space before units and % (6 km, 14 %). One … character. "du" never capitalized.

## Game terms
| English | German | Source |
|---|---|---|
| Settings / Options | Einstellungen / Optionen | STEAM, MC, WES |
| Controls / Key binds | Steuerung / Tastenbelegung | MC |
| Continue | Weiter (Steam), Fortsetzen (Wesnoth) | STEAM, WES |
| Save / Load / Save game | Speichern / Laden / Spiel speichern, Spielstand laden | WES, MC |
| Quit Game / Back to Game | Spiel beenden / Zurück zum Spiel | MC |
| Singleplayer / Multiplayer | Einzelspieler / Mehrspieler | MC, WES |
| Delete / Download / Upload | Löschen / herunterladen / hochladen | STEAM, PS |
| Achievements | Errungenschaften (Steam), Erfolge (Wesnoth) | STEAM, WES |
| Inventory | Inventar | STEAM, MC |
| Max Health / Armor / Attack Damage | Maximale Gesundheit / Rüstung / Angriffsschaden | MC |
| Level (XP) | Erfahrungsstufe, Stufe | MC, SRD |
| HP / XP / MP (movement) / Lvl | LP / EP / BP / S | WES |
| Respawn / Easy / Hard | Wiederbeleben / Einfach / Schwer | MC |

**D&D 5e (Wizards, German SRD 5.1):** Trefferpunkte, Rüstungsklasse (RK), Trefferwürfel, Rettungswurf, Attributswurf, Übungsbonus, Zauberplatz, Zaubertrick, Herausforderungsgrad, SG (DC), Erfahrungspunkte (EP), Stufe, Vorteil/Nachteil, kurze/lange Rast, movement in metres (9 m); STR GES KON INT WEI CHA; rechtschaffen gut, neutral gut, chaotisch neutral; Kämpfer, Kleriker, Schurke, Magier, Waldläufer, Hexenmeister (warlock), Zauberer (sorcerer), Barde, Druide, Mönch, Barbar, Paladin; Halbling, Halbelf, Halbork, Drachenblütiger, Tiefling, Zwerg, Gnom; coins KM SM EM GM PM; dice 1W6, 1W20 (SRD). Publishers (WPD): Fantasy Spiele Verlag (Basic, 1983), Amigo (3.0, 2001), Feder & Schwert (3.5, 4th), Ulisses Spiele for 5e 2017–2021, Wizards itself since October 2021.

**Das Schwarze Auge (DSA):** Lebensenergie (LE) in Lebenspunkten (LeP, formerly LP); Astralenergie (AE); Attacke (AT), Parade (PA); Trefferpunkte (TP) are weapon damage, minus Rüstungsschutz (RS) = Schadenspunkte (SP) (WA). "TP" therefore means hit points in German D&D but damage in DSA.

## German editions that changed text
- German releases of some games renamed historical terms in text and dialogue, e.g. Wolfenstein II: "das Regime" instead of Nazis, "Kanzler" for "Führer", the leader renamed "Heiler"; that edition shipped without English voices (WOLF). A player's German edition may therefore differ from the English source. Background only; not advice on content rules.

## False friends
- actual ≠ aktuell (tatsächlich, eigentlich), gift ≠ Gift (Geschenk; Gift = poison), handy ≠ Handy (praktisch), sensible ≠ sensibel (vernünftig) (LH).

## Not yet confirmed
- About +30% as the typical expansion of German running text (common lore; measure the corpus).
- become/bekommen, eventually/eventuell, also/also as false friends.
- A German standard for dialogue typography in games (dash vs quotes).
- Typical German abbreviations Ang./Vert./Lvl in commercial games.
- Ihr/Euch as the usual NPC-to-player address in fantasy RPGs, and Sie toward strangers in modern settings.
- Sie as the norm in 1990s German PC game menus.
- Any Pegasus Spiele edition of D&D.
- Austrian and Swiss game vocabulary (Sessel, parkieren, Velo) beyond the word-list items above.
- Windows display names of the Documents folder ("Dokumente"; "Eigene Dateien" on XP).

## Sources
| Code | Source |
|---|---|
| RW | Amtliches Regelwerk der deutschen Rechtschreibung, 2024 edition (rules + word list) — https://www.rechtschreibrat.com/DOX/RfdR_Amtliches-Regelwerk_2024.pdf |
| RFDR | Rat für deutsche Rechtschreibung, press release 29 June 2017 (capital ẞ) — https://www.rechtschreibrat.com/DOX/rfdr_PM_2017-06-29_Aktualisierung_Regelwerk.pdf |
| DUD | Duden, Anführungszeichen — https://www.duden.de/sprachwissen/rechtschreibregeln/anfuehrungszeichen |
| WPQ | Wikipedia (de), Anführungszeichen — https://de.wikipedia.org/wiki/Anführungszeichen |
| CH | Schreibweisungen der Bundeskanzlei, 2nd ed. 2013 (Swiss federal texts) — https://kr-geschaefte.zug.ch/dokumente/11187/3468-2-17179_Beilage2-Schreibweisungen-Bund.pdf |
| CLDR | Unicode CLDR JSON (numbers, delimiters, ca-gregorian for de, de-AT, de-CH; plurals, ordinals) — https://github.com/unicode-org/cldr-json ; collation de.xml, de_AT.xml — https://github.com/unicode-org/cldr/tree/main/common/collation |
| UCD | Unicode SpecialCasing.txt — https://www.unicode.org/Public/UCD/latest/ucd/SpecialCasing.txt |
| CP | Unicode/Microsoft mapping tables CP437, CP850, CP1252 — https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/ (checked with Python's codecs) |
| DIN | Wikipedia (de), DIN 66003 — https://de.wikipedia.org/wiki/DIN_66003 |
| KBD | Windows keyboard layouts — https://learn.microsoft.com/en-us/globalization/windows-keyboard-layouts |
| LCID | [MS-LCID] — https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/ ; ANSI/OEM code pages read from .NET CultureInfo |
| W3C | W3C, Text size in translation — https://www.w3.org/International/articles/article-text-size |
| MS-DE | Microsoft German Localization Style Guide (house style) — https://aka.ms/german-styleguide |
| NF-DE | Netflix German Timed Text Style Guide (house style) — https://partnerhelp.netflixstudios.com/hc/en-us/articles/217351587 |
| STEAM | Steam client strings steamui_german.txt — https://github.com/SteamDatabase/SteamTracking |
| PS | PlayStation support (de-de), PS Plus cloud storage — https://www.playstation.com/de-de/support/subscriptions/ps5-ps-plus-cloud-storage/ |
| NIN | Nintendo support (de-ch), "So löschst du Inhalte auf Nintendo Switch 2" — https://www.nintendo.com/de-ch/Support/Fehlersuche/So-loschst-du-Inhalte-auf-Nintendo-Switch-2-2843853.html |
| MC | Minecraft Java 1.21.4 de_de.json, de_at.json, de_ch.json — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth de.po (community) — https://github.com/wesnoth/wesnoth/tree/master/po |
| SRD | Wizards of the Coast, Systemreferenzdokument 5.1 (DE, CC-BY-4.0) — https://media.wizards.com/2023/downloads/dnd/SRD_CC_v5.1_DE.pdf |
| WPD | Wikipedia (de), Dungeons & Dragons (German editions) — https://de.wikipedia.org/wiki/Dungeons_%26_Dragons |
| WA | Wiki Aventurica (Das Schwarze Auge): Lebensenergie, Trefferpunkte — https://de.wiki-aventurica.de/wiki/Trefferpunkte |
| WOLF | PC Games, Wolfenstein 2 review, censorship page — https://www.pcgames.de/Wolfenstein-2-The-New-Colossus-Spiel-61046/Tests/Review-Zensur-Release-PC-PS4-1242310/3/ ; GamePro — https://www.gamepro.de/artikel/deutsche-wolfenstein-2-version-das-sagt-der-anwalt-das-hakenkreuz-verbot-ist-ein-irrglaube,3322605.html |
| LH | lernhelfer.de, False Friends — https://www.lernhelfer.de/schuelerlexikon/englisch/artikel/false-friends |
