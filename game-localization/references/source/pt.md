# Portuguese as the source language

Notes for translating a game **from Portuguese** (Brazil or Portugal) into other languages. Facts marked with a code come from the sources in `pt-localization/references/portuguese-notes.md` (codes MS-BR, MS-PT, CP, CLDR, PRI, STEAM, PS, MC, WES, DND, AO90, IBM) or the list at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Encodings to try:** Windows games: cp1252/Latin-1 (all letters fit); DOS games: CP850 (Brazil and Portugal), CP860 (Portugal) or CP437, which lacks ã õ and most accented capitals (CP; MS-DOS country table); modern engines: UTF-8 or UTF-16LE. Lowercase ç é ê á ó share bytes in CP437/850/860; ã õ and capitals differ.
- **Search patterns.** ASCII words (Salvar, Guardar, Opções → "Op") find most tables; the suffix **-ção/-ções** is very frequent and confirms the encoding:

| Text | cp1252 | CP850 | CP860 | UTF-8 |
|---|---|---|---|---|
| ã / õ | E3 / F5 | C6 / E4 | 84 / 94 | C3 A3 / C3 B5 |
| ç / Ç | E7 / C7 | 87 / 80 | 87 / 80 | C3 A7 / C3 87 |
| é / ê / á / ó | E9 EA E1 F3 | 82 88 A0 A2 | same as 850 | C3 A9, C3 AA, C3 A1, C3 B3 |
| Ação | 41 E7 E3 6F | 41 87 C6 6F | 41 87 84 6F | 41 C3 A7 C3 A3 6F |

- **Mojibake shapes:** UTF-8 read as cp1252 gives `Ã§` (ç), `Ã£` (ã), `Ãµ` (õ), `Ã©` (é), `Ãª` (ê), `Ã‡` (Ç): "AÃ§Ã£o" = Ação. CP850 read as cp1252 gives `‡Æo` for "ção". Decode twice if text went through such a round trip.
- **Accent-stripped text:** fonts without accents produce "Acao", "voce", "nao"; recover the letters for the glossary and names (*working practice*).
- **pt-BR or pt-PT?** Check folder/key names first (`pt_BR`, `pt-BR`, `brazilian` vs `pt_PT`, `pt`, `portuguese`) (STEAM). In the text: Salvar/tela/mouse/Configurações/Controles/Excluir/você (BR) vs Guardar/ecrã/rato/Definições/Controlos/Eliminar/tu (PT) (STEAM, PS, MC); "estou fazendo" (BR) vs "estou a fazer" (PT); "me dá" (BR) vs "dá-me" (PT); 1º (BR) vs 1.º (PT); Antônio/gênero (BR) vs António/género (PT) (AO90).
- **Engines in the market:** Brazilian studios report Unity 80%, Unreal 26%, Construct 7.8%, GameMaker 5.5%, Godot 5.5% (ABRA, 2023 survey). Expect CSV/JSON/PO string tables. RPG Maker and Ren'Py are common for Brazilian hobby and visual-novel projects *(unverified)*; Portugal's smaller scene uses the same engines *(unverified)*.
- **Original fonts:** Latin fonts with Latin-1 coverage; CJK, Cyrillic or Thai targets need new fonts and text paths, not a re-map.

## What Portuguese does not mark (the translator must decide)
- **Subject pronouns are often dropped**, more in pt-PT than pt-BR, where the pronoun is more often repeated (WP-PTG). "Saiu cedo" = he/she/you (você)/it left early.
- **Third-person verb forms are shared** by ele, ela, você, o senhor/a senhora and a gente ("a gente vai" = we go: PRI). A bare "Está cansado?" can be "Are you tired?" or "Is he tired?".
- **seu / sua** = his, her, its, their or your (você); speakers usually keep seu for "your" and use dele/dela for third person (UT-POSS), but written game text often does not.
- **Generic masculine:** "os jogadores", "bem-vindos", "todos" cover mixed or unknown groups; decide per scene in targets with gendered plurals.
- **se constructions and impersonal 3rd plural:** "Vende-se", "Abriram a porta" (someone opened the door); targets that need an agent must pick one.

## What Portuguese marks that targets may lose
- **Gender on adjectives and participles:** "Estou cansada", "Obrigada" (said by a woman), "sou o novo/a nova capitão/capitã" tell you the speaker's or listener's gender. Record it in the character sheet; English, Japanese, Chinese and Korean drop it unless the target shows it elsewhere.
- **Player-gender variants:** pairs (bem-vindo/bem-vinda) or markers (`o(a)`, `{o|a}`, `@`); keep the mechanism working even where the target text is the same.
- **Address form:** você (default in pt-BR, MS-BR), tu (pt-PT games and platforms, PS, MC; also regional pt-BR), o senhor/a senhora (respect, age), vós (archaic or royal speech *(unverified)*). In pt-PT a pronoun-less 3rd person ("Pode entrar") is polite distance (MS-PT). Map each pair of characters to the target's honorific or T/V system; a switch from o senhor to você/tu is often a plot point.
- **Diminutives and augmentatives** (-inho, -zinho, -ão, -aço: "cafezinho", "amigão") carry affection, irony or size, not only "small/big".
- **Personal (inflected) infinitive:** "É melhor voltarmos" (we should go back) marks the subject on the infinitive (WP-PTG); English needs a pronoun.

