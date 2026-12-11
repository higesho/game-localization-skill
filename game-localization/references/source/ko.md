# Korean as the source language

Notes for translating a game **from Korean** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Encodings to try, by era**
  - Windows games for the Korean market: **CP949** (Unified Hangul Code), a superset of EUC-KR. KS X 1001 syllables use lead and trail bytes A1–FE (Hangul at B0A1–C8FE); the 8,822 extra syllables use lead 81–C6 with trail 41–5A, 61–7A, 81–FE, so **trail bytes can look like ASCII letters** (UMAP). Byte-level ASCII searches and case conversion corrupt such text.
  - Older and DOS-era software may use **Johab** (code page 1361): syllables at lead 88–D3, trail 41–7E and 81–FD, including 0x5C (UMAP, WP-KSX). A file that is not valid CP949 but decodes as Johab is a strong hint.
  - Modern engines: UTF-8 (Hangul syllables are 3 bytes, EA B0 80 – ED 9E A3) or UTF-16LE (second byte AC–D7).
- **Byte patterns for common UI words** (search for these to locate string tables):

| Word | CP949 | UTF-8 | UTF-16LE | Johab |
|---|---|---|---|---|
| 게임 (game) | B0 D4 C0 D3 | EA B2 8C EC 9E 84 | 8C AC 84 C7 | 89 41 B7 B1 |
| 저장 (save) | C0 FA C0 E5 | EC A0 80 EC 9E A5 | 00 C8 A5 C7 | B8 E1 B8 77 |
| 확인 (OK) | C8 AE C0 CE | ED 99 95 EC 9D B8 | 55 D6 78 C7 | D1 C2 B7 A5 |

- **A text path limited to EUC-KR** may hold missing syllables as 8-byte filler sequences (A4 D4 + three jamo codes) (WP-KSX); decode them by composing the jamo, or they appear as four separate jamo.
- **Fonts in the original**: Korean bitmap fonts are typically full-width cells for Hangul with half-width cells for ASCII (16×16 next to 8×16 is the classic DOS-era pairing); some old renderers composed syllables from jamo pieces instead of storing every syllable. Windows games often draw through GDI with system fonts (Gulim, Dotum, Batang, Malgun Gothic), which you cannot redistribute.
- **Lengths in bytes**: name and label fields are often sized for 2 bytes per syllable (CP949). A field of 12 bytes is 6 Korean syllables but 12 Latin letters; check whether target text fits the byte limit, not the visual box.

## What Korean does not mark (the translator must decide)
- **Subject and object are often dropped** when clear from context (MS-KO notes Korean omits pronouns that English needs). Recover who does what from the scene, speaker and speech level.
- **Number**: nouns do not inflect; plural 들 is optional and often absent (MS-KO). "검을 얻었다" may be one sword or several.
- **Definiteness**: no articles. Choose a/the from context.
- **Gender**: verbs and adjectives do not agree with gender; third-person pronouns are rare in speech. Gender usually comes from names, kinship terms and the speaker's own address terms. Targets that mark gender (pt, fr, es, it, de, ru, pl) need a decision per character; record it in the character sheet.
- **Tense and aspect** are marked, but reported and evidential nuances (-더라, -대, -네) may have no single target equivalent.

## What Korean marks that targets may lose
- **Speech levels** on every sentence ending (하십시오체 -ㅂ니다, 해요체, 해체 반말, 하게체, 하오체, 해라체; WP-SL) and the **honorific -시-** on verbs whose subject is respected. They encode age, status and closeness; English loses them unless rendered through word choice, titles or tone. Languages with T/V distinction (fr, de, ru, pl, tr, es, it, pt) can map part of it; decide the mapping per relationship and record it.
- **Kinship and address terms** used beyond family: 형/오빠 ("older brother" as said by a male / female speaker), 누나/언니, 선배, 아저씨, 이모. They show the speaker's gender and relative age. Translate by function (name, nickname, "boss", nothing), not literally.
- **우리** ("our") where English says "my" (우리 엄마 = my mom).
- **Sentence-final nuance**: -네(요) (discovery), -군(요), -지(요) (seeking agreement), -거든(요) (explaining). Usually rendered by tone, not words.

