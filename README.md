# game-localization — PC game translation patch skill (any of 15 languages to any other)

This repository holds one Claude skill (`SKILL.md` plus reference files) for building translation patches for PC games. It covers 15 languages, and any of them can be the source or the target:

English · 日本語 · 简体中文 · 繁體中文 · 한국어 · Deutsch · Français · Español · Português · Italiano · Русский · Polski · Türkçe · العربية · हिन्दी

The skill collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). It is organized in three parts:

- **core**: what does not depend on the languages. This covers investigation, injection, encodings and fonts in general, the translation pipeline, bilingual review, testing, and release.
- **source**: one note per language on that language as the *source*. Each note covers how to find and extract its text, what it leaves unmarked, what it marks that other languages lose, layout assumptions, and common LLM misreadings.
- **target**: one guide plus sourced notes per language as the *target*. Each guide has ten fixed sections: scope, encoding, fonts, layout, register and voice, runtime-assembled text, terms, review lints, drawn-text checks, and release additions.

For a Japanese → German patch, for example, the skill reads `core/`, `source/ja.md` and `target/de/`.

Introduction page in 15 display languages: https://higesho.github.io/ja/skills/

## Contents

| Path | What it covers |
|---|---|
| `game-localization/SKILL.md` | Step 0 (choose source and target), rules, overall workflow, which files to read at each stage |
| `references/core/` | investigation, injection, encoding-fonts, translation, review, testing, release, title-index |
| `references/source/<code>.md` | The language as the source of a translation (15 files) |
| `references/target/<code>/guide.md` | What to do differently for that target language, in 10 fixed sections |
| `references/target/<code>/notes.md` | Sourced facts behind the guide, with a source table |
| `references/target/_template.md` | The section list and rules for adding a new target language |

(`references/` means `game-localization/references/`.) Language codes: en, ja, pt (pt-BR and pt-PT), es (es-ES and es-419), fr, de, it, pl, ru, tr, ko, zh-hans, zh-hant, ar (Modern Standard Arabic), hi (Hindi).

Arabic is the first right-to-left, contextually shaped script in the skill. `core/encoding-fonts.md`, section 11, gives the general method (shaping engines vs. pre-shaped presentation forms, wrapping in logical order before reversing each line, digits and Latin names inside Arabic, right alignment and mirroring, typed input); `target/ar/` gives the Arabic specifics.

Hindi is the first Indic script. Devanagari needs shaping by run (conjuncts, the short-i sign drawn before its consonant cluster, marks above and below), so per-character glyph drawing breaks; `core/encoding-fonts.md`, section 12, gives the method and `target/hi/` the Hindi specifics.

## Translation policy

Every target guide takes the language as its speakers actually write and read it as the standard.

- **Real usage first.** The model is real usage in games, platforms, books and player communities.
- **Corporate guides are house style.** Corporate style guides (Microsoft, Netflix and others) are recorded as house style, not as the culture itself. Where they differ from real usage, both are given.
- **No neutral rewording by default.** Grammatical gender, honorifics and forms of address are used the way each language naturally uses them. Characters keep their gender and voice, and lines that depend on the player character's gender are written once per gender. Rewording into neutral phrasing is not the default.
- **Religion.** Where the target culture has a majority religion, its own vocabulary (the name of its God, rituals, set phrases) is kept out of the fictional faiths of a game; the content itself is translated without cuts, and the readme and page carry a short content notice (`core/translation.md`; `target/ar/`, `target/hi/` and `target/tr/`, section 5). The Hindi guide also keeps caste words out of fictional classes and names beef in the notice instead of cutting it.
- **Unconfirmed facts are marked.** Facts that could not be confirmed are marked as such. Have a native speaker read a patch before you publish it.

## Usage

- **Claude Code**: put the `game-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game from Japanese into German" or "make a Korean patch for this game".
- **Claude apps (claude.ai etc.)**: zip the `game-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Single-language editions

The earlier single-target skills remain available. Each one translates from English into its own language, and the English edition translates into English:
[jp](https://github.com/higesho/jp-localization-skill) (Japanese text; [English edition](https://github.com/higesho/jp-localization-skill/tree/main/en)) ·
[en](https://github.com/higesho/en-localization-skill) ·
[pt](https://github.com/higesho/pt-localization-skill) ·
[es](https://github.com/higesho/es-localization-skill) ·
[fr](https://github.com/higesho/fr-localization-skill) ·
[de](https://github.com/higesho/de-localization-skill) ·
[it](https://github.com/higesho/it-localization-skill) ·
[pl](https://github.com/higesho/pl-localization-skill) ·
[ru](https://github.com/higesho/ru-localization-skill) ·
[tr](https://github.com/higesho/tr-localization-skill) ·
[ko](https://github.com/higesho/ko-localization-skill) ·
[zh-hans](https://github.com/higesho/zh-hans-localization-skill) ·
[zh-hant](https://github.com/higesho/zh-hant-localization-skill) ·
[ar](https://github.com/higesho/ar-localization-skill) ·
[hi](https://github.com/higesho/hi-localization-skill)

## Notes

- **Where the cases come from.** The cases cited in the references come from Japanese localization work. The engine techniques carry over, but always verify them on the actual game and edition.
- **Respect licenses and copyright.** Respect each game's EULA and copyright. Do not ship the original program or data, and use only fonts whose license allows redistribution. Be especially careful with games that have online features.
- **Community translations.** Respect the licenses of existing community translations, and use them for reference only unless you have permission.
- **No tools included.** Script and folder names in the manuals are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
