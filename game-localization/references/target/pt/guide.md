# Portuguese as the target language

What changes when the target is Portuguese. Brazilian (pt-BR) and European (pt-PT) Portuguese are variants of one target, treated equally; neither is the default: choose per project (section 1). The engine lessons come from about 100 English-to-Japanese patches (titles in parentheses). Sourced facts and their codes are in [notes.md](notes.md).

## 1. Scope and variants
- Tags `pt`, `pt-BR`, `pt-PT`; Windows LANGID 0x0416 (pt-BR) / 0x0816 (pt-PT) for VERSIONINFO (LCID).
- Steam: two languages, `brazilian` and `portuguese` (STL, STEAM). UE3 folder `PTB`; Infinity EE `pt_BR`; Minecraft `pt_br` / `pt_pt` (MC).
- **Decide pt-BR, pt-PT or both before translating.** A mixed text reads as an error, not as "neutral Portuguese". Never mix variants or address forms (tu/você) in one text; state the variant in the readme.
- **Both from one source:** glossary columns `en | pt_br | pt_pt | note`, a style sheet and output folder per variant (`out_br/`, `out_pt/`). Translate each variant separately, or adapt one into the other with a stronger model and the section 7 table, never by word substitution alone (você → tu changes verbs, possessives, clitics); then a vocabulary postfix (`postfix_br.tsv` / `postfix_pt.tsv`, case- and plural-preserving: tela/telas → ecrã/ecrãs). `fixes.json` values: a string or `{"br": ..., "pt": ...}`. Two packages or a switch.
- **Spelling standard:** both variants follow the 1990 Orthographic Agreement (AO90); some Portuguese publishers still use the old spelling. Record the choice.
- Work folder `_pt\`; test prefix `<ABBR>PT_TEST`.
- Readme `LEIAME.txt` in the chosen variant, UTF-8 with BOM, CRLF.
- Non-ASCII path test: Documents shows as `Documentos`; user names with accents (`João`, `Usuário`).

## 2. Encoding and character set
- **Letters:** á à â ã é ê í ó ô õ ú ç and capitals Á À Â Ã É Ê Í Ó Ô Õ Ú Ç: 24 glyphs beyond ASCII, the same set in both variants. ü only for foreign names (Müller); AO90 removed it (AO90 Base XIV).
- **Symbols:** ª º (1º, nº, 1.º), quotation marks (section 7), em dash — for dialogue and asides, … (or three dots). Straight ASCII quotes and hyphens are acceptable fallbacks; decide once.

| Code page | Missing Portuguese letters (CP) |
|---|---|
| CP437 | ã õ Á À Â Ã Ê Í Ó Ô Õ Ú (has É Ç, ª º « ») |
| CP850 | none (replaces some box-drawing and Greek/math glyphs) |
| CP860 | none; keeps all CP437 box drawing |
| cp1252 | none; “ ” — … at 93 94 97 85 |
| ISO-8859-1 / -15 | none, but no “ ” — … (80-9F are controls) |
| Mac Roman | none |

- **Unicode engines:** as is; only atlas glyphs may be missing.
- **cp1252 / Latin-1 games:** every letter fits; check whether the code really uses cp1252 or Latin-1 before using “ ” — ….
- **DOS bitmap fonts:** CP860 is the natural mapping for a CP437-derived font. It keeps the CP437 lowercase accents and adds 84 ã, 94 õ, 8E Ã, 99 Õ, 86 Á, 8F Â, 91 À, 89 Ê, 8B Í, 9F Ó, 8C Ô, 96 Ú (CP). MS-DOS paired 860 with Portugal; Brazil ran 850 or 437 (MSDOS). Otherwise map into free slots, preferring cp1252 codes so the text files stay readable.
- **Code page instead of CP_ACP:** pass 1252 (or 28591) explicitly (Divine Divinity, ToEE). CP_ACP works on Brazilian or Portuguese Windows and breaks on other locales or with the UTF-8 beta option.
- **Traps:**
  - C-locale toupper leaves accents lowercase ("ESPADA MáGICA"); `sub 0x20` works for Latin-1 (á E1 → Á C1) but garbles CP437 and custom codes.
  - Byte-counted limits: an accented letter is 1 byte in cp1252/CP850, 2 in UTF-8.
  - One-byte initials collide: Cavaleiro/Clérigo both become "C".
  - Keyboards: ABNT2 (Brazil) and the Portuguese layout have a ç key and dead keys ´ ` ~ ^ ¨ (KBD). Games reading scancodes or WM_KEYDOWN never see composed letters; only WM_CHAR, or DOS `KEYB BR` / `KEYB PO`, produce á or ç.

