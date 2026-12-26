# Bilingual review (checking meaning after translation)

**Before distribution, compare the translation against the source sentence by sentence.** Format checks alone (length, encoding, format symbols, untranslated text, glossary term application) find no meaning errors at all. For titles shipped without this step, the whole text had to be re-reviewed after errors were reported (Spiderweb Software RPGs, English to Japanese).

Rough error rates found in review (a title of about 18,000 sentences):
- Body text: about 1.2%
- Per-character speech-style notes: about 4.5%

A single error in the character sheet or glossary spreads to many lines or names, so fix those before the body text. The cases below are from Japanese; the meaning of each is given in English.

## Sources of errors (cut them off at translation time)

### Character sheet (speech-style sheet)
- **Having later workers inherit notes written first spreads errors.** When dialogue is split and translated in parallel and each worker writes notes for characters, the first worker guesses the character from the name and a few lines without seeing the introduction. Later workers follow that note, so the error spreads through the whole game.
  - Example: an innkeeper became a "haughty scholar", and a fortress's chief steward became a "shy apprentice" with a boyish first-person pronoun that then appeared in dozens of lines.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide using all three of:
  1. Introduction: the narration at first appearance ("A tall, matronly woman ..." etc.)
  2. The count of gendered pronouns (he / she) in narration
  3. All of that character's dialogue (at minimum, how they speak in the source: polite or rough, broken speech)
- **Don't group characters by source name alone.** Distinguish them by "file (town) + name". Different characters share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with the same name.
  - Sometimes one speaker code is shared by many residents, as with town speech bubbles. Give those lines a neutral style for that target (target guide, section 5).
- **Always record gender; write "unknown" explicitly.** Don't give characters of unknown gender the target's gendered forms (gendered pronouns, endings, agreement). Characters whose gender the original states keep it; do not neutralize them.
- **Record the address form per relationship** (who uses which form toward whom), where the target distinguishes them. The source notes say what the source leaves open.

### Glossary and names
- **Decide the meaning of short words from their category, where they are defined, and usage examples.** Deciding from the name and a single example goes wrong.
  - Examples: a general-goods Plate was translated as plate armor, general-goods Scales as fish/dragon scales, and the Host in Divine Host as a party host.
  - Comments in item definitions ("crap items", "junk") and whether the word appears in a list of ability names are good clues.
- **Don't pin words with the same spelling but different meanings (Ward = a rank title and a magical ward; Bolts = crossbow bolts and lightning bolts) to one translation in the glossary.** Translate each name-field entry individually.
- **Shortening a name to fit a length limit is fine. But don't replace it with a different word, or cut letters so that it becomes a different name.**
  - Not allowed: replacing Drake with "dragon"; dropping a syllable of Glantris.
  - Always keep the personal name; shorten the title instead ("Trinket Mage Pryss" → "Craft-mage Pryss", not "Trinket Mage" without the name).

## Procedure

```
1 Create review jobs (character sheet -> glossary -> body text, in that order)
2 Review character-sheet and glossary jobs in parallel -> a human checks and merges -> apply terms to body text
3 Recreate body-text jobs (to include the fixed sheet and glossary) -> review in parallel
4 A human checks (reads every meaning-type fix) -> merge -> format checks -> build -> distribute
```

### 1. Create the jobs
Three kinds. Each job is 1,000-2,000 lines (about 400 units).

- **Character-sheet jobs**: for each character, list:
  - The current notes
  - The source introduction
  - The counts of he-type / she-type pronouns in narration
  - The number of lines and sample translations
- **Term jobs**: for each word, list:
  - Source, current translation
  - Category (character, monster, item, ability, quest name, in-text term)
  - Length limit
  - Definition notes (comments in the definition file, etc.)
  - Usage examples
- **Body-text jobs**: in conversation order.
  - At the top, include the character sheet for the characters in that range and the bilingual term table.
  - Each unit shows `@key [kind] [speaker]` with source / target side by side, plus its length limit and a hint whether it is a fragment displayed joined to its neighbors.
  - Sentences with identical source and identical translation appear only once. A fix applies to all of them.
  - Attach suspicions the tool found mechanically as `Note:` lines, generated from the target guide, section 8 (e.g. a glossary term missing from the translation; a rude second-person form in narration; a first-person form or address form that differs from the character sheet; agreement that contradicts the recorded gender). Instruct reviewers to check each one and fix only actual errors.

### 2-3. Review in parallel
- Use a stronger model (Sonnet class) as the reviewer. Don't have the same lightweight model review what a lightweight model translated.
- Run about 15 in parallel, starting the next as each finishes.
- Reviewers return only the fixed units, as JSON.
  - Shape: `{"key", "type", "why", "tgt"}`
  - `type`: meaning / omission / addition / tone / speaker / term / fragment / grammar / variant (wrong regional form, e.g. pt-PT in a pt-BR build) / punctuation (target typography: quotes, spaces before marks, ellipsis)
  - `tgt`: the full text of the fixed unit
- Check the returned JSON with a validation script: key exists, symbol rules, length limits, number of separators, leading and trailing whitespace, target lints.

