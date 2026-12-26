# Encodings, fonts, glyphs, line breaking and expansion (general method)

This file is the method. The facts for one language (its character set, code pages, recommended fonts, line-breaking rules, typical expansion) are in the target guide: references/target/<tgt>/guide.md, sections 2 (Encoding), 3 (Fonts), 4 (Layout). Titles in parentheses are cases from English-to-Japanese work.

## 1. Decide the character set
- Start from the target guide, section 2: letters, capitals, punctuation, symbols, digits.
- **Collect the real set from the entire translation**, including strings that stay in the exe and text users can type or edit. Fail the build on any character outside the planned set (LEGO SW was missing one ideograph and drew a blank). If users can edit the translation file, cover the whole legacy code page, not just the characters used (Darkest Hour).
- Count it: under ~100 extra characters can usually fit in a free single-byte range; thousands need a double-byte scheme or a Unicode path.

## 2. Choose the byte encoding
**Start from what the game's text path and font actually carry, not what the OS supports.** Dump the font and test one string with each candidate code before writing anything.

### Engines that already use Unicode
UTF-8 / UTF-16 engines (FoT, Enforcer, SpellForce, Unity, Unreal, Infinity EE, Electron): the encoding is solved; only glyphs and wrap may be missing. Watch for code that still narrows to a code page (`wcstombs`, A-series APIs).

### Keep the game's own legacy encoding if it already fits
If the game was built for a legacy code page that covers the target (a game written in that language, or one with an official edition), keep it (Hexplore and Darkest Hour stayed in Shift_JIS). The target guide names the usual code pages.

### Single-byte extension (small alphabets)
- Use a standard code page if its layout fits the game's free range and control codes; it keeps text files readable in an editor.
- Otherwise map into free slots. Exclude every code the engine treats specially: terminators, color and hotkey markers, format characters (`%`, `^`, `@`, `~`), 0xFF and other sentinels, codes that skip the following byte, tile and rune codes sharing the range.
- If slots are scarce: assign the most frequent characters statically (MM2: 87 characters, Stronghold: 128) and compose or dynamically assign the rest.

### Double-byte scheme (large character sets)
- Choose lead and trail ranges that never collide with ASCII control symbols the engine interprets. A scheme with both bytes ≥ 0xA1 (EUC style) is the safest default (Dungeon Lords, HoMM3, Arcanum, IVAN, fheroes2, LoL).
- Custom ranges built around one game's constraints:
  - lead 0x80-0xBF / trail 0xC0-0xFE (Al-Qadim, HoMM2), excluding control codes and special glyphs.
  - lead 0x80-0x9F / trail 0xA0-0xFF, excluding 0xE1 (UFO).
  - lead 0x01-0x1F / trail 0x21-0x7F (DragonStrike). Stronghold used lead 0x02-0x1F minus 09/0a/0d/1a/1b.
  - Data that passes only 7-bit: use lowercase a-z as lead bytes and no lowercase in the translation (WotL). If only printable ASCII passes, use self-synchronizing 6-bit symbols (UA).