## 3. Fonts and glyphs
- **High resolution and images:** Noto Sans / Noto Serif, Source Sans 3, PT Sans / PT Serif, Fira Sans cover the full set and the typographic punctuation.
- **Small pixel sizes:** draw the extra glyphs by hand in the game's style (same cell, stroke, shadow); many free pixel fonts are ASCII-only. GNU Unifont covers everything at 8x16.
- **Compose when slots are scarce:** base letter plus an overlay (´ ` ^ ~ ¸) at a per-letter offset.
- **Accented capitals need headroom; ç needs a descender row.** In order of preference:
  1. Shorten all capitals by one pixel so marks fit.
  2. Squeeze the mark to one pixel high, or let it touch the letter.
  3. Raise the line height and fix everything positioned from it (EoB1).
  4. Last resort: no accents on capitals in ALL-CAPS UI only, never in running text and never on lowercase; document it in the readme and glossary.
- **Metrics:** after any ascent/descent change, check cedillas and capital marks (HoMM6).

## 4. Layout
- **Length:** running text about 20-30% longer than English (VEND: 25-30%); short labels far more. Allow +100-200% up to 10 characters, +30% over 70 (IBM; full table in notes.md). Relocation is the normal path, in-place replacement the exception (core injection.md); tail-shared strings rarely survive (MASCULINO / FEMININO).
- **Wrap:** space-based wrapping works; no inserted break spaces.
- **Hyphens:** compounds and enclitic pronouns contain hyphens (guarda-chuva, dá-lo, encontrá-lo-ás). AO90 repeats the hyphen at the start of the next line (guarda- / -chuva; AO90 Base XX 6.º); engines don't, so do not break at hyphens.
- **Non-breaking spaces** (before units, after short words o, a, e) are optional, only if font and wrap handle U+00A0.
- **Abbreviations** for tight fields, keeping accents (MS-BR): Nív., Máx., Mín., Qtd.; house choices Pts., Atq., Def. Hit/magic points PV / PM, or HP / MP (common in pt-BR games); experience XP (not Exp.; PE is a D&D coin). One abbreviation per word in the glossary.
- **Subtitles:** ≤2 lines of 42 characters, bottom-heavy; 17 cps adults, 13 children. Never split article/noun, noun/adjective, first name/surname, verb/auxiliary, verb/pronoun or negation (pt-BR: nor a verb from its preposition). Dual speakers, italics and numbers: notes.md (NF-BR, NF-PT).
- **Numbers, dates** (only where the engine formats them; CLDR unless noted):

| Item | pt-BR | pt-PT |
|---|---|---|
| Number | 1.234,5 | 1234,5 / 12 345,5 (U+00A0; no grouping for 4 digits; never a dot: NF-PT, EU) |
| Currency | R$ 1.234,56 | 1234,56 € |
| Percent | 50% | 50% (EU writes 15 %) |
| Short date | dd/MM/y | dd/MM/yy |
| Long date | 5 de dezembro de 2026 | same |
| Time | 18:30 | 18:30; prose 18h30, às 5h50 |
| Ordinals | 1º, 1ª (period obsolete: CIB) | 1.º, 1.ª, n.º (CIB, MS-PT, EU) |
| Units (subtitles) | 5km, 1h, 3% | 6 km, 5 °C |

- Dates are D/M/Y (03/04/1999 is 3 April); month and weekday names lowercase (AO90 Base XIX).

## 5. Register and voice
- **Forms:** tu (close); você (pt-BR default; can sound distant or rude in pt-PT direct address); o senhor / a senhora (formal, 3rd-person verb); Vossa Majestade; pt-PT formal speech often drops the pronoun ("Deseja algo?"); vós (archaic plural, "vós sois": royalty, gods, oaths, old-style fantasy). Plural "you" is vocês in both.
- **Character sheet fields:** gender (or "unknown"), address form toward the player (tu / você / o senhor / vós), own formality, quirks. No gendered self-agreement, coarse slang or vós without evidence. A wrong gender changes every self-referring adjective (cansado/cansada, obrigado/obrigada); a wrong address form changes every verb and possessive.
- **An NPC addresses the player the same way in every line** unless the story changes it. Switching means every verb, possessive and clitic (tu tens / teu / te ↔ você tem / seu / o, lhe).
- **UI and system text:** pt-BR uses você-forms ("Escolha uma classe"). pt-PT games and platforms use tu ("Podes guardar…": PS; "Prime Enter para ativares": MC). MS-PT's pronoun-less 3rd person ("Não pode guardar aqui") is house style for software. Record the choice.
- **Dialogue:** Netflix BR accepts você and tu; né / pra / tá only in very informal speech (NF-BR). Avoid pt-BR "gerundismo" ("vamos estar enviando" → "enviaremos") (MS-BR).
- **pt-BR "seu"** is ambiguous (your/his); use dele / dela when it matters.
- **Characters keep the gender the original gives them.** Player-gender lines get one string per gender (cansado/cansada, bem-vindo/bem-vinda, obrigado/obrigada); add a gender token in the patch if the engine has none. Where English leaves gender open (cousin, friend, sibling, singular they), decide in Portuguese from the scene and record it; no neutral rewording, slash forms or neopronouns by default.

## 6. Runtime-assembled text
- **Agreement:** "%s está quebrado" fails for a feminine item (a espada está quebrada); articles (o/a/os/as), adjectives and participles follow the inserted noun.
- **Contractions:** de+o=do, em+a=na, a+o=ao, a+a=à, por+o=pelo; "Você entrou em %s" needs the gender (no castelo / na torre).
- **Plurals (CLDR):** pt-BR "one" is 0 and 1 (and 1.5): "0 moeda"; pt-PT only exactly 1: "0 moedas". Both have "many" for exact millions: "1 milhão de moedas". Ordinal category: "other" only. With ICU MessageFormat put `select` (gender) outermost, `plural` inside, a whole sentence in each branch (ICU, MOZ). Otherwise singular/plural keys or "Moedas: %d".
- **Clitic placement differs by variant:** pt-BR "%s te dá", pt-PT "%s dá-te"; after não, que and wh-words both use proclisis (não me dá); pt-PT formal keeps mesoclisis (dar-te-ei). Templates need per-variant text.
- **Word order:** Long Sword → Espada Longa; Sword of Fire → Espada de Fogo; Raistlin's Staff → Cajado de Raistlin. Reorder name + noun concatenations.
- **"it"** takes the Portuguese noun's gender (a espada → ela), not English's.
- **Lists:** "A, B e C", only when every item is translated.
- **Strategy:** tags `m/f/mp/fp` on item and name tables, variables `{o}` `{do}` `{ao}` `{pelo}` `{-o/-a}` resolved at draw time, whole-sentence keys; never rephrase to dodge agreement.

## 7. Terms and conventions
| Concept | pt-BR | pt-PT |
|---|---|---|
| informal "you" | você tem, seu | tu tens, teu |
| progressive | estou fazendo | estou a fazer |
| clitic, plain clause | me dá, se levanta | dá-me, levanta-se |
| Settings / Controls | Configurações / Controles | Definições / Controlos |
| Save / Saved data | Salvar / Dados salvos | Guardar (gravar is dated) / Dados guardados |
| Load / Loading… | Carregar / Carregando… | Carregar / A carregar… |
| Delete | Excluir (Apagar, Remover) | Eliminar |
| Upload / Download | Enviar, Fazer upload / Baixar | Carregar, Enviar / Transferir |
| Screen / Screenshot | tela / Captura de tela | ecrã / Captura de ecrã |
| file / user / password | arquivo / usuário / senha | ficheiro / utilizador / palavra-passe |
| Mouse / Controller / Console | mouse / Controle / o console | rato / Comando / a consola |
| Achievements | Conquistas | Proezas (Steam) |
| access / share / app | acessar / compartilhar / aplicativo | aceder / partilhar / aplicação |
| registration / team | registro / time, equipe | registo / equipa |
| fact / contact | fato / contato | facto / contacto (fato = suit) |
| accents | gênero, Antônio, econômico | género, António, económico |
| girl | garota, moça | rapariga (vulgar in BR: PRI) |

Same in both: Opções, Continuar, Sair do jogo, Voltar ao jogo, Inventário (sources per row in notes.md).
- **UI forms (MS-BR, MS-PT; check against games before adopting):** buttons in the infinitive (Abrir, Salvar/Guardar); instructions in the imperative (pt-PT games: "Abre o ficheiro"); pt-PT progress a + infinitive ("A guardar…"); errors "Falha ao + infinitive" (both), "Não é possível…" (BR), "Erro ao…" (PT), no Please/Sorry; lowercase after a colon. Labels may keep the source's capitals (MS-PT "Guardar Como"); sentences, dialogue and messages use sentence case, not English Title Case.
- **Quotes:** pt-BR “ ” then ‘ ’ (CLDR, NF-BR). pt-PT print « » then “ ” then ‘ ’ (CLDR, EU); NF-PT " " / ' '; MS-PT “ ”. Choose once per title.
- **D&D 5e exists only in pt-BR**, with two official vocabularies: Galápagos (from 2018, again from 2025) and Wizards in-house 2022-2024 (Ordeiro e bom, Pequenino, Salvaguarda) (DND). Pick one per series and never mix; for pt-PT adapt the spelling (Bónus, not Bônus). Abbreviations FOR DES CON INT SAB CAR, CA, PV, CD, ND, coins PC PP PE PO PL; XP stays XP.
- **Real usage:** official Portuguese releases (terminology only); Brazilian romhacking communities PO.B.R.E and FURT (license rule of core translation.md).
- **False friends** (FF): actually ≠ atualmente (na verdade), eventually ≠ eventualmente (por fim), pretend ≠ pretender (fingir), library ≠ livraria (biblioteca), push ≠ puxar (empurrar: breaks lever puzzles), parents ≠ parentes, sensible ≠ sensível, college; realize = perceber when it means "notice" (but "realizar um sonho" is correct).
- **Short-word traps:** Save → Salvar also means rescue; Open → Aberto (shop sign) vs Abrir; Space key vs espaço sideral; "OK" → "Normal"; compass E/N/S/W → BR L/N/S/O, PT E/N/S/O; a general-goods Plate is prato.
- **Hotkeys:** from the translated label (Sair → S, Opções → O), unique per menu, never accented letters (Ç, Ã are not key letters: MS-BR, MS-PT); hard-coded keys shown as "[Q] Sair".
- **Typed answers:** if the compare can be hooked, accept English and Portuguese, case- and accent-insensitive; otherwise show the keyword, "o prefeito (MAYOR)", and say to type it in English.

## 8. Review lints
```
\b(ecrãs?|ficheiros?|utilizador(es)?|telemóve(l|is)|comboios?|autocarros?|facto|contactos?|receção|género|António|rapariga)\b   pt-PT words in pt-BR
\bequipa\b                                                  pt-PT noun in pt-BR (review: also the verb equipar)
\b(estou|estás|está|estamos|estão|estava|estavam|ando|anda|fica)\s+a\s+\w+[aei]r\b   estar a + infinitive in pt-BR
\b(tens|estás|podes|queres|és)\b                            tu-verbs where the sheet says você
\b(arquivos?|usuários?|celular(es)?|trem|ônibus|contatos?|recepção|gênero|econômico|Antônio|Configurações)\b   pt-BR words in pt-PT
\b(tela|fato|rato)\b                                        review: canvas / suit / animal outside UI
\b(estou|estás|está|estamos|estão|estava|estavam|anda|fica)\s+(?!quando|mundo|segundo|fundo)\w+ndo\b   gerund progressive in pt-PT (adverbial gerund is fine)
^(Me|Te|Lhe|Nos|Vos)\s                                      sentence-initial clitic in pt-PT ("Se" excluded: usually "if")
\b(y|pero|muy|también|usted|hechizo|ahora)\b|[ñ¿¡]|\w+ción\b|(?<![-\w])(el|los)\b   Spanish drift (skip tokens; not fazê-los, El-Rei)
\b(voce|nao|entao|tambem|possivel)\b|\w+(cao|coes)\b         missing accents (many hits = ASCII fallback in the pipeline)
\b(do|da|dos|das|no|na|nos|nas|ao|aos|à|às|pelo|pela|num|numa|dum|duma) %s   fused article before a slot
%s (está|estão|foi|foram|é|são) \w+(o|a|os|as)\b             gendered adjective after a slot
\b(Obrigad[oa]|cansad[oa]|grat[oa]|sozinh[oa]|pront[oa])\b    self-agreement: check against the speaker's gender
\b(acção|óptim\w*|actua(l|is)|direcção)\b|\b(idéia|vôo|freqüente)\b   pre-AO90 spelling (if the sheet chose AO90)
```
Also: tu and você in one speaker's lines; você in direct address where the sheet says tu or o senhor; a section 7 false-friend pair in one unit (actually/atualmente, push/pux-...); one term abbreviated two ways (FOR vs FRÇ); a reviewer turning one variant into the other (ecrã → tela).

## 9. Drawn-text checks in tests
- **Lost or garbled accents:** compare NFC-normalized text character by character; any difference in the count of accented letters per string between translation and drawn.txt fails. Look for a dropped mark (ã as a, ç as c), a replacement glyph (?, box, blank), letters the code page lacks (section 2).
- **Mojibake:** `Ã£ Ã§ Ã© Ãµ` (UTF-8 read as cp1252); box-drawing characters where accents belong (cp1252 read as CP437/850).
- **Clipped marks:** zoom into the top and bottom rows of the cell for É Á Ã Õ Ê and the cedilla of Ç in single-line labels, buttons, tight list rows and highlighted rows.
- **Glyph test string** in every font and size: `ÁÀÂÃÉÊÍÓÔÕÚÇ áàâãéêíóôõúç`.
- **Uppercasing:** all-caps headings and names keep accented capitals.
- **Truncation:** strings drawn shorter than the translation; longest string per box and longest names in templates.
- **Typed input** with accented letters through WM_CHAR / SDL text input: accepted, stored, drawn.
- **Both variants** if both ship.

## 10. Release checklist additions
- [ ] Every font and size, small fonts included, passes the section 9 checks (letters, capitals, ª º « » “ ” if used).
- [ ] Typed input accepts accented letters, or the patch accepts unaccented spellings and the readme says so.
- [ ] Hotkeys from translated labels, unique per menu, no accented key letters.
- [ ] Readme `LEIAME.txt` (ASCII name) in UTF-8 with BOM, CRLF; states pt-BR, pt-PT or both (and how to choose) and the spelling standard. Accented names inside the zip only as UTF-8 with the UTF-8 flag, never cp1252/cp850 names with it.
- [ ] VERSIONINFO 0x0416 or 0x0816.
- [ ] Non-ASCII path test with `Documentos` and an accented user name; save-folder names stay English (BG2EE).
- [ ] Font credits and OFL.txt included.
