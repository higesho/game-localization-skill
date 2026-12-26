# Translation pipeline

Titles in parentheses are cases from English-to-Japanese work. Language-specific rules (register, terms, punctuation, grammar around placeholders) come from the target guide; what the source leaves unmarked comes from the source notes (references/source/<src>.md).

## Standard flow
```
extract.py        Extract source text to src.json / units.json (with ID, speaker, context, max bytes)
chunk(s).py       Chunk in conversation order with speakers (text/chunks/cNNN.json)
(translation)     Run lightweight-model subagents in parallel (e.g. 7 agents x 4 chunks, up to 20 concurrent)
check_chunk.py    Check placeholders, tags, length, untranslated text, target lints; retranslate failures
merge.py          Merge. Priority: fixes.json (source-text keys) > fixes_auto > out/. Also normalizes
postfix.py        Unify terms and spellings (postfix.tsv / replace.json; supports * and regex)
typo.py           Typography pass: no-break spaces, quotes, ellipsis, dashes (target guide, section 7)
make_data / make_patch.py   Generate the patch blob, data files, TLK, etc.
make_font.py      Collect the character set from the whole translation and build glyphs/atlases
build.bat [test]  Build the DLL (test build when given the test argument)
make_zip / make_dist / make_release.py   Build the distribution zip (refuses if a test DLL is included)
```

## Before translating
- **Read the source notes and the target guide.** The source notes list what the source language leaves open (formality, gender, relative age, plural); every open item needs a decision recorded in the sheets below. The target guide, sections 5-7, says how the target expresses it.
- **Create a glossary (`glossary.md/tsv`) and a style sheet (`style.md/tone.md`).** The glossary holds proper nouns, game terms, UI terms and abbreviations, with category, length limit and (for targets with variants) one column per variant.
- **Build the character sheet before translating, from evidence, with a stronger model.** Per character: gender (write "unknown" explicitly), age if known, relationship to the player, address form used toward and by them, speech style, and target-specific markers (target guide, section 5). Evidence: the introduction at first appearance, the count of gendered pronouns in narration, and all of that character's lines. Key characters by "file (town) + name", not name alone. Inheriting notes from the first worker spreads wrong guesses through the whole game (review.md).
- **Settle proper nouns first with the stronger model, then translate the body text with the lightweight model.** Context-heavy text such as map descriptions can go to the stronger model too (fheroes2).
- **Find and reuse existing translations.**
  - Reuse translations from sister titles or predecessors by exact source match (TFTD reused 559 lines from UFO, HoMM1 689 from HoMM2, UA 916 from DQK, FiD 21,093 from SF2).
  - Use proper nouns from an official release in the target language (Dungeon Lords), and terms from fan wikis (FoT, Elite).
  - Incorporate fan-translation mods (DA:O, Darkest Hour). If the source has changed, adopt the old translation only when the format specifiers match.
  - Existing proper nouns take precedence over guesses derived from the glossary (BG2EE).
