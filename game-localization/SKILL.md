---
name: game-localization
description: Build, test and release translation patches for PC games between any two of 15 languages (English, Japanese, Portuguese, Korean, Traditional and Simplified Chinese, German, French, Italian, Russian, Spanish, Polish, Turkish, Arabic, Hindi). Covers DOS/DOSBox, native Windows and newer engines (Unity, Unreal, Infinity EE, Electron...): engine identification, injection methods, encodings and fonts, right-to-left and Indic shaping, line breaking and text expansion, grammar of runtime-assembled text, LLM translation with glossaries and character sheets, bilingual review, test harnesses, pre-release checks and player bug reports. Use for any request to translate or localize a game, make or fix a translation patch, or re-release one, e.g. "translate this game into X", "fan translation", "日本語化", "日本語化パッチ", "한국어 패치", "한글화", "汉化", "漢化", "русификация", "spolszczenie", "Türkçe yama", "تعريب الألعاب", "ترجمة الألعاب", "गेम का हिंदी अनुवाद", "हिंदी पैच", "tradução de jogo", "traducción de juegos", "traduction de jeu", "Übersetzung", "traduzione".
---

# Game Localization Patch Skill

Procedures, decisions and pitfalls for turning a PC game from one language into another with a patch. The skill is split in three parts:

- **core** (`references/core/`): engine-level work that does not depend on the languages: finding text, injecting it, encodings and fonts as a method, the translation pipeline, review, testing, release.
- **source notes** (`references/source/<src>.md`): what the source language does and does not mark, how its games store text, and how translators misread it.
- **target guide** (`references/target/<tgt>/guide.md` + `notes.md`): what the target language needs: character set, fonts, layout and line breaking, register, grammar around placeholders, terms, lints, release items.

The cases cited in parentheses (game titles) all come from patches that translated about 250 English PC games into Japanese. The engine lessons carry over to every pair; the language lessons were moved into target/ja.

