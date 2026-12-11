# Italian target notes (sourced)

Facts that guide.md relies on, each with a source code from the table at the end. Where sources disagree, both are given; the guide says which it follows. Items marked *unverified* or listed under "Not yet confirmed" are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the Italian an Italian player expects: grammatical gender and agreement, the speaker's own forms, the address forms of the setting. Inclusive-language guidance in vendor style guides (avoiding the masculine plural, rewording "Benvenuto" into "Ti diamo il benvenuto", slash or schwa forms) is not adopted as a default; characters keep the gender the original gives them, and player-gender lines get one string per gender.

**Corporate style guides are house style, not the culture.** MS-IT and NF-IT describe Microsoft's and Netflix's house styles. Microsoft says not to use the em dash at all in Italian, while Italian books use it for dialogue and asides; Netflix puts quotations in straight " ", while CLDR and much Italian print use « ». The default is what speakers actually read: games published in Italy, platform UIs, books and comics, player communities, Treccani, the Crusca. Use the corporate rules where they match real usage or when the game itself is software-like UI. Reference works: Treccani (vocabolario and Enciclopedia dell'Italiano), Accademia della Crusca (consulenza linguistica), Zingarelli, De Mauro, DOP.

## Spelling and typography
- Grave on à ì ò ù and open è (è, cioè, caffè); acute on closed é: perché, né, affinché, ventitré (UNITO). The capital keeps the accent: È, not E' (UNITO); LUNEDÌ in capitals (UNITO).
- "E'" for È is a well-known error caused by keyboards (SOLO). The Italian keyboard has keys for à è é ì ò ù (é = Shift+è) but none for À È Ì Ò Ù (KBD). Shipped games show both: BG2 EE Italian has about 1,200 strings starting a sentence with "E'" and 2,600 with "È", and capital labels like "CAPACITA'"; BG EE has no "E'" (BG).
- Elision takes an apostrophe: l'arma, un'ascia (feminine only), dell'oro; "un" before a masculine vowel is truncation without apostrophe (un elmo). "un'altare" and "un oca" are serious errors (TR-ART). po' (not pò; BG has 121 "un pò" against 1,182 "un po'"), qual è without apostrophe (UNITO, BG).
- Euphonic d only before the same vowel: ed Enrico, ad Arturo, not "ad un" (UNITO; set phrases like "ad esempio" allowed). BG uses "ad un" 609 times: common, but avoid in new text.
- Lowercase days, months, languages, nationalities (MS-IT). Titles and headings in sentence case; UI labels capitalize only the first word: "Modifica filmato" (MS-IT). Older games used English-style Title Case ("Salvataggio Rapido", "Spada Lunga": BG).
- Lowercase after a colon on the same line (MS-IT).

## Articles and articled prepositions (TR-ART, MS-IT)
| Next word begins with | m. sing. | m. pl. | indefinite m. |
|---|---|---|---|
| consonant | il | i | un |
| s+consonant, z, x, gn, ps, semivowel i (iato) | lo | gli | uno |
| pn | lo (norm); "il pneumatico" no longer censured | gli | uno |
| vowel | l' | gli | un |
- Feminine: la / l' before a vowel / le; una / un'. Plural articles are not elided (no "gl'").
- Foreign words take the article of the sound: il widget, lo swapping; h is ignored (l'host); w counts as a consonant (il Web) (MS-IT); il whisky, il web prevail in use (TR-ART). Gender of loanwords is often masculine, but "la password" (MS-IT).
- di/a/da/in/su fuse with the article: del dello dell' dei degli della delle; al allo all' ai agli alla alle; nel nello nell' nei negli nella nelle; dal…; sul… (TR-ART).
- Numbers also select the article: CLDR's Italian ordinal category "many" = 8, 11, 80, 800 (l'8, all'11, dell'80%) (CLDR).

## Address and register
- Tu toward the user is the platform norm: Steam ("eliminerai… la tua Libreria"), PlayStation ("Puoi sincronizzare"), Minecraft ("Premi Invio"), Microsoft's current examples ("Vuoi continuare?"), and the Wizards D&D glossary ("tira un d20") (STEAM, PS, MC, MS-IT, DND). Older Microsoft and legacy UI use the impersonal infinitive ("Selezionare un file") (MS-IT).
- Lei is the formal singular (capitalized Lei, La, Le in formal writing); voi was the older courtesy form and still is in the south, in some TV fiction and in historical settings; Loro (formal plural) is rare (TR-ALL).
- Games: BG2 EE NPCs mostly use tu (about 11,000 strings with sei/hai/puoi/vuoi) with voi for courtly speech (about 830 strings with siete/avete…, "Voi" capitalized in 146) (BG).
- Player gender: BG2 EE Italian ships dialogf.tlk, which differs from dialog.tlk in about 7,700 of 103,600 strings ("Sei il benvenuto / la benvenuta", "sono riuscito / riuscita"); English ships no dialogf.tlk at all (BG). Minecraft, which has no gender token, writes "Sei morto/a!" (MC): an engine limitation, not a model to copy.

## Locale formats (CLDR unless noted)
| Item | it-IT | it-CH |
|---|---|---|
| Number | 1234,5 ; 12.345,5 (minimumGroupingDigits 2) | 12'345.5 (ASCII apostrophe, decimal point) |
| Currency | 1.234,56 € | CHF 1'234.56 |
| Percent | 50% | 50% |
| Short date | dd/MM/yy (long: 5 dicembre 2026) | dd.MM.yy |
| Time | HH:mm | HH:mm |
| Quotes | « » then “ ” | « » then “ ” |
- Netflix subtitles group thousands only from five digits (12.345), time 9:15 without leading zero, "alle 17" (NF-IT). MS-DOS showed time as 17.35.00 (DOS); prose may write 13.50 or 13:50 (UNITO).
- Plurals: one = exactly 1 (integer); many = exact millions ("1 milione di monete"); 0 is plural ("0 monete") (CLDR).
- Ordinals: 1º / 1ª. The official D&D adventure prints both "5º livello" and "1° livello" (degree sign) (DND); the guide prefers º and accepts ° in fonts that lack º.
- Windows: it-IT 0x0410, it-CH 0x0810; ANSI 1252, OEM 850 (LCID).

## Encodings and keyboard (CP, DOS, KBD)
| Code page | Missing Italian letters |
|---|---|
| CP437 | À È Ì Ò Ù (and Í Ó Ú Î); has à è é ì ò ù É í ó ú î « » º ª |
| CP850 | none (À B7, È D4, Ì DE, Ò E3, Ù EB) |
| cp1252 | none; “ ” ‘ ’ — … at 93 94 91 92 97 85 |
| ISO-8859-1 | none; no “ ” ’ — … |
- MS-DOS: Italy (039) and Switzerland (041) code pages 850, 437; keyboard code "it" (DOS).
- The Italian keyboard (KLID 00000410) has à è ì ò ù on keys, é with Shift+è, ç ° § on shifted keys; no ` or ~ printed in the table checked (KBD).

## Subtitles (NF-IT, NF-GEN; house style)
- 42 characters per line, max 2 lines; one line unless over 42; bottom-heavy, but not one or two words on top.
- Reading speed 17 cps adults, 13 children (SDH 20 / 17). Duration 5/6 s to 7 s.
- Two speakers: "- " per line. Quotes " " with ' ' inside. One … character; no ellipsis or dash when a sentence just continues.
- Italics for voices from outside the scene (phone, TV, AI, voice-over), titles, unusual foreign words; not for an off-camera speaker or for emphasis.
- Numbers 1–10 in words, numerals above; a sentence-initial number in words; currency spelled ("12.345 euro").
- Write "Beh", "Mah", "Ok"; never censor; match profanity strength; Babbo Natale for Santa Claus.
- Abbreviations: dott., sig., sig.ra, ecc.; acronyms without periods.

## UI conventions (MS-IT; Microsoft house style)
- Buttons and commands in the imperative (Salva, Apri, Annulla); "Salva con nome…"; progress "Rimozione dei file in corso…".
- Errors: "Non è possibile + infinitive" (avoid "Impossibile…"), "Memoria insufficiente", drop "essere": "Funzione non supportata". With %s, keep the sentence generic: "Non è possibile utilizzare %s".
- Key names in capitals: INVIO, ESC, MAIUSC, BARRA SPAZIATRICE, CANC, freccia SU (MS-IT); Minecraft writes Invio, Maiusc sin., Barra spaz. (MC).
- Access keys: no accented letters; avoid g; first letter of the most important command.
- Abbreviate by cutting after a consonant with a period, at least two letters removed: Impostaz., Visualizz. Avoid where possible.

## Game terms
| English | Italian | Source |
|---|---|---|
| Settings / Options | Impostazioni / Opzioni | STEAM, MC, PS |
| Controls | Comandi | MC |
| Continue / Resume / Back | Continua / Riprendi / Indietro | STEAM, MC |
| Save / Load / Quick Save | Salva / Carica / Salvataggio rapido | BG, STEAM |
| Saved data / Cloud saves | dati salvati / Salvataggi su Steam Cloud | PS, STEAM |
| Back to Game / Quit Game | Riprendi la partita / Esci dal gioco | MC |
| Cancel / Done / Yes / No | Annulla / Fatto / Sì / No | STEAM, MC |
| Delete / Download / Upload | Elimina / Scarica / Carica | STEAM, PS |
| Loading… | Caricamento... | STEAM |
| Achievements / Leaderboards | Achievement / Classifiche | STEAM |
| Advancements (MC) | Progressi | MC |
| Inventory / Journal | Inventario / Diario | BG, MC |
| Difficulty: Easy/Normal/Hard | Difficoltà: Facile/Normale/Difficile | MC |
| Max Health / Armor | Salute massima / Armatura | MC |
| You Died! / Respawn | Sei morto/a! / Rinasci | MC |
| Screenshot / Controller / Mouse | Screenshot / Controller / Mouse | STEAM |
| Library / Wishlist | Libreria / Lista dei desideri | STEAM |
- Player jargon takes -are verbs: killare, droppare, lootare, skillare, aggrare; PG, PNG for NPC (CR-GDR).

**D&D 5e (Wizards 2022):** Punti Ferita, Classe Armatura, Dadi Vita, Tiro salvezza, Prova di caratteristica, Bonus di competenza, Slot incantesimo, Trucchetto, Grado di sfida (GS), CD, vantaggio/svantaggio, iniziativa, riposo breve/lungo, tiro per colpire; Forza, Destrezza, Costituzione, Intelligenza, Saggezza, Carisma (FOR DES COS INT SAG CAR); Legale Buono, Neutrale Buono, Caotico Buono, neutrale malvagio; chierico, guerriero, paladino, ladro, mago; Nano delle Colline, Halfling Piedelesto, Umano, mezzelfi, mezzorchi; coins MR MA ME MO MP; Velocità 6 m (metric) (DND).

**AD&D 2nd edition (Italian Infinity Engine games):** THAC0 kept, PE (Punti Esperienza), Tiri-salvezza, Neutrale Puro, Ranger, Stregone, Monaco, Barbaro, Bardo, Druido, Mezzorco, Gnomo, Orco = orc but Ogre = ogre, Coboldo, Viverna, Spada Lunga, Cotta di Maglia, Cotta di Piastre, Libro degli Incantesimi, Scassinare Serrature, Svuotare Tasche, Scacciare Non morti (BG).

## Text expansion
- English to Italian running text 15–25% (TFX); W3C cites an Italian short string growing about 300% and IBM's +200–300% for strings up to 10 characters (W3C).

## Swiss Italian
- Elvetismi in standard dictionaries: Natel (cellulare), azione (offerta speciale), autopostale, nota (voto scolastico), monitore (istruttore), servisol (self-service); not stigmatized but used where the audience is Swiss (CH). Formats differ (table above). Otherwise write Italy's Italian.

## False friends (FF)
- actually ≠ attualmente (in realtà), eventually ≠ eventualmente (alla fine), library ≠ libreria (biblioteca), sensible ≠ sensibile (sensato), pretend ≠ pretendere (fingere), parents ≠ parenti (genitori), argument ≠ argomento (discussione, lite), educated ≠ educato (istruito), confront ≠ confrontare (affrontare), annoy ≠ annoiare (irritare), casual ≠ casuale (informale), confidence ≠ confidenza (fiducia), factory ≠ fattoria (fabbrica), morbid ≠ morboso/morbido, camera ≠ camera (macchina fotografica).
- Steam itself calls the game collection "Libreria" (STEAM): fine for a library of games, wrong for a building with books.

## Not yet confirmed
- Swiss keyboard use in Ticino.
- "realizzare" = notice (spreading; the Crusca's stance not checked).
- "missione" vs "quest" frequency in Italian releases.
- Warlock / Sorcerer / Ranger names in the Italian 5e books (Asmodee Italia era vs Wizards in-house).
- Abbreviations Liv., Att., Dif. in Italian games.
- PV vs PF for hit points in non-D&D games.
- « » vs “ ” in Italian game dialogue (BG uses straight " in 1,489 strings and « » in none).
- Windows display name of the Documents folder ("Documenti").

## Sources
| Code | Source |
|---|---|
| UNITO | A. Romano, Vademecum ortografico dell'italiano, Univ. di Torino (2016) — https://www.lfsag.unito.it/materiale/Vademecum_orto_it_AR2016.pdf |
| SOLO | SoloLibri, "E maiuscola accentata" — https://www.sololibri.net/E-maiuscola-accentata-come-si.html |
| TR-ART | Treccani, Enciclopedia dell'Italiano, "articolo" — https://www.treccani.it/enciclopedia/articolo_(Enciclopedia-dell'Italiano)/ |
| TR-ALL | Treccani, Enciclopedia dell'Italiano, "pronomi allocutivi" — https://www.treccani.it/enciclopedia/pronomi-allocutivi_(Enciclopedia-dell'Italiano)/ |
| CH | Pandolfi & Casoni, elvetismi (Cancelleria federale / OLSI) — https://www.bk.admin.ch/dam/it/sd-web/wUwCoSQs19m1/objekt_26340.pdf |
| CLDR | Unicode CLDR JSON (cldr-numbers/misc/dates-full, it and it-CH; plurals.json, ordinals.json) — https://github.com/unicode-org/cldr-json |
| CP | Unicode mapping tables — https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/PC/ (CP437, CP850), .../WINDOWS/CP1252.TXT |
| DOS | MS-DOS 6.22 help, COUNTRY — https://infania.net/misc/dos622help/country.html |
| LCID | [MS-LCID] — https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/ ; Windows CultureInfo for it-IT / it-CH (ANSI and OEM code page) |
| KBD | Italian keyboard KBDIT — https://kbdlayout.info/kbdit |
| W3C | W3C, Text size in translation — https://www.w3.org/International/articles/article-text-size |
| TFX | Transifex, English to Italian — https://www.transifex.com/english-to-italian-translation |
| MS-IT | Microsoft Italian Localization Style Guide (house style) — https://aka.ms/italian-styleguide |
| NF-IT | Netflix Italian Timed Text Style Guide (house style) — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215349898 |
| NF-GEN | Netflix Timed Text Style Guide: General Requirements (house style) — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617 |
| STEAM | Steam client strings, steamui_italian (client localization files) |
| PS | PlayStation Italia support — https://www.playstation.com/it-it/support/subscriptions/ps5-ps-plus-cloud-storage/ |
| MC | Minecraft Java 1.21.4 it_it.json — https://github.com/InventivetalentDev/minecraft-assets |
| BG | Baldur's Gate EE / BG2 EE, shipped `lang/it_IT/dialog.tlk` and `dialogf.tlk` (Italian 2nd-edition AD&D terms; counts made for these notes) |
| DND | Wizards D&D Italian glossary (2022) — https://media.wizards.com/2022/dnd/downloads/DnD_glossary_printable_IT.pdf ; adventure with stat blocks and sheets — https://media.wizards.com/2022/dnd/downloads/dnd_encounter_drownedsailors_IT.pdf |
| CR-GDR | Accademia della Crusca answer on RPG jargon (Linkiesta, 2018) — https://www.linkiesta.it/2018/01/mob-killato-e-pg-skillato-i-giochi-di-ruolo-spiegati-dallaccademia-del/ |
| FF | False friends: https://www.thinkinitalian.com/italian-false-friends/ ; https://www.geopop.it/10-falsi-amici-inglesi-che-noi-italiani-rischiamo-di-confondere-e-usare-impropriamente/ |