### 4. Human check and merge
- **For meaning, omission, addition, speaker, and fragment fixes, read every one with source, old translation, and new translation side by side.**
- For tone, term, grammar, variant and punctuation fixes, read the list of reasons (why) and look at the source only for suspicious ones.
- Write fixes you won't adopt to a rejection list. Write fixes you rewrite by hand to a manual-fix list, which takes precedence over reviewer output. Keep a log of what was merged (which key was changed how), and back up before starting.
- **If the glossary overwrites body text, fix the glossary entries too.** Sentences pinned in the glossary (quest names etc.) get reverted if you fix only the body text.
- After merging, rerun format checks, term application, and the build.
- In the release notes, state that "the translation was reviewed against the source" and list the main kinds of errors.

## What to put in the reviewer instructions
- The goal is to fix errors. Don't polish wording to taste. Don't submit anything you are unsure of.
- No skimming. Read through to the end, 250 lines at a time, and for each unit map the source clauses, subject, object, negation, and number onto the target.
- Errors to catch (source-side traps are also listed in the source notes, "Common LLM/MT misreadings"):
  - **Misread polysemy or syntax.** "Haste is requested" (please hurry) → "acceleration is required"; "So I gathered" (so it seems) → "so I collected them"; "more than one space" (two or more squares) → "one square or more".
  - **Subject and object swapped.** "You know what I know", "If I were you".
  - **Negation, wishes, or assertions confused.** "I hope ..." → "... should be the case"; "You can't return" → "you don't have to return".
  - **Idioms translated literally.** "as far as I can throw one"; "rolls her eyes" → "gets dizzy".
  - **Misread onomatopoeia.** "Hawk! Ptooo!" (spitting) → "Damn hawk!".
  - **Dropped sentences and additions not in the source.**
  - **Wrong speaker.** Lines spoken by the protagonist's side translated as NPC lines.
  - **Grammar around slots and agreement** (target guide, section 6).
- Tone: the character sheet is authoritative, and gendered pronouns in narration take even higher precedence. The register of the protagonist's party and of narration follows the target guide, section 5.
- Before applying a sheet entry to a different character with the same name, confirm from the introduction or location that it is the same person.
- Respect length limits and symbol rules. When fixing tone, make all self-reference, address forms and endings in that line consistent.
- The final reply contains only the count, a breakdown by type, and the keys of the three most serious fixes (don't have them paste full text).

## Typical fixes not to adopt
- Tone fixes that apply a different same-named character's style (e.g. giving a young female ghost another ghost's archaic, imperious self-reference).
- Names that exceed the length limit. Fixes that cut letters from a name, or replace part of a name with a different word.
- Fixes that pin a common word with the same spelling but different meanings to one translation in the glossary.
- Changes to the spelling of only some entries that leave them inconsistent with the rest (if some entries can't be fixed because of the limit, keep them all consistent as they are).
- In systems that look up translations keyed by source text, fixes that rephrase a single-word shared fragment (the DidX verb "break", standalone "more"/"less", etc.) to fit one context. The same source elsewhere changes too.
- Fixes that conform to common words in an automatically built bilingual table (ordinary capitalized words like Great, Around, A rope). Build such tables only from words in the target's loanword or name form, or from phrases of two or more words that are all capitalized.
- Fixes that conform to words on which bilingual tables disagree (Freehold rendered as a transliteration vs. Yd Freehold rendered as "Yd free domain"). Count which is dominant in the current translation, pick one, and unify with manual.json (Caves of Qud).
- Fixes where the reviewer's target text is unnatural, or that flatten a character's gendered or period voice into neutral wording. For relationships the source doesn't specify (older/younger sibling, formal/informal you), pick one, record it in the sheet, and rewrite the sentence by hand.

## Making sure the review is complete and lands in the right rows
- **Write the reading range as numbers in the request.** "Read to the end" is not enough: 3 of 44 reviewers stopped after about 500 of 1,650 lines and reported the job as done (Queen's Wish). Count the lines first and write, for example: `The file has 1782 lines: read it with offsets 1, 251, 501, ... (limit 250 each) until line 1782 and review every unit; stopping early is not acceptable.`
- **Require the last line number read in the reply**, and compare it and the number of tool calls with the file length. If it falls short, run the job again from the start.
- **Check that fixes did not shift to a neighbouring row.** After applying, compare each new text with the old text of the rows within 4 lines; high similarity to a neighbour means a shift. This was found in released patches (Geneforge 2 and 3). Tell reviewers to look for it as well.
- **Characters whose lines need a different voice get their own job.** Body jobs fix only part of a broken or dialect voice. Collect all lines of that character and review them together (Jagged Alliance).
- **Review what was added later.** For DLC or a new version, extract the pairs that were not in the earlier review and review only those (Caves of Qud).
- **Search term variants from the game's own name lists**, lower-case item names included. Capitalized words alone miss many. Run a separate term job for the units that contain variants, and tell reviewers which words are also used in a general sense.
- **If following the term table gives an unnatural sentence, suspect the table.**
- **Placeholders that the game fills with source text**: rewrite the sentence without them and record it as a manual fix, even if the token check complains.
- **Do not split sentences at key markers** into choice parts; the pieces end up in other sentences.
- **Check subtitle fixes against the sound.** A reviewer can be misled by an error in the transcription.
- **Same name, different person**: a name mentioned in dialogue may be the nickname of someone else (Jagged Alliance 2).