## Layout assumptions that break
- **Length:** Portuguese is usually 20–30% longer than English (IBM; vendor estimates), so English usually fits; German may still overflow; CJK is shorter but needs larger glyphs.
- **Spaces:** wraps assume spaces between words; CJK and Thai targets need their own break rules.
- **Fixed one-byte cells:** DOS-era text assumes one byte per character; CJK needs double-byte or UTF-8 paths and wider cells.
- **Accented capitals** (Ã É Ô) were budgeted as taller glyphs; target fonts may have a different line height *(working practice)*.
- **Numbers and dates:** 1.234,5 (BR), 1234,5 / 12 345,5 (PT), dd/MM, 18h30 (CLDR). A number parsed from text may break with another separator.
- **Dialogue dash "—"** and « » quotes (pt-PT) need the target's conventions.

## Style features that need equivalents
- **Regional speech:** carioca, paulista, nordestino, gaúcho (tu + 3rd-person verb, "bah", "tchê"), mineiro ("uai", "trem" = thing); pt-PT Lisbon vs northern speech *(dialect markers unverified)*. Map to the target's own regional or social speech, not a stereotype.
- **Gírias and informal spelling:** pra, tá, né, cê, vc, blz, mano, cara, "kkkk"/"rsrs" (laughter); render the register, not word by word.
- **Gerundismo** ("vou estar verificando", MS-BR) marks call-center or bureaucratic speech when used on purpose; keep the joke in the target.
- **Humor and memes:** Brazilian internet humor, puns, rhymes in riddles; rewrite rather than translate.
- **Nicknames:** -inho/-zinho names (Joãozinho), Zé, Seu/Dona + name ("Seu Madruga" style: Seu = Mr., not "your") *(working practice)*.
- **RPG vocabulary:** pt-BR D&D terms such as PV, CA, Salvaguarda, Ladino, Pequenino (DND, FVTT); community games often keep HP/XP in English (WES). Map to the target's established terms, not back-translations.

## Common LLM/MT misreadings of Portuguese
- **Dropped or 3rd-person subject guessed wrong:** você read as he/she; "a gente" read as "the people" instead of "we" (PRI).
- **seu** given the wrong owner, or "Seu João" read as "your João".
- **Gender guessed wrong:** models default to "he"; check participles and adjectives for the speaker's gender.
- **False friends to English:** atualmente (currently, not actually), pretender (intend), livraria (bookshop), parentes (relatives), puxar (pull, not push), eventualmente (occasionally), sensível (sensitive) (TM-EN).
- **Spanish contamination:** models trained mostly on Spanish misread esquisito (strange, not exquisite), oficina (workshop), borracha (eraser/rubber), polvo (octopus), apelido (nickname, not surname), rato (mouse in pt-PT, not "a while") (TM-ES).
- **Variant mix-ups:** rapariga = girl in pt-PT but a sex worker in Brazilian regional use (PRI); rato vs mouse, ecrã vs tela, comboio vs trem *(last pair unverified)*; pt-PT "estar a + infinitive" read as purpose ("to").
- **Clitics and mesoclisis:** "dir-te-ei" (I will tell you), "fá-lo-ia" read as garbage or names; "lhe" = to him/her/you.

## Sources (in addition to portuguese-notes.md)
| Short | Source |
|---|---|
| ABRA | Abragames, Brazilian Game Industry survey 2023, summarized at https://gamedevreports.substack.com/p/abra-games-brazilian-gaming-industry |
| WP-PTG | Wikipedia, "Portuguese grammar" — https://en.wikipedia.org/wiki/Portuguese_grammar |
| UT-POSS | UT Austin, Português: Possessive Pronouns — https://laits.utexas.edu/orkelm/port/reading/possess.html |
| PRI | Priberam, "gente", "rapariga" — https://dicionario.priberam.org/gente |
| TM-EN | Toda Matéria, falsos cognatos em inglês — https://www.todamateria.com.br/falsos-cognatos-no-ingles-false-friends/ |
| TM-ES | Toda Matéria, falsos cognatos em espanhol — https://www.todamateria.com.br/falsos-cognatos-no-espanhol-falsos-amigos/ |
