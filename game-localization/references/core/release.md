# Pre-release checks and handling bug reports

The distribution steps (hosting, release pages, announcements) are not covered here. This file covers only verifying the quality of what you distribute. The target guide, section 10, adds language-specific items to this checklist; complete both.

## Pre-release checklist

### Build
- [ ] The build is clean, with no test code.
  - Confirm by string search that no test identifiers, cmd.txt, or log strings remain in the DLL.
  - Make the script that builds the release zip reject test DLLs.
- [ ] Your own PE files have VERSIONINFO (author, release page URL, the target's language ID from the target guide, section 1), no RWX sections, and as few raw source-language strings as possible.
- [ ] The proxy DLL has the same number of exports as the real one (192 for winmm).
  - With the proxy loaded first, confirm that LoadLibrary of other system DLLs such as dinput.dll still succeeds.
- [ ] For DOSBox titles, checks for every build (Steam, GOG, SVN, etc.) are included.
- [ ] A version check is included, and the patch does nothing on a different version.
- [ ] In the release build, dbg() is removed together with its arguments, so never put calls with side effects in dbg() arguments.

### Text
- [ ] Bilingual review done (review.md), not only format checks.
- [ ] Every character in the translation is in the glyph set; the build fails on a miss (encoding-fonts.md).
- [ ] Target lints (target guide, section 8) report nothing unexplained.
- [ ] Glossary and character sheet applied; series terms match sister titles.

### In-game checks
- [ ] **Pressed every hotkey in every menu, on the target keyboard layout** (testing.md: AltGr, scan codes).
  - Go through character creation to the end. Check that each translated item still shows its key and the key works. Keys are unique within each menu; avoid characters the input path cannot produce (target guide, section 7).
  - Open at least one script-driven choice menu (such as the destination from the first town) and compare its buttons with the original.
  - Translating while the button row is being assembled (sprintf, etc.) loses the key letters. Prepend them at draw time.
- [ ] **Played one conversation through to the end.** Check the whole flow: the line appears -> choose -> the reply appears -> close.
- [ ] **Read the drawn text at full size and compared it with the translation** (testing.md; target guide, section 9).
  - Read at least one each of: a confirmation dialog, help or reference text, and a long description.
  - If the drawn log allows automatic cross-checking, do that too.
- [ ] Command words that the game compares are not translated (translation.md).
- [ ] Riddle answers are not printed. Copy-protection answers are displayed (not needed if the store version has already disabled the check).
- [ ] Per-gender and per-number strings checked with each player gender and with counts that hit each plural category.
- [ ] Tested with the settings players actually use.
  - Example: HoMM3's HD Mod defaults to mode 5 (32-bit color), which differed from the mode used in testing.
  - Also test without DLC, with mods, on derivative editions, on the GOG version, and with each scaler.
- [ ] Works with non-ASCII paths.
  - Reproduce a localized Documents folder name by creating a fake Personal folder in a test registry setup (the target guide names the folder).
  - Passing non-ASCII file names to A-series APIs garbles them. Convert to W-series APIs (SetCurrentDirectoryA included).
- [ ] Tested once with Windows "Beta: Use Unicode UTF-8 for worldwide language support" on (system code page 65001). Paths that rely on the system code page (CP_ACP, A-series APIs, legacy-encoded files read as ANSI) break there.
- [ ] Checked save compatibility.
  - Glyph codes are fixed.
  - Text is converted back to the source on save, or only the display is translated.
  - Checked the behavior after removing the patch, and wrote it in the readme.
  - If some features do not work with original saves, announce it.
- [ ] Listed every kind of entry skipped during extraction, and checked each one.
- [ ] Inventoried the images and noted in the readme where baked-in source text was left.
- [ ] Extracted the release zip, installed it following the included instructions, and launched the game (smoke test).
  - For games where the release DLL's window appears on screen and steals focus, do the launch check of the release layout with the test DLL. Load the release DLL with the 32-bit `C:\Windows\SysWOW64\rundll32.exe "<dll>",<export name>` and confirm exit code 0 (Syberia).
- [ ] No path in the zip contains `\`. Confirm that the output of `python -c "import zipfile,sys;print([n for n in zipfile.ZipFile(sys.argv[1]).namelist() if chr(92) in n])" X.zip` is empty. A zip with `\` separators opens in 7-Zip or Expand-Archive but is reported as "corrupt" by other extractors (Eschalon Book I).
- [ ] Cleaned up after testing (last section of testing.md).
- [ ] Kept the previous version's zip and DLL.

## What goes into the release
- **Zip contents**
  - The patch DLL or data.
  - Instructions in the target language. If the file name is non-ASCII, follow the target guide, section 10, for its encoding and line endings.
  - Font license text (OFL.txt, etc.).
  - If you modified a GPL engine, include the modified source.
- **Notes on building the zip**
  - Non-ASCII file names inside the zip: either set the UTF-8 flag (general-purpose bit 11) or encode them in the legacy code page; extractors that ignore the flag read names in the system's OEM code page and garble them. Prefer ASCII names for files the game loads; choose per target guide, section 10, and extract with both Explorer and 7-Zip.
  - Do not use PowerShell's Compress-Archive, because it writes `\` as the path separator inside the zip.
  - Check that files the release script does not pick up (extra DLLs, etc.) are not missing.
- **When making an update**, base it on the previous version's zip and replace only the changed files; this causes fewer accidents.
- **What to write in the instructions**
  - Overview, how to install, how to uninstall (deleting the files returns the game to the original language).
  - Supported versions and untested areas (e.g. the GOG version of the base game is untested).
  - The target variant chosen, where the target has variants.
  - Known issues. Before listing one, zoom in and compare with the original to see whether it happens there too. There have been cases where an issue that also occurs in the original was listed as a known issue.
  - Credits (fonts, reused community terms).
  - A sentence stating that the release contains none of the original game's programs or data.
- **When posting screenshots**
  - Focus on actual gameplay screens: title screen, field, combat, and so on.
  - Capture DOS games at native resolution. Shrinking an upscaled image makes every other line disappear.
  - Blur personal information such as a Steam user name if it appears.

## Handling bug reports
1. Read the report and try to reproduce it locally. Even if it does not reproduce, fix it if there is a plausible cause. Suspect differences in the reporter's environment (version, mods, settings, non-ASCII paths, DLC, system code page).
2. Identify the cause. For things like randomly occurring struct overflows, track them down by reading the code rather than by bisecting.
3. After fixing, **look sideways for other occurrences of the same cause.**
   - Other patches that use the same engine or the same character encoding.
   - Every place with the same kind of code (fixed-length copies, case conversion, control codes, shared pointers, etc.).
   - When a rendering quirk is found in one port, check every patch of the same lineage.
4. Bump the version and record the changes. Confirm with the requester before replying to the reporter or closing the issue.
5. Add lessons that generalize to the core references (engine and process) or to the target guide (language-specific).

### Prevention lessons from past reports
| Symptom | Type of cause | Prevention |
|---|---|---|
| Character creation never finishes / cannot leave town | Hotkey letter lost / translated while the buttons were being assembled | Press every key; add key letters at draw time |
| Conversation does not advance | Translated a command word (END/CLOSE) | Find the exe's strcmp targets |
| Nearly all text is garbled | A control code discarded the following byte | Read at full size; cross-check with the drawn log |
| Class names etc. are garbled | Fixed-length copy / cutting out the first N bytes | Make the first character single-byte; add asserts |
| A different line appears | Missed a shared pointer / mid-string reference | Slots check; search for mid-string references |
| Clicks do not work | Dropped the trailing mask when rebuilding an image | Keep the trailing data |
| "Not enough disk space" / garbled folder names | Translated the save-folder name / used A-series APIs | Keep folder names untranslated; use W-series APIs |
| Does not start / DLL error | Missing exports / a compatibility shim preloads DLLs | Forward all exports; test LoadLibrary |
| Antivirus false positive | Test code, RWX, raw strings | Clean build, VERSIONINFO, translation in an external file, scan locally before release |
| Some parts stay untranslated | Extraction gaps (wrong column, misjudged tag, mod packages) | Validate the column structure, list of skipped kinds, scan every package |
| Garbled text after movies | The GL context was recreated | Use a separate range of texture names; recreate on width check |
| Text does not fit in the box / disappears | Overflow from a fixed rectangle | Shrink, clip, overflow log |
| Wrong meaning reported by players | Released on format checks only | Bilingual review before release |
| Wrong voice or gender for a character | Character sheet guessed by the first worker | Evidence-based sheet before translating |
| The game stops when a conversation or choice screen is closed | File positions inside command arguments were not updated after repacking | Test which arguments are positions; leave every choice screen through its exit |
| The end of each paragraph is missing in books | No space before the paragraph mark | Break space before the mark; read paragraph ends |
| An item turns into a different item | A script still uses the source name | Translate names in every script type, or none |
| The shop freezes | A name lookup without a match loops | Reverse table that covers every name used in scripts |
| Save names are garbled or saves do not load | A translated default name went through A-series functions | Save, list, load and delete with the default name |
| The patch does nothing with a mod loader or on some PCs | A compatibility layer loads the system DLL first | Choose another proxy DLL; test with the common mods |
| The patch does nothing with another DOSBox | A build the patch does not know | Support the official build; list unsupported forks |
| Text in old saves is garbled after an update | The glyph order changed | Append only |

## More checks before publishing
- [ ] Opened the text files inside the zip and confirmed that the source text is not in them. If the source is only a lookup key, replace it with a hash. One release had shipped the whole original text until just before publication (Silver).
- [ ] Confirmed by hash that each bundled font is the freely licensed file, not the one installed with the OS.
- [ ] Looked at every picture for the page at full size, next to its caption, before uploading.
- [ ] Read the license agreement of offline games too. Some forbid translation, modification or derived works by name. Report it to the requester and let them decide before anything is published.
- [ ] For games with online play, the readme says to remove the patch before playing online, or says that online play is untested.
- [ ] If the file set changed since the last version, the readme tells players which old files to delete.
- [ ] Listed what was not checked (full playthrough, full screen, other stores, multiplayer) instead of leaving it out.
- [ ] After uploading, downloaded the published zip and compared its hash.