- Trail bytes inside the ASCII range get interpreted: Shift_JIS 0x5C is `\`, and CP949, Big5 and GBK trail bytes also overlap ASCII letters and symbols (`@`, `[`, `|`, `{`). Scan every code path that tests single bytes (parsers, path splitting, escapes, case conversion).

### Dynamic slot assignment
- Single-byte codes 0x80-0xFF assigned with a 128-entry LRU, writing glyphs into the slots at draw time (Gold Box, Krynn). Strings that are reused must be reassigned right before drawing and have their LRU stamps refreshed, or they turn into garbage (Dark Sun 1).
- A ring that holds only the characters currently on screen (Wasteland: 96 slots).

### Unicode engines with hostile case or locale code
To avoid towupper and similar on a Unicode engine, move the characters to a range the code leaves alone: an offset block (SpellForce used 0x4E00 + table index) or the Private Use Area (Grimoire, Darkest Hour's F0xx).

### Pin the mapping
**Freeze glyph codes in a file (codes.json).** If codes change on every rebuild, names stored in save games turn into garbage (BaA, Apocalypse).

## 3. What the game's own text code breaks (search for all of it)
- **Case conversion**: toupper, CharUpperBuff, `add/sub 0x20`, per-byte case tables, Latin-1 conversion. These corrupt lead bytes or custom codes and leave accented letters in the wrong case (HoMM1/2, Darkest Hour, ToEE, Apocalypse, Dungeon Lords). Scan the whole code and patch every site to a correct table or a no-op. Target case rules (Turkish dotted/dotless i, ß→SS) are in the target guide, section 2. Uppercasing can lengthen a string (ß→SS), so leave buffer room.
- **Apostrophe-quoted values**: scripts, CSV and INI formats that quote with `'` break on elision apostrophes (l'épée, dell'arco). Escape them, or use U+2019 where the font has it.
- **Signed reads**: `movsx`, `cbw`, signed isalnum/isalpha make 0x80 and up negative. Change to movzx or route every site through a callback (Menzoberranzan: 11 sites, HoMM4, Krynn).
- **CP_ACP in MultiByteToWideChar and A-series APIs**: the result depends on the player's system code page. Pass the code page explicitly (Divine Divinity, ToEE); the target guide names it.
- **wcstombs under the C locale**: non-ASCII becomes empty or "(null)" (FoT, SpellForce).
- **Control codes**
  - 0x1F discarded the next byte, dropping a lead byte (MOO2).
  - Writing 0xFF as `{c0}` during extraction wiped out NPC action codes (Ultima V).
  - `%` is interpreted as a format string (UA). `^` is the hotkey marker (Spelljammer, UA).
- **Collisions with symbols used for other purposes**: rune codes were decoded as lead bytes (Ultima V); a frame tile was matched as a text glyph (Ultima II).
- **Characters missing from the chosen table**: check every symbol against the exact conversion table the code path uses (a full-width minus failed in HoMM3, × in SpellForce 2).
- **Multi-pass drawing**: engines that draw the shadow several times before the main text must keep the lead-byte or mapping state across passes (MOO2).
- **Strings cut byte by byte**: `%s-%c`, class[0]+'/', copying the first 3-4 bytes of a name, `%c%c%c%c`, strncpy. These split multibyte characters and make one-letter abbreviations collide. Force the first character to be single-byte and pad, and guard with build-time asserts (MM2, MM3, Stronghold's FORCE1).
- **Input filters and keyboards**: name entry often accepts only A-Z, and games reading scan codes never see composed or IME characters. Read WM_CHAR, add an input box (UA used an IME box on F12), or keep entry in ASCII and say so on the page.
- **Sorting and comparison**: byte-order strcmp misorders non-ASCII; case-insensitive compares miss non-ASCII pairs. Matters for sorted lists and for typed words the game compares.

## 4. Supplying glyphs
- **One-glyph slot (DOS standard)**: skip the lead byte; on the trail byte, write the glyph into a font slot (0x7F/0xFF etc.) and let the game draw it (Al-Qadim, Collection 3, Krynn). Or the DLL draws the glyph itself and returns a value that makes the game skip it (Spelljammer, HoMM2, UFO).
- **Build a fake one-glyph font, or a Mode X sprite** (Collection 3).
- **Build glyphs in the game's own glyph format** so the renderer adds color and shadow (HoMM4, Divine Divinity's shadow font). For text color, draw a known glyph once and read back the pixels (Interceptor). Match outline and shadow to the game's own font.
- **Compose at draw time** when slots are scarce: base letter plus a diacritic overlay at a per-letter offset. Check that marks above capitals and below the baseline fit the cell; the target guide, section 3, lists what needs headroom.
- **Atlases**
  - Add glyphs per texture and recompute the UVs of the original glyphs (SpellForce).
  - Enlarge the font page (Dragonshard's A8L8). Merge font pages at runtime (Enforcer). Composite glyphs into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed-length buffer. Leave the file alone and swap the font in the setup function instead. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - **GL**: keep a cache per context. Use a dedicated texture-name range from 0x7f000000 up. Check widths and regenerate. Do not use glPixelTransfer (KOTOR).
  - After building, decode the atlas and compare it with the original (LEGO LOTR).
- **Load OS fonts at runtime**: TMP's CreateFontAsset (W3), CreateDynamicFontFromOSFont (Fallout Shelter). This avoids shipping fonts.
- **Fill gaps in a font from a second free font** (Noto Serif JP lacked two characters; they came from Yawamin via add_missing in Arcanum and HoMM4).
- **Missing glyphs fail silently**: the game skips the character, prints "?", or falls back to the source-language font. Provide a path that draws the target script in every font size (Grimoire).

## 5. Fonts (free licenses only)
- Only SIL OFL or similarly free fonts for anything distributed (glyphs, atlases, redrawn images). Never fonts bundled with Windows or office software. Credit them and ship the license text. The target guide, section 3, names fonts by pixel size.
- **Choosing a size**: pick the typeface and size from the line height. Add padding around punctuation (Hexplore, HoMM3). Compress small pixel fonts for tight fields (Fantasy Empires' squash.py).
- Judge stroke thickness on an enlarged image, not a downscaled one.

## 6. High-resolution overlay (DOSBox)
- Have the game draw at 8px and record glyph positions. In DOSBox's GFX_EndUpdate / RENDER_EndUpdate, overdraw 12/14/16px glyphs onto the scaled output (Drakkhen, Arena, MOO1). Useful when an 8px cell cannot hold the target script legibly.
- Support every scaler (normal/hq/sai/tv/scan, 2x/3x) and aspect correction. Take the row mapping from Scaler_Aspect (Drakkhen).
- Read scalerSourceCache (320-wide, 8-bit). Reading the output-side VRAM dropped the game to 16 fps (MOO1).
- On screens that reuse buffers, tracking recorded positions breaks down. Search the screen every frame and paint over the matches (Arena's QScan).

## 7. Advance widths and metrics
- **Every new glyph needs a width-table entry**; a missing entry defaults to 0 (overlap) or the full cell (gaps).
- **Know who adds spacing.** EE engines advance by ink width, so fixed-pitch glyphs leave gaps; use a proportional font (IWDEE). LEGO ft2 adds letter spacing itself; set advance to the ink width.
- **Scaleform places the baseline at the hhea ascent.** Adjust ascent/descent or descenders and marks get clipped (HoMM6).
- **No-break spaces**: U+00A0 is as wide as a space, U+202F about half. Many fonts lack U+202F; map it to U+00A0 at build time.
- **Double-byte schemes**: give trail bytes zero width, or don't count them; lead bytes return width 0. When only inline widths exist, make bytes 0x80 and up measure as half a wide character (HoMM1's sprite 5Fh).

## 8. Line breaking
The target guide, section 4, says where lines may and may not break. Engine techniques:
- **Games that break only at spaces**, for scripts written without spaces: insert separator spaces between characters and draw them with zero width, so the game's own wrap works unchanged (Spelljammer, UFO, Interceptor, Enforcer, Eschalon 2).
  - A space right after a target character gets zero width only if the next character is also one (UFO). A space after ASCII keeps its width.
  - Suppress break-space insertion where a break is forbidden with U+2060 (BTTF).
  - For Godot, insert U+200B (BaA). 0x1F can stand in for the break space (Menzoberranzan).
- **When replacing wrap itself**: implement the target rules (forbidden line starts and ends, unbreakable runs, no single-character last line) in one function and reuse it (Krynn, HoMM2, fheroes2, SpellForce 2, Demon Stone).
- **Two wrap functions**: if one measures the box and another draws, patch both, or the last line gets cut (Al-Qadim).
- **When you change the line height**, fix downstream layout too (button y positions etc.) (EoB1).
- **EE engines**: ordinary space + line break + long text without spaces drops sentences. Use a wide space or U+00A0 (BGEE, IWDEE).
- **Auto-wrap stops** if the string contains `\r\n` (LEGO). Keep the original newline convention.
- **NGUI's WrapText**: replace it, and insert '\n' to satisfy keepCharCount (Fallout Shelter).
- **Bytes vs characters**: wraps that count bytes break UTF-8 or multibyte lines early and can split a character. Measure in pixels.
- **Hyphens**: if the target repeats or forbids hyphens at breaks (target guide, section 4), patch the wrap or avoid breaking at `-`.
- **No-break spaces keep units together**: number + unit, initials, one-letter words that must not end a line (Polish w, z, i), French spaces before : ; ! ? and inside « ». Insert them in a typography pass (translation.md) and make sure the wrap does not break at them.

## 9. Expansion and overflow
- The target guide, section 4, gives the typical length ratio against English and other sources. Short labels expand far more than running text.
- **Detect, don't guess**: log each drawn string with its box width (overflow.txt), then check the hits at full size.
- **Fixes, in order**: rephrase shorter (with the translator, using per-string limits from extraction), allow an extra line, widen the box where layout is data-driven, relocate strings out of fixed slots (injection.md), condense the font or spacing, shrink the em until it fits. If the rectangle extends outside the window nothing is drawn, so clip it (Arcanum).
- **Abbreviations**: define one per word in the glossary and use it everywhere.
- **String concatenation**: names built as "%s %s %s" assume source word order and spacing. Remove spaces or reorder (Beyond Divinity, Divine Divinity, SpellForce 2). See translation.md, "Runtime-assembled text".

## 10. Latin-script text in CJK engines (the reverse direction)
Games built for Chinese, Japanese or Korean carry assumptions that break alphabetic targets.
- **Keep plain ASCII where the path treats high bytes as lead bytes**: an accented letter there swallows the next byte. Otherwise route it through a code the path passes as single-byte.
- **Replace break-anywhere wrapping** with space-based wrapping measured in pixels; CJK wraps split words mid-letter.
- **Replace cell-count × width math** (fixed full- or half-width cells) with a real width function using per-glyph advances; proportional Latin text otherwise gaps or overlaps.
- **Reuse freed glyph areas**: CJK pages no longer needed can hold Latin, accented and proportional glyphs.

## 11. Right-to-left scripts and contextual shaping
Applies to Arabic now and to Hebrew, Persian and Urdu later. The target guide, sections 2-4, gives the script's letters, forms, fonts and digits; this section is the method. Sources: Unicode Standard ch. 9, UAX #9, W3C alreq (codes in target/ar/notes.md).

### Store logical, render visual
- **Translation files hold logical text**: characters in reading order, base letters, NFC. Never shaped presentation forms (FB50-FDFF, FE70-FEFF) and never reversed strings; those are build or draw output only.
- **Shaping** picks each letter's form (isolated, initial, medial, final) from its neighbours and forms mandatory ligatures (lam-alef). **Bidi** (UAX #9) orders runs: RTL letters right to left, digits and Latin left to right inside them.

### Pick the path the engine allows
1. **The engine shapes and runs bidi** (GDI/DirectWrite via W APIs, browsers/Electron, Unreal FullShaping, Godot 4, Unity UI Toolkit with the Advanced Text Generator): pass logical UTF-16/UTF-8, set RTL direction and right alignment, done. Never pass flags that disable language processing (ETO_IGNORELANGUAGE, ETO_GLYPH_INDEX).
2. **A plugin can be added** (Unity TextMeshPro: RTLTMPro, MIT): use it at draw time from logical text.
3. **The engine draws glyph by glyph, left to right**: pre-shape. At build time (or in the hook) convert logical text to presentation forms (FriBidi with ARAB_PRES|ARAB_LIGA, python-arabic-reshaper + python-bidi; keep LGPL code out of shipped DLLs), then reorder per line. The font needs the presentation-form glyphs (or custom codes for them, frozen in codes.json).

### Wrap, then reverse
1. Resolve bidi levels per paragraph (base RTL).
2. Shape words; measure **shaped** widths.
3. Wrap in **logical** order at spaces (never inside a word).
4. Per line, reorder (UAX #9 L1-L4): reverse RTL runs, keep LTR runs (digits, Latin names) in their order, mirror brackets ( ) [ ] < > « » at RTL level, keep combining marks after their base (reverse clusters, not code points).
5. Draw at x = right edge − line width.
- Never reverse a whole paragraph and let the engine wrap it: the first line ends at the bottom and on the wrong side. If the engine wraps by itself, pre-break lines and pass them one by one, or disable its wrap.
- Byte-counting wraps and `%c` cuts split multi-byte letters (sections 3, 8).

### Runs of digits and Latin
- Digits stay LTR and follow the target's digit choice (target guide, section 1). Do not reverse them with the letters.
- Neutral characters at run ends (. , ! ? : ( )) take the direction of their neighbours and can land on the wrong side of a Latin name or a placeholder. Test lines that end in a slot; where the engine runs UAX #9, isolate slots with FSI…PDI or anchor with RLM / ALM; with pre-shaping, decide the order yourself.
- Number formats with direction marks (CLDR percent and currency patterns include LRM/RLM/ALM) need the marks drawn as zero width or removed after reordering.

### Alignment and mirroring
- Right-align RTL paragraphs, lists, dialogue choices and tooltips. Centred text stays centred.
- Mirror layout only where the engine supports it and the screen is a reading layout: menus, option rows, back/forward arrows, progress bars that show reading progress.
- Do not mirror the game world: maps, sprites, compass directions, clocks, media controls, keyboard-relative hints (left/right keys), charts with numeric axes, logos. Godot mirrors UI only for this reason.
- When the layout cannot mirror, right-align the text inside the existing boxes and keep icons where they are.

### Typed input (names, answers)
- Keep the input buffer logical; re-shape and re-order the whole field on every keystroke. Caret and insertion sit at the left end of RTL text; Backspace deletes the last logical character (which may be a mark).
- Accept WM_CHAR / SDL text input; scan-code games never see RTL letters (section 3). If input cannot be fixed, keep names in Latin and say so on the page.
- Typed answers the game compares: compare normalized logical text (fold letter variants, strip marks and kashida), or accept the source-language answer too.

### Glyph supply
- Count forms, not letters: Arabic needs 125 letter and lam-alef forms plus marks; a two-shape model (isolated/final, initial/medial, CP864 style) roughly halves it for small fonts.
- Joining sides touch the cell edge at one baseline height; advance = ink width; the engine must add no letter spacing, outline or shadow gap between letters (section 7).
- Leave vertical room for dots and marks above and below (sections 4, 7).

### Test checks (add to drawn.txt comparison)
- Shaping: no isolated letters inside words, correct ligatures, marks on the right base.
- Order: words read right to left, digits and Latin left to right, line order top to bottom, brackets facing inward.
- Alignment and mirroring as planned; nothing in the game world mirrored.
- Wrap: no word split, no line starting with neutral punctuation.
- Input: type a name with letters, digits and a Latin word; caret and deletion behave.

## 12. Complex scripts that need shaping (Indic)
Applies to Hindi now and to the other Indic scripts later (Marathi and Nepali in Devanagari, Bengali, Gujarati, Gurmukhi, Odia, Tamil, Telugu, Kannada, Malayalam, Sinhala); Thai, Khmer and Myanmar share most of it. The target guide, sections 2-4, gives the script's characters, fonts and break rules; this section is the method. Sources: Unicode Standard ch. 12, Microsoft's OpenType script documents, W3C Devanagari layout requirements, UAX #29, Pillow docs (codes in target/hi/notes.md).

### Store logical, shape per run
- **Translation files hold logical Unicode, NFC.** Never glyph codes and never legacy font-hack text (Kruti Dev and similar store glyphs on ASCII codes in visual order); those are build or draw output only.
- **One character is not one glyph.** Inside each syllable the shaper reorders (the Devanagari short-i ि is stored after its consonant and drawn before the cluster; reph moves to the end), merges consonants into conjuncts and half forms, and places marks above and below. The unit is the **run**: a stretch of one font, size, style and script, usually a word or a line.
- **Never draw per code point, per byte or per element of the game's string loop**, and never cut a run inside a syllable (colour codes, slot boundaries, wraps, byte limits). A shaper given half a syllable draws a dotted circle ◌.

### Pick the path the engine allows
1. **The engine shapes** (GDI/DirectWrite through W APIs, browsers/Electron, Unreal FullShaping, Godot 4's advanced text server, Unity UI Toolkit with the Advanced Text Generator): pass logical text and a font with the script's OpenType tables (`dev2` for Devanagari). Never pass ETO_GLYPH_INDEX or ETO_IGNORELANGUAGE. Check that the engine's own letter spacing is zero.
2. **The engine draws glyph by glyph** (DOS, bitmap fonts, atlas engines such as TextMeshPro): hook at the string level, not at the glyph level.
   - **Bitmap per run**: shape the run (DirectWrite, Uniscribe ScriptShape/ScriptPlace, or HarfBuzz + FreeType), rasterize it once and let the game blit it as one sprite or as a row of fake fixed-width cells. Return the run's real width to the game's width function.
   - **Glyph-ID codes at build time**: shape every string with HarfBuzz, store the resulting glyph IDs as private codes frozen in codes.json, and build the atlas from those glyphs with the shaper's x/y offsets (marks have zero advance). This suits static text; typed names still need runtime shaping.
   - **Images** for titles and short fixed labels.
3. **Mixed lines**: shape the Indic runs and let the game draw Latin and digits itself; split runs only at script boundaries and spaces.

### Wrap by cluster, measure shaped
- Break at spaces (plus the target guide's rules), never inside a syllable. UAX #29 extended grapheme clusters keep Devanagari conjuncts together only from Unicode 15.1 (GB9c); older break iterators split them, so a space-only rule is safer.
- Width is the shaped advance of the run, not the sum of per-character widths: conjuncts are narrower, marks and reph add nothing.
- Wrap first, then shape each line; or shape and cache words and add space advances.
- Byte or code-point limits (`%.20s`, fixed name fields, `%c`) cut syllables: truncate at cluster boundaries and test the longest strings.

### Metrics and effects
- Take line height from the font's ascent and descent: Indic fonts are much taller than a game's Latin font, and clip rectangles tuned for Latin cut marks above and below. Raise line spacing and fix dependent layout (section 8, EoB1).
- No tracking, outline padding or shadow per glyph: they break the Devanagari and Bengali headline (section 7). Apply outline and shadow to the whole run bitmap.
- Align the run's baseline with the game's baseline; the Devanagari headline sits near Latin cap height.

### Caches keyed by run
- Key on the final string after slots are filled, font, pixel size, style or colour, and wrap width. Evict by LRU.
- Text that changes every frame (timers, HP, counters): shape the static part once and draw digits with the game's own font, or cache digit runs separately.
- Keep caches per GL/D3D context and rebuild after device reset (section 4, KOTOR).

### Image tools must shape too
- Pillow lays text out with basic layout unless Raqm is available; basic layout draws Devanagari unshaped (ि after the consonant, visible viramas) without any error. Check `PIL.features.check_feature("raqm")` and fail the build when it is false. Pillow wheels bundle libraqm but load FriBiDi at runtime (`fribidi.dll` on the DLL path on Windows) (PIL).
- Without Raqm: shape with HarfBuzz through uharfbuzz (Apache-2.0) and draw the glyph IDs at the shaper's positions with FreeType (freetype-py, BSD), or render with DirectWrite on Windows.
- Compare every rendered image with the target guide's test strings at full size.

### Typed input
- Keep the buffer logical; re-shape the whole field on every keystroke. One key in a Devanagari layout can send several code points; read WM_CHAR / IME text, not scan codes.
- The caret moves by cluster; Backspace removes the last code point (a vowel sign before its consonant).
- Typed answers the game compares: compare NFC text with nukta, nasal-sign and ZWJ/ZWNJ variants folded, or accept the source-language answer too.

### Test checks (add to drawn.txt comparison)
- No dotted circles; ि drawn before its cluster; conjuncts and reph formed; no stray visible virama.
- Headline continuous; marks above and below not clipped; lines do not overlap.
- Wrap only at spaces; no danda at a line start.
- Input: type a name with a conjunct and a vowel sign; caret and deletion behave.

## 13. Wrap tables, paragraph marks, glyph order and code pages
- **Break-space insertion can overflow the game's word or line table.** The crash came several screens later, in a confirmation dialog, so the cause looked unrelated. Break the lines yourself and insert `\n` instead. Pass calls that only measure text (zero-width boxes) through unchanged. An exception handler in the test build that logs the address and the return addresses on the stack led to the caller (Sacred).
- **Paragraph and line marks (`*`, `<pb>`, `<cr>`) are often read as words.** The source always has a space before them. Without it, the last word before the mark was thrown away. Put a break space before the mark and read the end of each paragraph at full size (Eschalon).
- **Some games cut lines by the byte length of the original string.** If the replacement is shorter, its end disappears. Pad with U+200B to the original length (Democracy 3).
- **Decisions based on text length change with the language.** A narration over 600 characters opened a large window; the shorter translation went to the message line instead. Scale the count (Eschalon: Book I).
- **Text aligned with spaces** needs its padding recomputed after translation, and tokens such as `<2>` must not be split at a line end (Gothic 3).
- **A character that touches the right edge of the box may be dropped by the renderer.** Wrap 1-2 pixels earlier (X3).
- **Never reorder glyphs after release; append only.** Saves may store text as positions in the font atlas, or as your custom codes (Silent Storm, X: Beyond the Frontier). Keep the order in a file and feed it to the font builder.
- **A hard-coded code page garbles typed names.** One game always converted with 1250; replacing it with the system code page for calls from the exe fixed save names (Port Royale 2).
- **Dialog controls choose the code page from the font's character set.** Edit and combo boxes were garbled while labels and buttons looked right; send a font with the right charset (WM_SETFONT) before setting the text (X2).
- **Translated default names become file names.** Save, list, load, overwrite and delete with the default name on a system whose code page is a double-byte one. Hook the A-series file functions, and check `_splitpath` and `_fullpath` in the CRT: a lead byte can swallow the `.` (SpellForce 2).
- **Thin strokes fade when they fall between two pixels.** Render at 4x, try quarter-pixel shifts, and keep the sharpest result; leave a 1-pixel border around each glyph (Gothic II).
- **Switch off synthetic italics** for scripts that have none; they left stray marks (Gothic 3).
- **Line height**: a font with large ascent and descent makes message boxes too tall. Reducing the metrics to about 1.2 em fixed it (Sacred).
- **Selection shown by background colour**: if you draw text yourself, check GetBkMode and fill the band, or the selected line looks like the others (The Longest Journey).
- **High-resolution overlay**: record when each glyph was drawn and drop older glyphs that overlap newer ones, or text from the previous page shows through (Betrayal at Krondor).
- **Check where a font file came from.** The font installed with the OS and the freely licensed one can share a name; compare hashes with the official download before you bundle it. Their glyph sets differ too (Gothic, Rune Classic).
