# Japanese target notes (sourced)

Facts that guide.md relies on, each with a source code from the table at the end. Items under "Not yet confirmed" are common knowledge or working practice that no source checked here states.

**Policy: follow the target culture.** Write Japanese the way Japanese games, platform UIs, novels and player communities write it: role language for characters, full-width ！？ and …… in fiction, katakana loanwords players know. The Microsoft guide (MSJA) is house style for software; where it differs from game usage, the guide follows games. MSJA's inclusive-language rules (gender-neutral job titles, no 彼/彼女 in generic references) fit UI help text; they are not applied to characters, who keep the gender and voice the original gives them.

## Line breaking (JLREQ)
- JLREQ is mainly based on JIS X 4051 and summarizes and supplements it; JIS X 4051 has the detailed algorithms.
- Not at line start: closing brackets (cl-02), hyphens (cl-03), dividing punctuation ？！ (cl-04), middle dots ・：； (cl-05), full stops 。 (cl-06), commas 、 (cl-07), iteration marks 々ゝゞヽヾ (cl-09), the prolonged sound mark ー (cl-10), small kana (cl-11).
- Looser practice: many books allow 々, ー and small kana at line start; some allow ・; newspapers allow ？ and ！ at line start because their lines are short.
- Not at line end: opening brackets (cl-01).
- Unbreakable: consecutive em dashes or horizontal bars (――), consecutive ellipses (……), runs of Arabic digits, a prefixed abbreviation (¥, $) and its number, a number and a postfixed abbreviation (%, ‰), Latin words that cannot be hyphenated, unit symbols (km, kg).
- Hanging punctuation (ぶら下げ) is used only for full stops and commas that would otherwise start the next line.

## Locale formats (CLDR, ja)
| Item | Pattern | Example |
|---|---|---|
| Decimal / group | `.` / `,`, pattern `#,##0.###` | 1,234.5 |
| Short numbers | `0万`, `0億`, `0兆` (at 10^4, 10^8, 10^12) | 3万, 12億 |
| Percent | `#,##0%` | 50% |
| Currency | `¤#,##0.00` (symbol first; decimals depend on the currency) | ¤1,000 |
| Long date | `y年M月d日` | 2026年12月11日 |
| Full date | `y年M月d日EEEE` | 2026年12月11日金曜日 |
| Medium/short date | `y/MM/dd` | 2026/12/11 |
| Month-day with weekday | `M/d(E)` | 12/11(金) |
| Time | `H:mm`, `H:mm:ss` | 18:30 |
| 12-hour | `aK:mm`, a = 午前/午後 | 午後6:30 |
- Plural rules: Japanese has only the category "other" (as do Korean and Chinese).

## Encodings (CP932, WHATWG)
- Shift_JIS lead bytes 0x81-0x9F and 0xE0-0xFC; trail bytes 0x40-0x7E and 0x80-0xFC; single bytes 0xA1-0xDF are half-width katakana (U+FF61-U+FF9F) (WHATWG, CP932).
- Trail bytes overlap ASCII: ソ = 83 5C, 能 = 94 5C, 表 = 95 5C; 0x5C is the backslash (CP932).
- CP932 single bytes: 0x5C → U+005C, 0x7E → U+007E; 0x80, 0xA0, 0xFD-0xFF undefined (CP932).
- CP932 mappings that differ from JIS-based converters: 81 60 → U+FF5E (fullwidth tilde), 81 7C → U+FF0D (fullwidth hyphen-minus), 81 5F → U+FF3C (fullwidth reverse solidus) (CP932). Useful entries: 81 40 U+3000, 81 41 、, 81 42 。, 81 45 ・, 81 5B ー, 81 63 …, 81 75/76 「」 (CP932).
- CP932-only rows: NEC special characters in row 87 (87 40 = ①, 87 54 = Ⅰ) and IBM extensions in rows ED-EE and FA-FC (FA 40 = ⅰ); the user-defined range F0-F9 is unmapped (CP932). WHATWG maps the EUDC pointers to the PUA from U+E000.
- EUC-JP: JIS X 0208 as two bytes 0xA1-0xFE; 0x8E + 0xA1-0xDF for half-width katakana; 0x8F + two bytes for JIS X 0212 (WHATWG).
- Encoders map U+00A5 (¥) to 0x5C, U+203E (‾) to 0x7E, and U+2212 (−) to U+FF0D before encoding (WHATWG).
- Labels: shift_jis, sjis, ms932, ms_kanji, windows-31j, csshiftjis, x-sjis all name the same encoding (WHATWG).