- **Unify terms across a series.** Build a series-wide term sheet (classes, races, alignments, proper nouns, skill names) and use it in every title. If source novels or rulebooks have an official translation, follow its spellings.
- **Check length limits.**
  - Read the loader's limits from the exe (MOO2's msglimits.py; exceeding them force-quits with "too long").
  - Enforce limits for fixed-length records and fields at merge time (Dungeon Lords: 21/31 bytes; HoMM3: hero names 6 characters). Exceeding them corrupts stats or crashes (Dungeon Hack).
  - Overly strict limits make the model shrink terms. Fix them afterwards with regex replacements (Stronghold's replace.json).
  - Translations that don't fit an in-place replacement are left untranslated and listed (UA).

## Typography pass
- **Run typo.py after merge and postfix on every build, not by hand**: models apply typography inconsistently, and fixes.json entries bypass the translators.
- It inserts no-break spaces (number + unit, initials, one-letter words, French spaces before : ; ! ?), converts quotes to the target's style, and normalizes ellipsis and dashes (target guide, sections 4 and 7).
- Leave format specifiers, markup and apostrophe-quoted script values intact; check the glyphs exist (encoding-fonts.md, 7).

## Variants
One target with variants (pt-BR/pt-PT, es-ES/es-419, en-US/en-GB) shares one pipeline.
- Translate into `out_<variant>/`; keep `postfix_<variant>.tsv` for spelling and term differences; key fixes.json values by variant (`{"br": "...", "pt": "..."}`) where they differ.
- A variant derived from another (by conversion or by editing a copy) needs a full review of the base plus a review of the diff, and the variant lints (target guide, section 8), since conversion misses vocabulary and grammar (pronouns, verb forms).

## What to give each translator subagent
- The chunk in dialogue order with speaker names and context.
- The glossary rows and character-sheet rows for that chunk, the style sheet, and the relevant target-guide sections (5-7).
- Rules: keep placeholders, tags and control codes exactly; respect per-string limits; translate meaning, not words; one string per gender where the target needs it; return JSON only.

## Bilingual review after translation
**After format checks, always compare the meaning against the source.** Review the character sheet and glossary first, then the body text. Procedure in [review.md](review.md). Decide the meaning of short terms from their category, where they are defined, and usage examples (a general-goods Plate is a dish, not armor).

## Runtime-assembled text
The game builds sentences from fragments: "%s hits %s for %d damage", "You found %d %s", "A, B and C", name + title, item + material.
- **Find out what fills every placeholder before translating** (names, items, numbers, other fragments, including their own translated forms). Document it in the unit's context.
- **Target grammar around slots** (word order, gender and number agreement, case endings, particles, articles, contractions, plural categories) is in the target guide, section 6. Fixes, in order of preference:
  1. Translate the whole template with the slot moved to where the target needs it (`{0}`-style reordering at draw time if the format string is positional).
  2. Per-caller translations by return address (injection.md).
  3. Attach grammatical tags to inserted nouns (gender, number, case forms) and choose the template variant at draw time.
  4. Rephrase into a form that needs no agreement (a label "Item: %s"), only where the template cannot be split.
- **Plurals**: code that appends "s" or picks between two strings cannot serve targets with more or fewer categories (CLDR). Choose by number at draw time where possible.
- **Gender of the player or listener**: expand into one string per gender (BG/EE's dialog and dialogF). Adjust the protagonist's speech in bulk where the target marks it (KOTOR's scan_pc / apply_pcfix).
- **Lists**: when reordering "A, B and C", reorder only if every item was translated. Passing capitalized words through as proper nouns turned "Save and Quit" into a broken list.
- **Hotkeys inside labels**: translating while the button row is being assembled (sprintf, etc.) loses the key letters. Add them at draw time (release.md).

## Strings that must not be translated
**Leave strings the game compares, saves, or parses in the source language, and translate them only at draw time.**
- **How to find them**: intersect the strings in scripts/data with the constant strings in the exe. For each hit, check how the exe references it. If it is pushed (push offset) and then strcmp/strncmp is called, it is a keyword, so don't translate it. Put such words in the patch builder's NEVER list (keep_en.json).
- **Real cases**
  - Dark Sun's END/CLOSE/MAP/BOOK. Translating them froze conversations and blocked progress.
  - Wizardry 7's answer lists `{02}…/`.
  - Seth's temple name (Arena). It had to be written with the same padded concatenation as the comparison source.
  - LED dates (BTTF), `[empty]`, resource IDs (HoMM7; translating "Middle" in HoMM4 crashed it).
  - Cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland).
  - The name table used to build sprite file names (HoMM1). A source copy was kept and references were redirected.
  - Literals merged with config keys (BaA), save names, input fields.
- **Also leave strings that become save-folder or profile names untranslated.** In BG2EE, "disk full" appeared only on the reporter's PC.
- **If some code matches translated labels against source text, convert them back before matching** (Arcanum's follower commands).
- **Engines that use a name's initial or first N characters for comparison or file names**: keep a table mapping translated names back to source names (LoL's voice file names; Ultima V's JOIN uses the first 3 characters).
- **Words used both as exe literals and in file I/O: handle them as separate kinds** (Eschalon's EMPTY).
- **Keywords the player types**: write the source keyword alongside the translation, e.g. "Mayor (MAYOR)" in the target's bracket style. Keep riddle answers as source-language input and add "enter the answer in <source language>". Never print the answer itself. If the comparison can be hooked, accept the source word, the translation, and spellings without diacritics or with ae/oe/ue for ä/ö/ü, since players type what their keyboard makes easy.
- **Puzzles**: verify that numbers and names needed to solve them survive in the translation (MM3). Make answers multiple choice: the correct answer with confusable candidates and a "type it yourself" option (Bard's Tale).

## LLM translation pitfalls and post-processing
- **Deduplicating by source text and merging strips context from short words.** Cases into Japanese: compass letters E/N/S/W became the kanji for the four directions in a non-compass field, Space became "outer space", Save became "rescue", Open became "open for business", "OK" became "ordinary". Review short UI strings separately (ui_short.py) and fix with per-ID overrides (keyfix.json).
- **unify_dupes erases per-speaker variations** (Geneforge). Lines shared by multiple speakers get a neutral speech style (Arcanum).
- **General words in the glossary get enforced too aggressively** (Divine Divinity's glossfix). Same spelling with different meanings (Ward, Bolts) must not be pinned to one translation.
- **Unify terms with explicit replacements, not fuzzy matching.** There were false hits between Shade/Fade (DA:O).
- **Models drop or alter characters**: names containing é were dropped (Hexplore); the case of % format specifiers changed (HoMM4). Check both mechanically.
- **Drift into a neighbouring language or variant** and **leftover source words**: add the target guide's section 8 lints to check_chunk.
- **Song lyrics and the like may be refused.** Translate those by hand (DA:O).
- **Reject fixes at merge time that drop brand names** (Elite).
- **If the source has no quotation marks, do not add them** (SpellForce).
- **False positives in the keep-source check**: "Ghost Planet 1.1" was classified as a file name (HoMM2).
- **When long text is split**: have the translator split it, using "-" for empty parts (Gold Box).

## Check scripts
- **check_all.py**: MISSING / TOKENS / ASCII / MOJIBAKE / NO_GLYPH (SpellForce 2), plus the target lints.
- **Spelling variants**: katavar.py, name_scan.py, names.py, glosscheck.py (adapt the normalization to the target script).
- **Missed extraction / leftover source text**: scan_gap.py, cache_scan.py, h75_missing.py (scans every package).
- **Overflow**: build.py's check(), wrapsim.py, texttest.py (runs every string through width calculation, wrap, and drawing).
- **qa_text.py**: conditional prompts, quantity fragments, color-marker spans (Eschalon).
- **Shared pointers**: *_slots.py checks for tables pointing at the same targets.

## Transcribing voice and movies
- Get per-word timestamps with faster-whisper in the source language. For some videos, rerun with VAD turned off.
- Flow (FoT, SpellForce, KOTOR, DeathKeep): movie_words.py → movie_units.py (corrections via the FIX dictionary) → translate by hand into movies_<tgt>.txt → movie_build.py → gen_moviesub.py (breaks lines at the target's allowed break points, target guide section 4).

## Review builds (versions for collaborators to check)
- F12 toggles source/target display and shows the bilingual-table IDs (MOO2, BaA, taiyaku.py).
- Adding ID tags to short fixed-length fields crashed the game. Test saving and loading too.
- Wrap review-only code in markers (`#review{ }`) and strip it at release (pkg.py). Rebuild the normal version after the review.

## Where post-release fixes go
- Collect fixes in `fixes.json` (source-text keys, highest priority). If rerunning the extraction tool would shift IDs, leave the tool alone and add the fix via fixes (HoMM6).
- Use per-key overrides (keyfix.json). Confirm that output without overrides is byte-identical (HoMM7).
- A UTF-8 TSV outside the DLL lets users fix the translation and helps against AV false positives (W3, Darkest Hour).

## Pitfalls in template and list detection
- **Strip placeholder tokens before checking whether source text remains.** `$day`, `=name=`, `*x*` were counted as Latin letters, so correctly translated templates were discarded as "source remained" (CoQ). For Latin-script targets this check needs a source-word list, not a script test.

## Religious vocabulary in the target culture
When the target culture has a majority religion, keep that religion's proper vocabulary (the name of its God, its prayers, rituals, clergy, scripture and set phrases) out of fictional faiths unless the source means that religion. Use the language's generic words for gods, temples, priests and prayer instead, and do not add the majority religion's phrases to make characters sound local. Translate the content itself faithfully, without cuts or softening, and put a short neutral content notice (fictional gods and worship, demons, magic, alcohol, gambling as applicable) in the readme and on the download page. The same care applies to other sensitive parts of the target culture, such as social hierarchies (caste words for fictional classes) and food taboos (name them in the notice rather than cut them). Each target guide, section 5, records its own rules and term pairs (target/ar and target/hi: "Religion and fictional faiths"; target/tr).

## Names, shared lines and leftovers
- **Names in scripts must match the translated table.** `drop_item (Name)` found no match and created the last item in the table instead. Translate every script that looks names up, or none (Eschalon).
- **A lookup without a match can loop forever.** A shop scanned its list until a name was found. If you map translated names back to the source, make sure every name used in scripts has an entry, and report names that map back to two sources (Eschalon: Book III).
- **Hints that paraphrase an item name can collide with another item.** "The sword of courage" was translated as the name of a different sword. Check the item number in the event data (Might and Magic II).
- **Glossary entries of one kind overwrite another kind.** A creature got the name of its trophy, and a skill the name of a profession. List every row where the glossary replaced a better translation (Gothic 3).
- **The same choice text used by several characters** needs either a neutral voice or a key that includes the place of use (Gothic II). For other words with one spelling and two meanings, key by the preceding string (The Quest).
- **Tokens may expand to whole phrases.** A key token became "press 'z'" or "hold 'z'"; write the rest of the sentence to follow that. Test each token type once (Sniper Elite).
- **Runtime word order**: mark the slots, then reorder in one function just before drawing ("Slay 8 X", prefix + item + suffix) (Din's Curse, SpellForce 2).
- **Half-translated lines pass the untranslated check.** Log lines that mix a translated part and a source part (Return to Krondor), and finally read every line that contains only Latin letters; a choice "END" had been missed (ArcaniA).
- **Lines the original gets wrong.** If a label and its action are swapped in the source, translate what actually happens, and note it (Ten Dates, Geneforge 5).
- **Know the order of your override files.** Layers applied after the term replacement keep old terms. Run the term check on the merged result, not on the inputs (Return to Krondor, Queen's Wish 2).
- **Sequels**: reuse by ID + source text first, then by source text alone. For one expansion only about 4,500 lines were left to translate (Gothic 3: Forsaken Gods).
