# Target guide template

Every target language gets a folder `references/target/<code>/` with two files:

- `guide.md`: what a translator and a patch builder must do differently for this target. Working rules, ≤ ~20 KB.
- `notes.md`: sourced facts the guide relies on, with a source table. ≤ ~15 KB.

Sizes are bytes in UTF-8: accented letters cost 2 bytes and non-Latin scripts 2-3 bytes per character, so examples in the target language count more than they look.

The core references (`references/core/*.md`) point into the guide by **section number and name**, e.g. "target guide, section 4 (Layout)". Keep the numbering and headings below exactly, even when a section is short. If a section does not apply, keep the heading and write one line saying why (e.g. "6. ... — no grammatical gender; only the plural note applies").

`references/target/ja/` is the worked example: read it before writing a new one.

## Rules for writing a guide
- English, UTF-8 without BOM, LF line endings. Target-language examples are fine; give the meaning in English when it is not obvious.
- Write rules, not essays: one bullet per decision, the reason in a clause, a case in parentheses where one exists (game title or source code from notes.md).
- **Follow the target culture.** Describe how the language is actually written in games, platform UIs, books and player communities of that culture. Corporate style guides (Microsoft, Netflix, Apple...) are house style; list them in notes.md and say where real usage differs. Do not recommend flattening text into neutral wording or inclusive-language forms as a default; characters keep their gender and voice; give per-gender strings where the language needs them.
- Do not repeat core content (injection, hooks, harness, pipeline). Only add what is specific to this target, and refer to core files by name.
- Every factual claim that is not plain working practice gets a source code from notes.md in parentheses, e.g. "(CLDR)", "(JLReq)".
- Cover every variant the guide supports (zh-Hans/zh-Hant are separate targets; pt-BR/pt-PT and es-ES/es-419 are variants of one target, treated equally) and say which is the default.

## Section list (fixed)

```
# <Language> as the target language

<2-4 lines: what this guide covers, which variant is the default, link to notes.md>

## 1. Scope and variants
## 2. Encoding and character set
## 3. Fonts and glyphs
## 4. Layout
## 5. Register and voice
## 6. Runtime-assembled text
## 7. Terms and conventions
## 8. Review lints
## 9. Drawn-text checks in tests
## 10. Release checklist additions
```

What goes in each:

1. **Scope and variants**: language tag(s) and Windows LANGID(s) (for VERSIONINFO), Steam language API name, the variant choice and how to record it, the work-folder suffix (e.g. `_jp\`), the readme file name and language, the localized name of the Documents folder (for the non-ASCII path test).
2. **Encoding and character set**: the full character set to plan for (letters incl. capitals, punctuation, symbols); legacy code pages (DOS, Windows, Mac) with what each lacks; the recommended scheme per game type (Unicode engine / Windows ANSI / DOS bitmap font) with concrete byte ranges; the code page to pass instead of CP_ACP; known traps (bytes that collide with ASCII syntax, case mapping, normalization, characters missing from common tables).
3. **Fonts and glyphs**: free-licensed fonts by pixel size (8 px, 12-16 px, high-resolution), coverage gaps and where to fill them, glyph construction notes (diacritics above capitals, descenders, wide vs. half-width cells, stroke weight), metrics traps.
4. **Layout**: typical length ratio vs. English (and other common sources) for running text and short labels; where lines may and may not break (forbidden line starts/ends, unbreakable runs, hyphenation, non-breaking spaces); subtitle line length and reading speed; numbers, decimal and grouping separators, dates, times, currency, units, ordinals (CLDR patterns). Say what to do when the engine formats these itself.
5. **Register and voice**: address forms (T/V, honorifics, how the player is addressed by UI and by NPCs), what the character sheet must record for this language (self-reference, endings, gendered forms), narration and protagonist-party register, period or fantasy speech, dialects, how source registers map (with the source notes). Where the culture has a majority religion, a subsection on keeping its vocabulary out of fictional faiths, with term pairs (core/translation.md, "Religious vocabulary in the target culture"; model: target/ar).
6. **Runtime-assembled text**: grammar that breaks around placeholders (word order, gender and number agreement, cases, articles, contractions, particles, counters), CLDR plural categories, list joining, possessives, name + title order; the preferred fix for each pattern in this language (template variants, tags on nouns, rephrasing).
7. **Terms and conventions**: standard game and UI terms (table: English → target, with source), genre terms (RPG stats, D&D if relevant), how loanwords and proper nouns are rendered, capitalization rules, punctuation and quotation marks, spaces before punctuation, abbreviations, hotkey conventions (which characters can be keys).
8. **Review lints**: a list of regexes (Python `re` syntax, in a code block) with one line each on what they catch: wrong punctuation or spacing, variant/neighbour-language drift, leftover source, forbidden forms, register mixing, gender mismatches against the character sheet. These feed check_chunk.py and the `Note:` lines in review jobs.
9. **Drawn-text checks in tests**: what garbling looks like in this script (typical mojibake patterns, dropped diacritics, tofu, split characters), which screens show it first, what to compare in drawn.txt.
10. **Release checklist additions**: items to add to core/release.md for this target (readme encoding and name, zip name encoding, input/IME or keyboard layout tests, locale-specific path or system-locale tests, font credits).

## notes.md format
Model: `references/target/ja/notes.md`.

```
# <Language> target notes (sourced)

<1-3 lines: purpose; marking policy (facts carry a source code; *unverified* marks common knowledge)>
<Policy paragraph: follow the target culture; corporate guides are house style>

## <topic sections, e.g. Line breaking / Locale formats / Encodings / Style guides vs. games / Game terms>
- Facts, each with a source code in parentheses. Tables where it helps.

## Not yet confirmed
- Items used in guide.md that no source checked here states.

## Sources
| Code | Source |
|---|---|
| CLDR | Unicode CLDR JSON ... — URL |
```

- Prefer primary sources: standards bodies, CLDR, Unicode mapping tables, language academies, official platform strings, games shipped in that language, dictionaries. Community-translated game files (Minecraft, Wesnoth) count as real usage.
- When sources disagree, give both and say which the guide follows.
- Do not quote long passages; paraphrase with the code.