## Layout assumptions that break
- **Korean is compact.** UI strings and subtitles are short (Netflix allows 16 Korean characters per line where Latin-script languages get about 42; NF-KO). English, German, Russian and Portuguese translations often need much more width: plan relocation and box widening from the start.
- **Fixed full-width cells**: menus laid out on a grid of full-width cells leave no room for proportional Latin text that is longer; widths computed as "characters × cell" break with proportional fonts.
- **Word spaces exist** (KLREQ), so space-based wrap usually works for Latin targets; but games that wrap between any two syllables (CSS `word-break: normal` style; CSS) may break Latin words mid-word. Check which wrap the game uses.
- **Particles glued to variables** in the source (`%s을(를)`, or code that picks 을/를 from the inserted word's final consonant). Remove that logic when the target has no particles, and replace it with the target's own agreement (gender, case, articles).
- **Vertical text and ruby** are rare in modern Korean games; Hanja glosses usually appear in parentheses.
- **Counters after numbers** (%d개, %d명) are built into strings; the target needs plural rules instead (CLDR: Korean has only the "other" plural category).

## Style features needing target equivalents
- **Register per character** (above). Write a character sheet for the target with each character's Korean speech level toward each listener.
- **Dialect** (사투리, e.g. Gyeongsang or Jeolla speech) marks origin or comedy; choose a target-language strategy (regional voice, rustic register) once per character.
- **Onomatopoeia and mimetic words** (의성어/의태어: 쾅, 두근두근, 살금살금) are frequent; translate as verbs or adverbs, or as the target's own sound words.
- **Wordplay** on homophones and Hanja roots; internet and gamer slang (ㅋㅋ, ㅎㅎ, abbreviations like ㄱㄱ, 겜); Konglish (핸드폰, 파이팅) whose English look-alikes mean something else.
- **Names**: family name first, usually one syllable, given name usually two. Romanize with **Revised Romanization** (MCST, 2000; only the 26 basic Latin letters, no diacritics; optional hyphen in given names: Hong Gil-dong) unless the game or the person has an established spelling (RR). Common surnames have traditional spellings (Kim, Lee, Park) that differ from strict RR (Gim, I, Bak); follow the established form. Foreign names written in Hangul (외래어 표기법) need to be traced back to the original spelling, not romanized from Hangul.

## Common LLM/MT misreadings
- Dropped subjects filled with the wrong person, especially across speaker turns.
- 반말 read as rudeness and rendered as insults; polite 해요체 rendered stiffly formal.
- Kinship terms translated literally ("older brother") for non-relatives.
- Homographs without Hanja: 배 (ship/pear/belly), 눈 (eye/snow), 말 (horse/speech), 사과 (apple/apology).
- 안 vs 못 (won't vs can't); double negatives in polite refusals.
- 너무 read as "too much" where it means "very" (positive).
- Names that are also words (하늘 "sky", 별 "star") translated instead of kept.
- Spacing errors in the source text causing misparses; abbreviated slang and initial-consonant shorthand (ㅇㅇ "yes", ㄴㄴ "no") left untranslated or misread.

## Sources
- UMAP — Unicode mapping tables CP949.TXT, KSC5601.TXT, JOHAB.TXT: https://www.unicode.org/Public/MAPPINGS/
- WP-KSX — Wikipedia, "KS X 1001": https://en.wikipedia.org/wiki/KS_X_1001
- MS-KO — Microsoft Korean Localization Style Guide (house style): https://aka.ms/korean-styleguide
- NF-KO — Netflix Korean Timed Text Style Guide (house style): https://partnerhelp.netflixstudios.com/hc/en-us/articles/216001127
- KLREQ — W3C, Requirements for Hangul Text Layout and Typography: https://www.w3.org/TR/klreq/
- CSS — W3C, CSS Text Module Level 3 (`word-break`): https://www.w3.org/TR/css-text-3/
- CLDR — Unicode CLDR plural rules: https://github.com/unicode-org/cldr-json
- WP-SL — Wikipedia, "Korean speech levels": https://en.wikipedia.org/wiki/Korean_speech_levels
- RR — Wikipedia, "Revised Romanization of Korean": https://en.wikipedia.org/wiki/Revised_Romanization_of_Korean
