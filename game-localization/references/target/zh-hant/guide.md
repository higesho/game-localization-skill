# Traditional Chinese as the target language

What changes when the target is Traditional Chinese. Default variant: Taiwan (zh-TW); Hong Kong (zh-HK) is noted where it differs. Simplified Chinese is a separate target (target/zh-hans/). Sourced facts and their codes are in [notes.md](notes.md).

## 1. Scope and variants
- Tags `zh-Hant`, `zh-TW` (default), `zh-HK`. LANGID 0x0404 zh-TW, 0x0C04 zh-HK (0x1404 zh-MO, 0x7C04 zh-Hant) (MS-LCID). Steam API language `tchinese` (STEAM). Leftover support in exes: search `zh_TW`, `zh-Hant`, `CHT`, `TChinese`, `Big5`, `cp950`, MingLiU, JhengHei.
- **Default zh-TW**: Taiwan vocabulary, MOE glyph forms, 「」. Hong Kong players read Taiwanese text and many publishers ship one Traditional text for both (PS). A zh-HK build changes vocabulary (喪屍, 返回主畫面, 遊戲選單, 畫面質素; MC), the glyph subset (Noto CJK HK) and date order (d/M/y); make it from zh-TW with postfix_hk.tsv plus a hand-reviewed diff.
- **Translate from the source, never by converting a Simplified translation.** OpenCC s2t/s2tw/s2twp convert characters and some phrases (OCC), not mainland vocabulary, grammar, idioms, transliterations or register; one-to-many characters (发 → 發/髮, 后 → 後/后, 干 → 乾/幹/干) need context.
- State the variant in the style sheet and the readme.
- Work folder `_zh\` (`_zht\` if a Simplified build shares the folder); test title `XXZH-TEST <pid>`; redirect folder `<abbrev>_ZH`.
- Non-ASCII path test: a hanzi profile name (王小明); Documents shows as 文件.

## 2. Encoding and character set
- **Character set**: hanzi (a few thousand per game; collect from the whole translation, core encoding-fonts.md, 1), ，。、；：？！「」『』《》〈〉（）, ……, ──, ～, ×, the 間隔號, ASCII digits and Latin (names, HP, MP, XP).
- **Big5 / CP950**: lead 0xA1–0xF9 (0x81–0xFE declared in CP950); trail 0x40–0x7E and 0xA1–0xFE (CP950, B5). Trail bytes 0x40–0x7E are ASCII: `@`, A–Z, `[ \ ] ^ _`, the backtick, a–z, `{ | } ~`.
- **88 CP950 characters end in 0x5C**: 許 B35C, 功 A55C, 蓋 BB5C, 餐 C05C, 淚 B25C, 擺 C25C, 閱 BE5C, 珮 AF5C, 豹 B05C (CP950). C literals, path splitting and script escapes break on them; toupper rewrites trail a–z; `^ @ ~ { } |` markers fire inside words.
- **Default scheme: custom double-byte code, both bytes ≥ 0xA1** (94×94 = 8,836 slots), assigned from the collected set and frozen in codes.json.
- **Keep Big5/CP950 only if the game already uses it** (an official Taiwan/HK edition); audit every single-byte inspection (core encoding-fonts.md, 3), including relocated strings ending in a 0x5C trail byte.
- **UTF-8 / UTF-16 engines**: as-is. Bytes per hanzi: 2 in Big5/custom codes, 3 in UTF-8.
- **Outside CP950** but common: 堃 喆 峯 着 脚 綫, Cantonese 嘅 啲 咗 嚟 嘢 (all in Big5-HKSCS), ™ © ® ½ ² (CP950). With a CP950 path fail the build (NOT_IN_CP950) and replace or change encoding. CP950 adds ETen F9D6–F9FE (碁 銹 裏 墻 恒 粧 嫺, box drawing) and € A3E1.
- **Code page**: pass 950 instead of CP_ACP (MS-CP); HKSCS characters need a Unicode path.
- **Glyph forms**: Taiwan MOE forms (常用國字標準字體表), Hong Kong reference forms (香港電腦漢字參考字形) (FONTS). Japanese fonts (Misaki, Shinonome, k8x12, BIZ UD) and mainland subsets draw shared code points in foreign shapes and lack Traditional characters.

## 3. Fonts and glyphs
All free-licensed; credit them and ship OFL.txt (FONTS). Never ship Microsoft JhengHei, MingLiU, DFKai-SB; runtime OS fonts must have Traditional forms.
- **8 px**: Fusion Pixel 8 px, zh_hant / zh_tw variant (OFL). Hanzi at 8 px are barely legible: prefer 10–12 px or the DOSBox overlay (core encoding-fonts.md, 6) with 12–16 px glyphs.
- **10–12 px**: Fusion Pixel 10/12 px (zh_tw / zh_hk), Cubic 11 俐方體11號 (OFL; from M+ 12r; 4,808 MOE common characters + all 5,401 Big5 level-1). 320x400 modes need 12–16 px (Ravenloft).
- **16 px**: GNU Unifont (OFL / GPL 2+ with font exception).
- **High resolution and images**: Noto Sans/Serif CJK TC (HK for zh-HK), Source Han Sans/Serif TC, LXGW WenKai TC (handwriting; inherited forms, merges 真/眞, not MOE forms), jf open 粉圓 (rounded; hanzi from Kosugi Maru, Apache-2.0).
- **Coverage**: check every font against the collected set; fill from Noto CJK TC or Unifont (add_missing).
- **Punctuation position**: Taiwan/HK centre 。，、 in the cell; mainland fonts put them lower left (MOE-P, CLREQ). Pad around punctuation at small sizes (Hexplore, HoMM3).

## 4. Layout
- **Length**: fewer characters than English, but full-width and ≥ 12 px, so pixel width is often similar and lines get taller; short labels can widen (OK → 確定).
- **No spaces between words**: space-only wraps need zero-width break spaces between hanzi (core encoding-fonts.md, 8).
- **避頭尾** (CLREQ, MOE-P):
  - Never at line start: 、，。：；！？ 」』”）》〉, the 間隔號, connectors, solidus.
  - Never at line end: 「『“（《〈.
  - Never split: ── and …… (strict level also keeps them off the line start), a Latin word, a number from %, ‰, ° after it, currency and +/− from the number after them.
  - No hanging punctuation in horizontal text: push the previous character down; overhang only into box padding (CLREQ).
  - No lone character or lone 。 on the last line (MOE-P).
- **Spaces next to Latin and digits**: none in books and games (NF: 1992年); MS-ZHT puts a half-width space (2021 年 3 月 14 日; house style); CLREQ allows up to 1/4 em. Decide in the style sheet. Never a space before full-width punctuation.
- **Infinity EE**: ASCII space + line break in long CJK text drops sentences; use U+3000 or U+00A0 (BGEE, IWDEE).
- **Subtitles** (NF, close to Taiwanese TV): 2 lines × 16 characters, one line unless over 16, bottom-heavy; adults 9 characters/s (children 7); no 、，。 at a line end; no !? ?? !!; break at punctuation or between phrases.
- **Numbers**: 1,234.5; zh-TW compact 1.2萬, 3億, zh-HK 12K, 3M (CLDR). NF: half-width digits, no comma in four-digit numbers, round numbers in characters (五千, 四十億), never mixed (五千2百).
- **Dates and times**: zh-TW y/M/d (2026/3/14), zh-HK d/M/y; long 2026年3月14日 星期六; 下午3:05, HH:mm also listed; weekdays 星期日…, short 週日 (CLDR). Never convert 民國 years (NF).
- **Currency**: zh-TW $1,234.00 (NT$ / 新台幣 if ambiguous); zh-HK HK$1,234.00 / 港元 (CLDR).

## 5. Register and voice
No verb politeness forms: register lives in address, self-reference, particles and diction. Write it as Taiwanese games, novels and comics do; do not neutralize.
- **Player address 你** in menus, tutorials, system messages (MC, RC). 您 for legal/account text, shop-clerk politeness, polite NPCs. MS-ZHT's 您 everywhere is software house style; NF uses 你.
- **Character sheet fields**: gender (or "unknown"), kind (person, animal, deity, thing), address to the player (你 / 您 / 閣下 / 汝 / name + title), self-reference (我, 本王, 朕, 在下, 老夫, 俺, 咱, 本姑娘, 小的, 老子), sentence particles (啊 吧 呢 嘛 喔 啦 casual), classical particles (之 乎 也 矣) and four-character phrases for old or noble speakers, 武俠 address (閣下, 姑娘, 少俠, 前輩, 晚輩) only where the setting supports it.
- **Unknown gender**: no gendered self-reference (本姑娘, 老子), no classical or 武俠 style without evidence; shared speaker codes (crowds) get plain speech.
- **Pronouns follow the original**: 他 male, 她 female, 牠 animal, 祂 deity, 它 thing (NF, MOE-D). 妳 is the MOE form for a woman (MOE-D): per title, 妳 for every female addressee or 你 throughout; record it. Do not reword to avoid 他/她 or use 其 for 他的/她的 (MS-ZHT rule, not adopted).
- **Player gender**: 他/她, 兒子/女兒, 先生/小姐, 少爺/小姐; one string per gender token (BG's dialogF); add a token if the engine has none.
- **Kinship**: brother 哥哥/弟弟, sister 姊姊/妹妹, cousin 堂/表, uncle 伯/叔/舅; decide and record.
- **UI**: labels as nouns or short verbs (儲存, 讀取, 設定); messages plain (無法…, 找不到…, 記憶體不足; MS-ZHT).
- **Tone**: no modern slang (超、很扯、OK啦) in a medieval setting unless the original is slangy; profanity at the original's strength.

## 6. Runtime-assembled text
- **Modifiers first**: Sword of Fire → 火焰之劍; Merlin's Staff → 梅林的法杖; "You hit the orc with %s" → 你用%s擊中了獸人. Reorder templates; do not translate fragments.
- **No articles, agreement or plural** (CLDR: only "other"). Drop a/an/the; 們 only for people when number matters (never 劍們).
- **Measure words** with numbers and demonstratives: 一把劍, 三瓶藥水, 兩位騎士, 這隻龍, %d枚金幣. Tag item nouns with their measure word ("%d%s%s"), or "%s ×%d" in inventories; 個 only where natural. MS-ZHT: "%d 位使用者".
- **Noun tags also carry 他/她/牠/祂/它** for pronoun slots (<PRO_HESHE>): the name, the right pronoun, or nothing.
- **Lists**: A、B和C (和/與/及 before the last, no serial comma); reorder only when every item is translated (core translation.md).
- **Spaces around %s**: remove them when the inserted text is Chinese; "%s %s" name parts join without a space or with the 間隔號.
- **Name + epithet**: "%s the Brave" → 勇者%s.
- **Hotkeys**: keep the Latin key and show it: 離開(Q), "[Q] 離開" (MS-ZHT 結束(&T)). Add it at draw time if the label is assembled.

## 7. Terms and conventions
- **Taiwanese vocabulary, never mainland** (STEAM, MC, WES):

| English | zh-TW | zh-HK | zh-CN (avoid) |
|---|---|---|---|
| Save / Load | 儲存 / 讀取, 載入 | 儲存 | 保存 / 加载 |
| Settings / Options / Default | 設定 / 選項 / 預設 | same | 设置 / 默认 |
| Quit Game / Back to Title | 離開遊戲 / 返回標題畫面 | 返回主畫面 | 退出游戏 |
| Game Menu / Controls | 遊戲目錄 / 按鍵設定 | 遊戲選單 | 游戏菜单 |
| Mouse / Fullscreen / Screen | 滑鼠 / 全螢幕 / 螢幕, 畫面 | same | 鼠标 / 全屏 / 屏幕 |
| Graphics quality / Screenshot | 畫質 / 螢幕擷圖 | 畫面質素 | 图像品质 / 截图 |
| Achievements / Inventory | 成就 / 物品欄 | 物品欄 | 物品栏 |
| HP / Max Health / XP / Level | 生命值 / 最高生命值 / 經驗值 / 等級 | 最大生命值 | 最大生命值 |
| Attack / Damage / Armor | 攻擊 / 傷害 / 盔甲 | 護甲值 | 护甲值 |
| Difficulty / Easy / Hard | 難易度, 難度 / 簡單 / 困難 | 難易度 | 难度 |
| Zombie | 殭屍 | 喪屍 | 僵尸 |
| Software / Program / Video / Network | 軟體 / 程式 / 影片 / 網路 | | 软件 / 程序 / 视频 / 网络 |
| Folder / File / Help / Info | 資料夾 / 檔案 / 說明 / 資訊 | | 文件夹 / 文件 / 帮助 / 信息 |

- PlayStation's 保存資料 (saved data) is an accepted platform term (PS); otherwise 保存 for saving is mainland.
- **Short-word traps**: Space (key) → 空白鍵, not 太空; Save → 儲存, not 拯救; Open → 開啟, not 營業中; OK → 確定, not 普通; E/N/S/W → 東/北/南/西 only on a compass; general-goods Plate → 盤子, not 板甲; Scales → 秤, not 鱗片; Divine Host → 神聖大軍 (ui_short.py, keyfix.json).
- **Names**: one transliteration per name; established Taiwanese forms first (official zh-Hant releases, novels published in Taiwan), then NAER place names (雪梨, 紐西蘭, 波士尼亞; NAER); established forms for historical and mythical figures (NF). 間隔號 between given name and surname (馬克．吐溫, MOE-P) if the style sheet chooses it; NF forbids it in subtitles.
- **Punctuation** (MOE-P): full-width centred 。，、；：？！; 「」 outer, 『』 inner, final mark inside the closing quote when the whole sentence is quoted; 刪節號 ……; 破折號 ──; 《》 works, 〈〉 chapters (《書名．篇名》); ～ for ranges; 、 between list items. No 「」 the source lacks (SpellForce). House styles: NF single …; MS-ZHT "...", no ── (looks like 一), half-width ":" in UI; games follow MOE-P.
- **Digits and Latin**: half-width only.
- **Characters**: fix 裡/裏 and 台/臺 per title; 后 only for "queen".
- **Abbreviations**: keep HP / MP / XP / Lv. in Latin where tight, or 生命, 法力, 經驗, 等級; record it.
- **Typed keywords**: input needs an IME (注音, 倉頡, 速成; IME) old games cannot receive: 「鎮長（MAYOR）」 + 「請以英文輸入答案」; copy-protection answers 「（答案：…）」.

## 8. Review lints
```
[这们说还时发为么应进对个东门车书长马鱼鸟龙]   Simplified-only (full set: changes under OpenCC t2s, not itself Traditional)
视频|視頻|软件|軟件|默认|默認|鼠标|鼠標|屏幕|菜单|菜單|网络|網絡|硬件|程序|打印|激活|登录|登錄|视图|質量|质量   mainland terms
信息|文件(?!夾)|保存(?!資料)                   mainland senses of information / file / save (check)
后(?![妃宮冠座])|干(?![涉擾預戈])               one-to-many conversion errors (後, 乾/幹)
[説歩様気絵円の]|(?<=[一-鿿])(様|殿)(?!下)    Japanese forms and honorifics
(?<=[一-鿿])[,.?!:;](?=\S)                      half-width punctuation after hanzi
["“”‘’]                                         Western quotes (use 「」『』)
\.\.\.|(?<!…)…(?!…)                             ASCII or single ellipsis
(?<!─)─(?!─)|—                                  single dash where ── is meant
(?<=[一-鿿]) (?=[一-鿿])                        space between hanzi
 (?=[，。、；：？！」』）》])                    space before full-width punctuation
[０-９Ａ-Ｚａ-ｚ]                                full-width alphanumerics
%d\s*%s                                         count without a measure word
一個(?=[^，。]{0,4}(人|士|者|師|員|兵))          一個 for a person (一位/一名)
^(?=.*您)(?=.*你)                               您 and 你 in one unit
[他她牠祂它]|妳                                   compare with the sheet and the 妳 policy
喪屍|畫面質素|返回主畫面|遊戲選單                Hong Kong terms in a zh-TW build (reverse list for zh-HK)
[A-Za-z]{4,}                                    leftover English (allowlist names, HP, OK, keys)
```
Also: self-reference changing within a character; name variants (雷斯/萊斯); a term written two ways; 的/地/得, 在/再, 做/作, 帳/賬; translationese (chains of 的, 被 overuse, 當…的時候, 一個 before every noun, a pronoun in every sentence).

## 9. Drawn-text checks in tests
- Read every screen at full size; compare drawn hanzi with the translation character by character (drawn.txt with bytes in hex shows broken trail bytes).
- **Garbage after a hanzi**: a trail byte eaten by a control code, read as `\ ^ ~`, or uppercased (Big5) (MOO2).
- **Mojibake**: Big5 read as cp1252 shows Latin-1 runs (¤¤¤å for 中文); UTF-8 read as CP950 shows runs of rare hanzi.
- **Tofu or ?** for characters missing from the font or CP950 (堃, 喆, ™).
- **Wrong forms**: Japanese or mainland shapes (wrong subset); punctuation lower left instead of centred; Simplified characters from fallback.
- **避頭尾**: no line starts with ，。、！？」』）》, none ends with 「『（《; no lone last character.
- **Half-width punctuation** between hanzi; visible gaps from break spaces.
- **Clipping**: dense hanzi cut at the bottom in a Latin-sized line (EoB1).

## 10. Release checklist additions
- [ ] Readme `讀我.txt` / `README_zh-TW.txt` in UTF-8 with BOM and CRLF; it states the variant and the fonts with licences.
- [ ] Zip names ASCII where possible; Chinese names as UTF-8 with the UTF-8 flag (Python's zipfile); never cp950 with the flag or UTF-8 without it.
- [ ] VERSIONINFO language 0x0404 (zh-TW) or 0x0C04 (zh-HK).
- [ ] With CP950: no character outside it; every 0x40–0x7E trail byte survives escapes, separators and case conversion.
- [ ] No Simplified characters, rejected mainland terms or half-width punctuation between hanzi (section 8).
- [ ] Glyph forms match the variant (MOE for zh-TW, HK for zh-HK).
- [ ] Hanzi user-name path test (王小明); Big5/custom-code file names through W-series APIs (SetCurrentDirectoryA too); Big5 names with a 0x5C trail byte break path splitting.
- [ ] Save-folder and profile names stay English.
- [ ] Tested on system locale 950 and on a non-Chinese one.
- [ ] Name entry: IME text (WM_IME_COMPOSITION / WM_CHAR to a 950 or Unicode window) works, or the page says entry is ASCII-only.
- [ ] Font credits (Fusion Pixel, Cubic 11, Noto CJK, Unifont) and OFL.txt included.
