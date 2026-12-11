# Simplified Chinese as the target language

What changes when the target is Simplified Chinese for mainland China (zh-Hans, zh-CN), the only variant here. Traditional Chinese (Taiwan, Hong Kong) is a separate target: target/zh-hant/. Titles in parentheses are cases from earlier patches; sourced facts and codes are in [notes.md](notes.md).

## 1. Scope and variants
- Tag `zh-Hans` / `zh-CN`; LANGID 0x0804; VERSIONINFO Translation 0x0804 with charset 1200 (936 is common but not in Microsoft's charset table) (LCID). Steam API language `schinese` (ST); Infinity EE folder `zh_CN`; UE3: the folder the game's own Chinese build expects (often `CHN`, unconfirmed).
- **Never mix with Traditional.** zh-Hant is made by phrase-level conversion (OpenCC s2twp) plus regional vocabulary and review, never character substitution: 发 → 發/髮, 后 → 後/后, 干 → 幹/乾/干 (OCC). Taiwan or Hong Kong fan text reused here needs the same care plus mainland terms and punctuation.
- Work folder `_zh\` (`_zhs\` if a zh-Hant patch shares the game folder); test prefix `<ABBR>ZH_TEST`.
- Readme in Simplified Chinese: `README_zh.txt` (safest) or `说明.txt` (common); UTF-8 with BOM, CRLF.
- Non-ASCII path test: a hanzi user folder (张伟) and the Documents folder shown as 文档.
- Leftover support to search for: `zh_CN`, `zh-Hans`, `schinese`, `CHS`, `CHN`, code pages 936/54936, 0x804, SimSun, SimHei, 微软雅黑. Official zh-CN text (consoles, mobile, China-market PC): terms only, never copied.

## 2. Encoding and character set
- **Character set**: Simplified hanzi in 通用规范汉字表 forms (8,105 characters; level 1 = 3,500) (TGS); the full-width punctuation of section 7 plus 【】 ～; half-width Latin and digits. If players can edit the translation, ship all of GB2312 (or level 1 plus everything used).
- **GB2312 (6,763 hanzi) covers nearly all game text but not every name**: 啰 镕 喆 堃 珺 瞭 囧 犇 昇 玥 赟 甦 垚 are GBK-only (WP). Check those and — ～ · € before choosing.
- **Default for byte-oriented games: EUC-CN**, lead 0xA1-0xF7, trail 0xA1-0xFE (WP); neither byte collides with ASCII syntax. With your own glyphs, map extra characters into unused cells through a frozen table.
- **GBK / CP936 only if the game already uses it or the text needs it.** Trail bytes 0x40-0x7E and 0x80-0xFE can be `\` `@` `[` `|` `{` or letters; 118 GBK characters end in 0x5C (CP, WP). Every byte scanner (escapes, `%`, path splitting, uppercasing, wrap, markup) must skip trail bytes. CP936 single byte 0x80 is €.
- **GB18030** four-byte sequences (81-FE 30-39 81-FE 30-39) only occur outside GBK; avoid them unless the engine is GB18030-aware. GB 18030-2022 is mandatory since 2023-08-01 (SAMR).
- **Big5 is Traditional**: never for this target.
- **Code pages**: 936 (GBK), 54936 (GB18030), 20936, 51936 (EUC-CN) (CP). Pass yours explicitly, never CP_ACP: old Chinese games assumed 936 and show 乱码 elsewhere (WP). Test with the UTF-8 beta option too.
- **Byte cuts**: fixed byte counts leave a lone lead byte that eats the next character; force single-byte first characters, assert at build time (MM2, Stronghold). A byte limit holds 2 bytes per hanzi in GBK, 3 in UTF-8.
- **Input**: IME text arrives as WM_CHAR; scancode or DirectInput-only games get no Chinese (IME).

## 3. Fonts and glyphs
Free licences only (FONT).
- **8-10 px**: Fusion Pixel 8 px (all GB2312 hanzi) or 10 px (88.6%: check the set). Ark Pixel 10 px is not usable for Chinese.
- **12-16 px**: Fusion Pixel 12 px (99.1% of GB2312), Ark Pixel 12 px (94.7%), GNU Unifont 16x16. 320x400 modes: a 12 px-tall font (Ravenloft).
- **High resolution and images**: Noto Sans/Serif SC, Source Han Sans/Serif CN (full GB 18030), LXGW WenKai 霞鹜文楷 (handwritten).
- **Do not use**: Zpix 最像素 (paid commercial use, no modification); SimSun, SimHei, Microsoft YaHei.
- **Simplified glyph forms**: Japanese or Traditional builds draw shared code points differently (门 骨 直 角); use the SC / CN build.
- **Size**: complex hanzi blur below about 12 px; prefer 12 px+ for running text and the DOSBox overlay when the game draws at 8 px (core encoding-fonts.md, 6; Drakkhen, MOO1).
- **Cells**: hanzi and full-width punctuation are one em; —— and …… two. Mainland punctuation sits lower left in the cell (CLREQ); pad it at small sizes (Hexplore, HoMM3).
- **Gaps**: fill rare name characters from a second free font (Arcanum, HoMM4).

## 4. Layout
- **Length**: about 0.36x the characters of English, but each hanzi is about two Latin widths: drawn width about 0.65x for long text, about 0.8x for labels of 10 characters or less (MEAS). Labels can still overflow; measure in pixels.
- **No spaces between words**: space-only wraps need zero-width break spaces between hanzi (core encoding-fonts.md, 8), never before closers or after openers.
- **避头尾 (GB34, CLREQ)**:
  - Never at line start: 。，、；：？！, closing ” ’ ） 》 】 〉, connectors, ·.
  - Never at line end: opening “ ‘ （ 《 【 〈.
  - Never split: …… and ——, a number and its %, ° or currency sign, Latin words, numbers (GB35).
  - Fix order: squeeze punctuation, hang it (allowed in Simplified horizontal text), then push a character down (CLREQ).
- **Our own wrap**: each hanzi is a word; let 、。，hang; bind openers to the next character.
- **Infinity EE**: use U+3000 or U+00A0, not an ASCII space, in long Chinese text (BGEE).
- **"%s %s" names**: remove the space; join foreign name parts with · (哈利·波特).
- **Hanzi/Latin spacing**: CLREQ allows up to ¼ em or U+0020. Minecraft zh_cn mostly has none (311 vs 13), Steam schinese uses one (786 vs 8) (MEAS). Choose per title; lint it.
- **Subtitles** (Netflix house style, NF): 2 lines of 16 characters, 9 characters/s; commas and full stops become a space (details in notes.md). Break at punctuation and phrase boundaries.
- **Numbers** (only where the engine formats them): 1,234.5; 50% (CLDR). Arabic numerals for measures and numbering, Chinese numerals in set phrases (星期五, 三四个月); 4-digit numbers may stay ungrouped; ranges 9亿～16亿, not 9～16亿 (GB35). 万/亿 for large amounts if the style sheet says so (CLDR); stat fields keep digits.
- **Dates and times**: 2026年12月11日, short 2026/12/11 (CLDR) or 2026-12-11 (GB35); 24-hour HH:mm.
- **Currency and units**: ¥1,234.56 (CLDR); do not convert in-game money; 5km, 10kg; ranges 25～30g; year spans with — (GB34).
- **Ordinals**: 第1章, 第3名, 1级 or 等级1 (pick one), 3楼.

## 5. Register and voice
Chinese marks character through address, self-reference, word choice and sentence-final particles. Use them; do not neutralize.
- **The player**: in-game UI and narration usually say 你 (Minecraft: 你 201, 您 0); polite service text 您 (Steam: 您 1,031, 你 6) (MEAS). Microsoft (house style) says 你 and drops pronouns where meaning survives (MS). Pick one for the UI.
- **Character sheet fields**: gender (or "unknown"); address to the player (你 / 您 / 阁下 / 少侠 / 大人 / title); self-reference (我, 在下, 本座, 老夫, 咱, 俺, 朕, 本王, 吾); formality; final particles (啊 呢 吧 嘛); dialect or broken speech.
- **Unknown gender**: no gendered or archaic self-reference without evidence; shared speaker codes (town crowds) get a neutral voice.
- **Characters keep the original's gender**: 他 / 她 / 它 (things, animals) / 祂 (deities); 他 for unknown or mixed, 他们 for mixed groups, 它们 for things (TA, CG).
- **Player gender**: differing lines (兄弟/姐妹, 先生/女士, 小伙子/姑娘, 他/她) get one string per gender: dialog/dialogF (BG/EE) or a draw-time gender token. Never merge them into neutral wording.
- **Party lines and choices**: concise plain speech, no strong flavour unless the original gives one. **Narration**: plain 白话; 你 in second-person narration.
- **UI**: noun phrases for buttons (保存, 设置); full sentences for messages (确定要退出游戏吗？).
- **Setting**: medieval and high fantasy take a light 古风 (four-character phrases, 阁下, 在下, 何故; 尔等, 朕 for archaic or royal speech, gods, oaths); modern and sci-fi plain 白话. No wuxia jargon (江湖, 内力, 大侠) in Western settings unless the original has that tone.
- **Kinship**: choose sister → 姐姐/妹妹, cousin → 堂/表 + 兄弟姐妹, uncle → 叔叔/伯伯/舅舅; record it in the sheet.

## 6. Runtime-assembled text
- **Counts need a classifier**: %d 枚金币, %d 点伤害, %d 把剑, %d 位用户 (MS, CG); 个 does not fit everything (两瓶酒). Templates taking different nouns need a classifier tag per noun resolved at draw time, or 金币 ×%d / 金币：%d.
- **们 only on people**, never after a numeral or on things (剑们) (CG). No plural agreement otherwise.
- **Head-final order**: Long Sword → 长剑; Sword of Fire → 火焰之剑; %s's %s → %s的%s; time and place before the verb; "You hit %s for %d damage" → 你对%s造成了%d点伤害. Reorder whole templates.
- **No articles**: "the %s" is the noun.
- **Aspect, not tense**: "Opened" is 已打开 in a status line, 打开了 in a log; translate fragments by context.
- **Spaces**: remove the separators English templates insert; hanzi/Latin spacing per section 4.
- **Lists**: "A, B and C" → A、B和C, only when every item is translated (core translation.md).
- **Epithets**: "%s the Brave" → 勇者%s. **Pronoun tokens** (<PRO_HESHE>): 他/她 from the character's gender, or the name.
- **Verb slots** ("You %s the %s"): one template per verb; prefer whole-sentence keys over fragments.

## 7. Terms and conventions
- **Mainland vocabulary only** (OCC, ST, MC; full list in notes.md):

| Concept | zh-CN (use) | zh-TW (avoid) |
|---|---|---|
| software / program / file / folder | 软件 / 程序 / 文件 / 文件夹 | 軟體 / 程式 / 檔案 / 資料夾 |
| mouse / screen / video / cursor | 鼠标 / 屏幕 / 视频 / 光标 | 滑鼠 / 螢幕 / 影片 / 游標 |
| network / information / data / memory | 网络 / 信息 / 数据 / 内存 | 網路 / 資訊 / 資料 / 記憶體 |
| default / menu / server / activate | 默认 / 菜单 / 服务器 / 激活 | 預設 / 選單 / 伺服器 / 啟用 |
| save / load / settings | 保存 / 加载 / 设置 | 儲存 / 載入 / 設定 |
| user / login / window / interface | 用户 / 登录 / 窗口 / 界面 | 使用者 / 登入 / 視窗 / 介面 |

- **Game and UI terms** (sources in notes.md):

| English | zh-CN |
|---|---|
| New Game / Continue | 新游戏 / 继续 |
| Save / Save data / Load | 保存 / 存档 / 载入, 加载 (加载中…) |
| Settings / Options / Controls | 设置 / 选项 / 按键控制 |
| Quit Game / Back to Game / Back | 退出游戏 / 回到游戏 / 返回 |
| OK / Cancel / Yes / No | 确定 / 取消 / 是 / 否 |
| Delete / Pause / Achievements | 删除 / 暂停 / 成就 |
| Inventory | 物品栏 (MC) |
| Easy / Normal / Hard | 简单 / 普通 / 困难 |
| Level / Experience / Health | 等级 / 经验值 / 生命值 |
| Attack / Armor / Skill / Equip / Quest | 攻击 / 护甲值 / 技能 / 装备 / 任务 |

- **Abbreviations**: HP, MP, XP, AC, Lv often stay Latin (最大HP, MP不足) (FL); full forms 生命值, 法力值, 经验值, 等级. One choice per title.
- **D&D**: no official Simplified Chinese rulebook (DND); take the community terms and Baldur's Gate 3 class names in notes.md (FV) into the series sheet.
- **Names**: established mainland renderings first (official releases, tie-in novels; 名从主人, 约定俗成), else Xinhua transliteration (《世界人名翻译大辞典》) (WEN). Mainland and Taiwan forms differ (普京 / 普丁). Meaningful place names may be translated (Blackwater → 黑水); record each name once. Technical terms: 术语在线 (CNT).
- **Short-word traps**: Space → 空格键, not 太空; Save → 保存, not 拯救; Open (door) → 打开, not 营业中; OK → 确定; E/N/S/W → 东/北/南/西 only on a compass; general-goods Plate → 盘子, Scales → 天平; Divine Host → 大军/圣军 (ui_short.py, keyfix.json).
- **Punctuation** (GB34): full-width ，。、；：？！（） after hanzi (Minecraft and Steam have no half-width cases; MEAS); “ ” outer, ‘ ’ inner, never 「」; 《》 for works and software, nested 〈〉; —— and …… in prose (Minecraft UI uses a single …, never "..."; MEAS); · (U+00B7) in names, not ・ or •. Microsoft's half-width `: ! ? ( )` is house style (MS). No quotes the source lacks (SpellForce).
- **Digits and Latin**: half-width; no full-width ＨＰ １２.
- **Hotkeys**: hanzi cannot be keys. Show a Latin key with the label: 新游戏(N) or [N] 新游戏 (Microsoft: 退出(&E), no space). Keep original letters where code compares them; unique per menu.
- **Typed keywords and answers**: 镇长（MAYOR）, plus 请用英文输入答案 ("type the answer in English") unless the patch accepts Chinese. Copy-protection answers: （答案：…）.

## 8. Review lints
```
[぀-ヿ々]   kana or 々 (Japanese contamination)
[気様図検歩円駅対]   Japanese-only kanji forms
[說為這個們後裡點開關體會來時對]   common Traditional forms (full check: OpenCC t2s changes the line)
軟體|软体|滑鼠|資訊|资讯|程式|檔案|档案|預設|预设|螢幕|萤幕|伺服器|解析度|使用者|登入|視窗|视窗|網路|网路|硬碟|列印|選單|选单|字型|介面   Taiwan/HK vocabulary (影片 = film is valid)
(?<=[一-鿿])[,.?!:;()]   half-width punctuation after hanzi
\.\.\.|。。。   ASCII or period ellipsis
(?<!…)…(?!…)   single … in prose (UI may keep it)
(?<!—)—(?!—)|--   single dash or -- where —— is meant
["']   straight quotes outside markup
[「」『』]   Taiwan-style quotes
[・•]   wrong interpunct (use ·)
\s+[，。、；：？！）》”]   space before full-width punctuation
[一-鿿] [A-Za-z0-9]|[A-Za-z0-9] [一-鿿]   hanzi/Latin spacing (flag what the style sheet forbids)
\d+(剑|金币|伤害|药水|物品)   number without classifier (extend from the glossary)
\d+们|(剑|物品|武器|怪物)们   们 after a numeral or on things
的[^，。！？]{0,6}的[^，。！？]{0,6}的   stacked 的 (translationese)
进行|作出|一个   density per line; flag outliers only
[A-Za-z]{4,}   leftover English (allowlist names, HP, OK, keys)
```
Script checks: 他/她 against sheet gender; 他/他们 for things; 您 and 你 mixed within one speaker; self-reference against the sheet; several transliterations of one name (艾伦 / 阿伦 / 亚伦); glossary term missing; characters outside GB2312/GBK or the built font (NOT_IN_CHARSET).

## 9. Drawn-text checks in tests
- Read every screen at full size, character by character. Log code units in hex beside the text in drawn.txt, so a wrong GBK pair or missing glyph shows.
- **Shifted pairs**: a pair split one byte off turns the rest of the line into other, valid-looking hanzi.
- **乱码**: GBK read as Big5 or the reverse gives plausible nonsense; GBK read as cp1252 gives Latin-1 runs (ÄãºÃ for 你好); UTF-8 read as GBK gives runs like 浣犲ソ.
- **Tofu, "?" or blanks**: diff the drawn set against the font; gaps hide in rare names (镕 喆 堃 啰) and punctuation (“ ” — … · 《》).
- **Half-glyph cuts** in names and list columns at maximum length; **避头尾** violations (section 4).
- **Glyph forms**: 说 not 說; no Japanese shapes (compare 门 骨 直).
- **Test string** per font and size, read at native size: `“测试”……——《标题》·鼠标、存档；你好！` plus rare name characters.

## 10. Release checklist additions
- [ ] Readme in Simplified Chinese, UTF-8 with BOM and CRLF (Chinese-locale editors otherwise read GBK).
- [ ] Zip names ASCII where possible; else UTF-8 with the UTF-8 flag or GBK without it, never mixed.
- [ ] VERSIONINFO 0x0804, charset 1200.
- [ ] Every character exists in every font and size that draws it (build fails on a miss); Simplified forms, legible at the smallest size.
- [ ] 避头尾 respected (section 4).
- [ ] GBK builds: every byte scanner skips trail bytes.
- [ ] Non-ASCII path test with a hanzi user name and 文档; multibyte file names via W-series APIs (0x5C trail bytes; A-series garbles on non-936).
- [ ] Tested on a non-936 locale if any path uses CP_ACP.
- [ ] Typed input accepts IME input, or the readme says ASCII only.
- [ ] Font credits (Fusion Pixel, Noto/Source Han, LXGW WenKai...) and OFL.txt included.
