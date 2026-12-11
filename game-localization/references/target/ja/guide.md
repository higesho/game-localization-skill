# Japanese as the target language

What changes when the target is Japanese. Distilled from patches for about 100 English PC games (titles in parentheses). Sourced facts and their codes are in [notes.md](notes.md). There is one variant: standard modern Japanese.

## 1. Scope and variants
- Tag `ja` / `ja-JP`; Windows LANGID 0x0411 (VERSIONINFO language); Steam API language `japanese`; UE3 folder `JPN`; Infinity EE folder `ja_JP`.
- No regional variants. Dialects appear only as character voice (section 5).
- Work folder `_jp\`; environment and test prefixes like `<ABBR>JP_TEST`.
- Readme in Japanese, named e.g. `読んでください.txt` ("please read"): UTF-8 with BOM, CRLF (section 10).
- Non-ASCII path test: a Documents folder shown as `ドキュメント`, and user names in kanji.

## 2. Encoding and character set
- **Character set**: kanji, hiragana, katakana, the long-vowel mark ー, punctuation 、。・「」『』（）！？：…―～, the ideographic space U+3000, plus ASCII. A game typically uses a few thousand distinct characters, nearly all in JIS X 0208. Collect the set from the whole translation (core encoding-fonts.md, 1).
- **Default scheme: EUC-JP style**, both bytes 0xA1-0xFE (EUC). Neither byte can be mistaken for ASCII syntax (`~ @ % ^ \ { |`) (Dungeon Lords, HoMM3, Arcanum, IVAN, fheroes2, LoL).
- **Keep Shift_JIS only if the game already uses it** (Hexplore, Darkest Hour). Shift_JIS trail bytes run 0x40-0x7E and 0x80-0xFC (WHATWG), so they include `\` `@` `[` `]` `{` `|` `}` `~`: ソ is 83 5C, 能 94 5C, 表 95 5C (CP932). Any parser that treats `\` or `|` as syntax breaks.
- **UTF-16 / UTF-8 engines**: use them as-is (FoT, Enforcer, SpellForce).
- **Custom double-byte ranges, dynamic slots, frequent characters as single bytes**: core encoding-fonts.md, 2 (all its cases are Japanese).
- **Unicode engines that uppercase**: move kana and kanji to 0x4E00 + index (SpellForce) or the PUA (Grimoire, Darkest Hour F0xx).
- **Avoid half-width katakana** (single bytes A1-DF in Shift_JIS, 8E xx in EUC): they collide with custom ranges and look like 1980s text.
- **Code-page conversions**: pass 932 (Shift_JIS) or 20932 (EUC-JP) explicitly, or 28591 to carry raw bytes, instead of CP_ACP (Divine Divinity, ToEE). On Japanese Windows CP_ACP is 932, so a patch can pass on a Japanese PC and fail elsewhere, and vice versa.
- **CP932 vs JIS mappings differ**: CP932 maps 81 60 to U+FF5E (fullwidth tilde), 81 7C to U+FF0D, 81 5F to U+FF3C (CP932); JIS-based converters give U+301C wave dash and U+2212 minus. Use ～ U+FF5E and － U+FF0D in the text and make the font hold what the conversion produces (a full-width minus failed in HoMM3).
- **CP932-only characters** (row 87: ①②, Ⅰ; IBM rows ED-EE, FA-FC) do not exist in EUC-JP/JIS X 0208. Avoid them in EUC builds.
- **User-editable translations**: put every CP932 character in the glyph set (Darkest Hour).
- **Byte cuts**: class initials, `%c%c%c`, first-3-bytes copies split a kanji. Force the first character to be single-byte and assert at build time (MM2's class column, MM3, Stronghold's FORCE1).

## 3. Fonts and glyphs
All free-licensed; credit them in the readme and ship OFL.txt.
- **About 8 px**: Misaki 8x8 (kanji legible at 8x8). Compress to 5-6 rows for tiny fields (Fantasy Empires' squash.py). Misaki also works for 10 px lines (FoT).
- **12-16 px**: Shinonome 12/14/16, k8x12. For tall-pixel 320x400 modes use k8x12 (Ravenloft).
- **High resolution and images**: Noto Sans JP / Noto Serif JP, BIZ UDGothic / BIZ UDMincho, Mgen+, Yawamin (proportional kana; HoMM5), Klee One (handwriting style; RealRTCW).
- **Coverage gaps**: Noto Serif JP VF lacks 岸 and ≒; fill them from Yawamin with add_missing (Arcanum, HoMM4). Official novel spellings may need rare symbols such as ゠ (double hyphen, Dragonlance names); check the font and draw the glyph if missing.
- **Cell width**: a Japanese glyph is one full-width cell, normally twice the half-width ASCII advance. In fixed-pitch games give it two columns.
- **Engines that advance by ink width** (Infinity EE): full-width fixed-pitch kana leave gaps; use a proportional font (IWDEE).
- **Punctuation**: 、。 sit in the lower-left of their cell and look detached at small sizes; add padding or adjust (Hexplore, HoMM3).
- **8 px is the floor.** When the game's font is 6-7 px or the text is dense, use the DOSBox high-resolution overlay (core encoding-fonts.md, 6) with Shinonome 12-16 (Drakkhen, Arena, MOO1).

## 4. Layout
- **Length**: Japanese uses far fewer characters than English, but each is full-width, so drawn width is often similar to the English and short labels can grow (Save 4 columns, セーブ 6). Measure with the overflow log; do not assume Japanese always fits.
- **No spaces between words.** Games that wrap only at spaces need zero-width break spaces between Japanese characters (core encoding-fonts.md, 8; Spelljammer, UFO, Interceptor, Enforcer, Eschalon 2; U+2060 to suppress, BTTF; U+200B in Godot, BaA).
- **Line-breaking rules** (kinsoku, JLReq based on JIS X 4051):
  - Never at line start: closing brackets 」』）】〕〉》, full stops and commas 。、．，, ？！, middle dots and colons ・：；, iteration marks 々ゝゞヽヾ, the long-vowel mark ー, small kana ぁぃぅぇぉっゃゅょゎァィゥェォッャュョヮヵヶ. The last three groups may be relaxed (JLReq loose); the patches keep them forbidden when the wrap is ours.
  - Never at line end: opening brackets 「『（【〔〈《.
  - Never split: ―― and ……, digit runs, ¥ or $ with the number, a number with %, Latin words, unit symbols (JLReq).
- **Practice in the patches' own wrap**: treat each character as a word; allow a break before any Japanese character; let 、。 hang past the line end rather than pushing the previous character down; bind 「 to the next character; do not break inside a katakana run; forbid a last line of one character (Krynn, HoMM2, fheroes2, SpellForce 2, Demon Stone).
- **Infinity EE**: an ASCII space plus a line break in long Japanese text drops sentences; use U+3000 or U+00A0 (BGEE, IWDEE).
- **Concatenated names** "%s %s": remove the space, or join foreign given and family names with ・ (Beyond Divinity, Divine Divinity, SpellForce 2).
- **Subtitles**: two lines at most; break at punctuation or after particles (gen_moviesub.py).
- **Numbers**: half-width digits with comma grouping 1,234 (CLDR). In prose large amounts may use 万/億 (CLDR short forms); stat fields keep digits.
- **Dates and times**: year-month-day order: 2026年12月11日, short 2026/12/11; time 18:30 (24-hour common; 午前/午後 for 12-hour) (CLDR). Reorder engine-formatted dates through the sprintf IAT if needed (Syberia's save date).
- **Currency and units**: 1,000円 or ¥1,000 (CLDR uses ¤ before the number); half-width units with no space in game text: 5km, 10kg.
- **Ordinals**: 1番目, 第1章, 1位, 1階 (1st floor); there is no suffix to append.

## 5. Register and voice
Japanese has no grammatical gender or person agreement, but self-reference, address forms and sentence endings carry gender, age, status and character. This "role language" (役割語) is how Japanese games and translated fiction write; use it, do not neutralize.
- **Character sheet fields**: gender (or "unknown"), age group, first-person form (私, 僕, 俺, あたし, わし, 拙者, 我), second-person form toward the protagonist (あなた, 君, お前, 貴様, そなた, 汝, or name + さん/様/殿), politeness level (です・ます or plain), typical endings (〜わ/〜のよ/〜かしら feminine, 〜ぞ/〜ぜ masculine, 〜じゃ old, 〜である pompous), dialect or role-language type.
- **Unknown gender**: no gendered self-reference (あたし, 俺) and no gendered endings (〜わ, 〜ぞ). Shared speaker codes (town crowds) get neutral speech.
- **Characters whose gender is given keep gendered speech.** A female knight may use 私 + plain form; a male elder 〜じゃ. Decide from evidence (review.md).
- **Protagonist party lines and player choices**: concise plain form (常体), no gendered feel, unless the game fixes the protagonist's gender; then per-gender strings (BG's dialogF; KOTOR's scan_pc/apply_pcfix).
- **Narration**: plain form. It never addresses the party as お前たち (rude "you lot"). Second-person narration (gamebooks, Ultima VI) uses あなた.
- **UI and system messages**: です・ます for messages and questions (セーブしますか？), noun phrases for labels and buttons (MS agrees for software).
- **Mapping source registers**: thee/thou and archaic speech → 汝/そなた and 〜である/〜じゃ; regal → 余/朕 sparingly; broken or creature speech → short clipped plain form, katakana for odd pronunciation; regional or class accents → light rough speech, not a real Japanese dialect unless the setting is comic.
- **Relative age**: brother/sister must become 兄/弟/姉/妹; choose and record in the sheet. Never render "sister" as 姉妹 ("sisters").
- **Titles**: Lord X → X卿, King X → X王, Sir X → サー・X or X卿; titles follow names.

## 6. Runtime-assembled text
- **Word order is SOV and modifiers come first**: "%s attacks %s" → 「%sは%sを攻撃した」; "Sword of Fire" → 「炎の剣」; "%s's %s" → 「%sの%s」. Reorder templates; for "%s %s" name parts reorder at draw time.
- **Particles do not change with the noun**, so a slot followed by が/を/に is safe once the order is right.
- **No articles**: drop a/an/the in fragments; "the %s" becomes just the noun.
- **No plural** (CLDR: only "other"). "%d item(s)" → 「%d個」. Counters depend on the noun (個, 本, 枚, 匹, 人, 冊); when the slot can hold anything use 個 or 「×%d」.
- **Lists**: "A, B and C" → 「A、B、C」 or 「AとBとC」 (reorder only when every item is translated; core translation.md).
- **Name + epithet**: "%s the Brave" → 「勇者%s」; "Lord %s" → 「%s卿」.
- **Pronoun tokens** (<PRO_HESHE>, <HIMHER>): Japanese usually drops the pronoun; render as the name, 彼/彼女, or omit, per line (IWDEE PRO tokens).
- **Verb slots** ("You %s the %s"): one template per verb; the verb goes at the end.
- **Hotkeys**: Japanese characters cannot be typed as keys. Keep the original Latin key and show it with the label, 「セーブ(S)」 or the key letter drawn before the item (MS uses 保存(S) with no space). Add it at draw time if the label is assembled.

## 7. Terms and conventions
- **Loanwords** are katakana with the long-vowel mark for -er/-or/-ar (プレイヤー, モンスター, キャラクター, コンピューター). Microsoft's guide requires it, following the 1991 cabinet notice on loanwords (MSJA); older software omitted it (コンピュータ). Choose ー forms and unify variants (katavar.py).
- **Foreign names**: katakana, ・ between given and family name (ジョン・スミス). Use official spellings from Japanese releases, novels and rulebooks first (Dungeon Lords; Dragonlance novel spellings such as レイストリン), then fan wikis (FoT, Elite).
- **Series terms**: one sheet for classes, races, alignments and spells shared by every title of a series (the D&D titles share one).
- **UI terms** used in Japanese games (sources in notes.md):

| English | Japanese |
|---|---|
| Save / Load | セーブ / ロード (保存 / 読み込み in software-like UI) |
| Settings / Options | 設定 / オプション |
| Quit / Exit | 終了, ゲームを終了 |
| Continue / New Game | コンティニュー or 続きから / ニューゲーム or はじめから |
| Yes / No / Cancel / Back / Done | はい / いいえ / キャンセル / 戻る / 完了 |
| Delete | 削除 |
| Achievements | 実績 (Steam) |
| Easy / Normal / Hard | イージー / ノーマル / ハード |
| Inventory | 持ち物, インベントリ |
| HP / MP / Level / Experience / Gold | HP / MP / レベル / 経験値 / ゴールド |

- **Short-word traps** (contextless short strings): Space (key) → スペース, not 宇宙; Save → セーブ, not 救う; Open (a door or chest) → 開ける, not 営業中; OK → OK; E/N/S/W as compass buttons → 東/北/南/西 only in a compass; a general-goods Plate → 皿 (review per ID: ui_short.py, keyfix.json).
- **Punctuation**: 、。 (not ，．); quotes 「」, nested 『』, titles of works 『』; full-width ！？ in game text (MS writes half-width ! ? in software UI; that is house style). Fiction doubles the ellipsis and dash: …… and ――. Full-width （） and ： in Japanese text. Do not add 「」 when the source has no quotes (SpellForce).
- **Digits and Latin letters**: half-width. No full-width alphanumerics.
- **Spaces**: none between Japanese words and none between Japanese and alphanumerics in game text (MS inserts one in software; house style).
- **Kanji level**: stay within 常用漢字 for general text (MSJA lists it as a reference); write rarer words in kana. No ruby is available in patches.
- **Typed keywords and answers**: 「町長（MAYOR）」 ("mayor (MAYOR)"); riddle prompts add 「答えは英語で入力」 ("enter the answer in English"). Copy-protection answers: 「（答え：…）」 ("(Answer: ...)").

## 8. Review lints
```
[｡-ﾟ]                                  half-width katakana
[０-９Ａ-Ｚａ-ｚ]        full-width alphanumerics (use half-width)
(?<=[぀-ヿ一-鿿])[,.](?=\S)      Western comma or period inside Japanese
\.\.\.|(?<!…)…(?!…)                              ASCII or single ellipsis (fiction uses ……)
(?<!―)―(?!―)                                     single dash where ―― is meant
(?<=[぀-ヿ一-鿿]) (?=[぀-ヿ一-鿿])   space between Japanese characters
(?<=[぀-ヿ一-鿿])[!?]            half-width ! ? after Japanese
「[^」]*$|^[^「]*」                              unbalanced brackets in one unit
[A-Za-z]{4,}                                     leftover English (allowlist names, HP, OK, keys)
お前たち|おまえたち|貴様ら                        rude plural "you" (flag in narration)
(わ|わね|わよ|のよ|かしら)[。！？」]               feminine endings (check against sheet gender)
(ぞ|ぜ)[。！？」]|俺|あたし|僕                     gendered forms (check against sheet)
(です|ます)。.*(だ|である)。|(だ|である)。.*(です|ます)。   politeness mixed in one unit
[ァ-ヶー]{2,}                                      katakana words: normalize (drop ー, ヴ→ブ, ・) and compare variants
```
Also: first-person form differs from the character sheet; glossary term missing; 「」 present when the source has no quotes.

## 9. Drawn-text checks in tests
- Read every screen at full size; compare drawn kanji with the translation character by character (tools: drawn.txt).
- **Shifted text**: a lead byte eaten by a control code makes every following character wrong (MOO2). Looks like random kanji.
- **Half glyphs**: a trail byte drawn as ASCII, or a character split at a byte limit (MM2 class names).
- **Mojibake patterns**: UTF-8 read as Shift_JIS shows 縺 繧 繝 runs; Shift_JIS read as cp1252 shows runs of ƒ and ‚; EUC read as Shift_JIS shows half-width katakana.
- **Tofu or blanks** for characters missing from the atlas (岸, ≒, ゠, ①).
- **Kinsoku**: no line starting with 」。、ー or a small kana; no line ending with 「.
- **Break spaces** visible as gaps, or English words broken mid-word.
- **Hotkey letters** present before or after each menu item.
- **Clipping**: kanji cut at the bottom (raise line height and fix positions computed from it, EoB1).

## 10. Release checklist additions
- [ ] Readme `読んでください.txt` in UTF-8 with BOM and CRLF (Notepad on older Windows reads it correctly).
- [ ] Japanese file names in the zip stored as CP932 without the UTF-8 flag, for the built-in extractor of Japanese Windows and older Japanese tools; extract once with two tools to confirm.
- [ ] VERSIONINFO language 0x0411.
- [ ] Non-ASCII path test with `ドキュメント` and a kanji user name; EUC or SJIS file names go through W-series APIs (HoMM3 save folders).
- [ ] Save-folder and profile names stay English (BG2EE).
- [ ] Name entry: Japanese input works (IME box, UA's F12) or the page says entry is ASCII-only.
- [ ] Font credits (Misaki, Shinonome, Noto, etc.) and OFL.txt included.
- [ ] Tested on a non-Japanese system locale if any code path relies on CP_ACP.