## Step 0: identify the languages
1. Identify the **source** language (the language of the text you will extract, not necessarily the game's original) and the **target** language and variant (e.g. pt-BR or pt-PT, es-ES or es-419).
2. Read `references/source/<src>.md` and `references/target/<tgt>/guide.md` **before planning**. Read `references/target/<tgt>/notes.md` when deciding terms, formats and conventions.
3. If the target folder does not exist yet, create it first from `references/target/_template.md` (sections 1-10 and a sourced notes.md), then continue.
4. Record the pair, the variant and the decisions in the project's `notes.md` and style sheet.

| Code | Language | Source notes | Target folder |
|---|---|---|---|
| en | English | source/en.md | target/en/ |
| ja | Japanese | source/ja.md | target/ja/ |
| pt | Portuguese (pt-BR, pt-PT) | source/pt.md | target/pt/ |
| ko | Korean | source/ko.md | target/ko/ |
| zh-hant | Traditional Chinese | source/zh-hant.md | target/zh-hant/ |
| zh-hans | Simplified Chinese | source/zh-hans.md | target/zh-hans/ |
| de | German | source/de.md | target/de/ |
| fr | French | source/fr.md | target/fr/ |
| it | Italian | source/it.md | target/it/ |
| ru | Russian | source/ru.md | target/ru/ |
| es | Spanish (es-ES, es-419) | source/es.md | target/es/ |
| pl | Polish | source/pl.md | target/pl/ |
| tr | Turkish | source/tr.md | target/tr/ |
| ar | Arabic (MSA) | source/ar.md | target/ar/ |
| hi | Hindi (Devanagari) | source/hi.md | target/hi/ |

Where core says "the target guide, section N", it means the numbered section of `target/<tgt>/guide.md` (1 Scope and variants, 2 Encoding, 3 Fonts, 4 Layout, 5 Register and voice, 6 Runtime-assembled text, 7 Terms and conventions, 8 Review lints, 9 Drawn-text checks, 10 Release additions).

## Rules
1. **Never overwrite game files.** Removing the patch DLL or data must restore the original. Keep the translation outside the DLL as UTF-8 text the player can edit where possible. If the game has an override mechanism that needs no DLL, use it first.
2. **Ship no original program code or data.** Distribute images as diffs (XOR or similar) restored at runtime, or generate them at runtime.
3. **Draw distributed glyphs and text in images only with freely licensed fonts** (SIL OFL and similar; the target guide, section 3, names them). Bundle the license text and credit the fonts. No commercial fonts bundled with the OS or office software.
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (core/translation.md, "Strings that must not be translated").
5. **Keep every menu hotkey working.** Keys stay unique per menu and typeable on the target keyboard (target guide, section 7). Before release, press every key of every menu in the real game and take character creation to the end.
6. **Never print riddle answers outright.** Use multiple choice with misleading candidates and an "enter it yourself" option. Manual-lookup copy protection is the opposite: show the answer. If the retail build accepts any answer, do nothing; check the comparison code first.
7. **Write the target language the way its culture actually writes it.** Real usage in games, platform UIs, books and player communities of that culture comes first. Corporate style guides (Microsoft, Netflix...) are house style, not the culture; use them where they match real usage or for software-like UI. Do not flatten text into neutral wording or adopt inclusive-language forms as a default. Characters keep the gender and voice the original gives them; give per-gender strings where the target needs them (player gender, agreement). Unknown gender is recorded as unknown, not neutralized by default. Keep the target culture's own religious vocabulary (the name of its God, its rituals and set phrases) and its social-hierarchy words (caste) out of fictional faiths and classes, translate such content faithfully and add a content notice (core/translation.md, "Religious vocabulary in the target culture"; target guide, section 5).
8. **Choose the variant deliberately** where the target has several. Keep variant columns in the glossary, never mix variants or registers in one text, and state the variant in the readme.
9. **Treat text expansion and line breaking as first-class problems.** Give translators per-string limits, log overflow automatically, and prefer relocating strings over truncating them (core/encoding-fonts.md, 8-9).
10. **Review meaning before release.** Compare the translation with the source sentence by sentence, character sheet and glossary first (core/review.md). Format checks alone find no meaning errors.
11. **Do not interfere with the user's use of the PC.** During tests, do not bring the game to the foreground, move the real mouse, or go full screen. Inject input in the background and capture without stealing focus (core/testing.md). If foreground interaction is truly needed, ask first.
12. **Ship no test code.** Separate it with `#ifdef <PREFIX>_TEST` and enable it only in `build.bat test`. Give your own PE files a VERSIONINFO (author, release page URL, the target's language ID from the target guide, section 1). Leftover test code or a missing VERSIONINFO invites antivirus false positives.
13. **A proxy DLL must forward every export of the real system DLL** (winmm: 192). Generate them from the real DLL; never pick by hand.
14. **Write scripts containing backslashes with the file-writing tool.** Shell heredocs mangle `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
15. **Ask before downloading external files** such as fonts, mods and packages.
16. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and confirm that data sent to the server is identical to the original's.

## Overall flow

```
0 Languages and go/no-go → 1 Investigation → 2 Injection method → 3 Encoding, fonts, layout
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Test → 6 Pre-release checks → 7 Bug reports
```

Read only what the current stage needs.

| Stage | Files to read |
|---|---|
| 0 Languages | source/<src>.md, target/<tgt>/guide.md, target/<tgt>/notes.md |
| 0-1 Investigation, versions, engine identification | [core/investigation.md](references/core/investigation.md) |
| 2 Injection method | [core/injection.md](references/core/injection.md) |
| 3 Encoding, fonts, line breaking, expansion, RTL | [core/encoding-fonts.md](references/core/encoding-fonts.md) + target guide 2-4 |
| 4 Translation pipeline, runtime-assembled text | [core/translation.md](references/core/translation.md) + target guide 5-7 + source notes |
| 4b Bilingual review | [core/review.md](references/core/review.md) + target guide 8 |
| 5 Test harness | [core/testing.md](references/core/testing.md) + target guide 9 |
| 6-7 Pre-release checks, bug reports | [core/release.md](references/core/release.md) + target guide 10 |
| Cases by engine | [core/title-index.md](references/core/title-index.md) |
| New target language | [target/_template.md](references/target/_template.md) |

### 0. Go/no-go
- Confirm the target version: Steam, GOG, Epic, classic vs. new editions, fan patches and mods.
- Look in core/title-index.md for the same engine or sister titles. Translations from a sister title can be reused by exact source match.
- Look for official or community translations into the target language; use them for terms and respect their licenses.
- For games with online features, check the EULA (Rule 16).

### 1. Investigation
- Create a work folder inside the game folder (`_<tgt>\`, e.g. `_jp\`), laid out as `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Record findings in `notes.md`, one section per version.
- Identify the exe format (DOS: Watcom LE, Borland, EXEPACK, Turbo Pascal; Windows: 32/64-bit, ASLR, SteamStub, RTTI) and the engine.
- Find how text is stored and where the fonts live. Identify the drawing functions as a full set (draw, width, wrap, line break).
- Sweep every source of text: exe strings, data files, saves, maps, scripts, text baked into images.
- Check whether the fonts already hold the target's characters and which code page the text path assumes.

### 2-3. Choosing the method
1. Consider methods in this order: override without a DLL; file replacement through a proxy DLL; replacement at load time; replacement at draw time (translation looked up by a hash of the source text).
2. Choose the encoding from what the text path and fonts can carry, avoiding the game's control codes (core/encoding-fonts.md; the target guide, section 2, gives the usual choice). Freeze any custom mapping in a file.
3. Plan glyphs, wrap rules and expansion from the target guide, sections 3-4. Right-to-left targets (Arabic) also need shaping and wrap-then-reverse (core/encoding-fonts.md, 11); Indic targets (Hindi) need run-level shaping and cluster-safe wrapping (core/encoding-fonts.md, 12).

### 4. Translation
1. extract (with per-string length limits and context)
2. chunk (in dialogue order, with speakers)
3. Decide the glossary, proper nouns and the character sheet (gender, address forms, speech style as the target guide, section 5, requires) first with a stronger model, from evidence. Then translate the body in parallel with lightweight-model subagents, supplying the glossary, character sheet, style sheet and the relevant target-guide sections.
4. check_chunk (placeholders, tags, length, untranslated text, target lints)
5. merge (priority: fixes.json, then automatic fixes, then out)
6. postfix (term and spelling unification)
7. make_data / make_font
8. build
9. **Bilingual review** (core/review.md). Do not release on format checks alone.

For a series, share the term sheet across titles.

### 5. Testing
- **Acceptance evidence**: 0 untranslated strings, 0 format-check errors, 0 mismatches between the drawn-text log and the translation, 100% of the lines read in the bilingual review, and source/target pictures of the main screens side by side. For anything left over, write the count and the reason.
- Build the test version with a unique window title, input via shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation (target guide, section 9).
- After testing, restore cfg, saves, registry, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in core/release.md plus the target guide, section 10. Distribution itself is out of scope.

### 7. Bug reports
- Try to reproduce first. Even if it does not reproduce, fix it if the cause makes sense. Suspect the reporter's environment (version, mods, settings, non-ASCII paths, DLC, system code page).
- After fixing, look sideways for the same cause: other patches with the same engine or encoding, and every instance of the same code pattern.
- Add generalizable lessons to this skill: engine and process lessons to core, language lessons to the target guide or source notes.