## Microsoft Japanese style guide (MSJA) vs. game usage
| Topic | MSJA (software house style) | Japanese games (practice, MC) |
|---|---|---|
| Sentence style | です・ます in messages; である or noun phrases for check boxes and headings; video scripts in です・ます | Same for system messages; characters speak in their own register |
| ? and ! | Half-width (更新しますか?, 警告!) | Full-width ！？ (MC: Minecraftへようこそ！) |
| Space between Japanese and alphanumerics | Yes (Word を使用) | Usually none |
| Long vowel for -er/-or/-ar | Required (コンピューター), per the 1991 cabinet notice 外来語の表記; under four kana other words also get ー | Same in games (プレイヤー) |
| Access keys | 保存(S), no space, punctuation before the key: 警告!(W) | Varies; key letter shown with the item |
| Ellipsis | その他... in UI; ファイルのコピー中… | …… in dialogue (practice) |
| Kana and kanji | 1986 notice 現代仮名遣い, 2010 常用漢字表, 1973 送り仮名の付け方 as references | Same baseline |
| Gender | Gender-neutral job terms (看護師, not 看護婦); avoid 彼/彼女 for generic people | Characters keep gendered speech (policy above) |

## Game and platform terms
| English | Japanese | Source |
|---|---|---|
| Achievements / Stats | 実績 / 統計データ | STEAM |
| Options (menu item) | 設定… | MC |
| Settings screen title | 設定 | MC |
| Back to Game | ゲームに戻る | MC |
| Save and Quit to Title | セーブしてタイトルへ戻る | MC |
| Saving world | ワールドを保存中 | MC |
| Quit | 終了 | MC |
| Done / Cancel / Back | 完了 / キャンセル / 戻る | MC |
| Yes / No | はい / いいえ | MC |
| Delete | 削除 | MC |
| Singleplayer / Multiplayer | シングルプレイ / マルチプレイ | MC |
| Easy / Normal / Hard | イージー / ノーマル / ハード | MC |
| Language… | 言語設定… | MC |
| Max Health / Armor | 最大体力 / 防御力 | MC |
| Diamond Sword | ダイヤモンドの剣 | MC |
| Left Button (mouse) | 左ボタン | MC |
| Open/Close Inventory | インベントリの開閉 | MC |
| Advancements | 進捗 | MC |
- Minecraft uses both セーブ (player-facing menu) and 保存 (status message) in one UI (MC).

## Not yet confirmed
- Netflix Japanese subtitle limits (characters per line, reading speed); not checked here.
- The year Microsoft switched to ー forms (2008 is reported secondhand).
- JPY shown without decimals in CLDR currency data (the generic pattern above has two).
- A full-width space after ！ or ？ inside running text (common in novels and games).
- Japanese D&D terms (ヒット・ポイント, アーマー・クラス, セーヴィング・スロー); use the series term sheet until checked against an official Japanese rulebook.
- The term 役割語 (role language) and its description come from Kinsui Satoshi, ヴァーチャル日本語 役割語の謎 (2003).
- Usage counts of セーブ vs 保存 and ロード vs 読み込み across Japanese console games.

## Sources
| Code | Source |
|---|---|
| JLREQ | W3C, Requirements for Japanese Text Layout (JLReq), sections 2.5, 3.1.7-3.1.10, Appendix A — https://www.w3.org/TR/jlreq/ |
| CLDR | Unicode CLDR JSON: cldr-dates-full/main/ja/ca-gregorian.json, cldr-numbers-full/main/ja/numbers.json, cldr-core/supplemental/plurals.json — https://github.com/unicode-org/cldr-json |
| CP932 | Microsoft CP932 to Unicode mapping table — https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/WINDOWS/CP932.TXT |
| WHATWG | WHATWG Encoding Standard, EUC-JP and Shift_JIS (sections 12.1, 12.3) — https://encoding.spec.whatwg.org/ |
| MSJA | Microsoft Japanese Localization Style Guide (PDF, 68 pages): sections 3.1, 4 (spaces, long vowel, punctuation), style, access keys, video voice — https://download.microsoft.com/download/a/8/2/a822a118-18d4-4429-b857-1b65ab388315/jpn-jpn-StyleGuide.pdf |
| MC | Minecraft Java 1.21.4 ja_jp.json (community-translated, shipped officially) — https://github.com/InventivetalentDev/minecraft-assets |
| STEAM | Steamworks documentation in Japanese, 統計データと実績 — https://partner.steamgames.com/doc/features/achievements?l=japanese |
