# Korean as the target language

What changes when the target is Korean. Derived from the Japanese patches (titles in parentheses); the double-byte and font lessons carry over almost unchanged. Sourced facts and codes are in [notes.md](notes.md). One variant: standard South Korean (ko-KR).

## 1. Scope and variants
- Tag `ko` / `ko-KR`; LANGID 0x0412, ANSI/OEM code page 949 (NET); VERSIONINFO 0x0412 with code page 949 or 1200. Steam API `koreana` (STEAM). UE3 folder `KOR`; Infinity EE `lang/ko_KR` where the engine knows it.
- South Korean standard language (표준어) and spacing rules; North Korean usage not covered. Dialects only as character voice (section 5).
- Work folder `_ko\`; test prefix `<ABBR>KO_TEST`, window title `XXKO-TEST <pid>`.
- Leftover support: search the exe for `ko_KR`, `KOR`, `korean`, `koreana`, 0x412, 949, `Gulim`, `Batang`, `Malgun Gothic`.
- Readme `README_KO.txt` or `읽어주세요.txt` ("please read"), UTF-8 with BOM, CRLF.
- Non-ASCII path test: a Hangul user name and profile folder (`홍길동`) and the Korean Documents folder.

## 2. Encoding and character set
- **Character set**: 11,172 precomposed syllables U+AC00-U+D7A3 = 19 initials x 21 medials x 28 finals (UNI); a game uses far fewer. Build the set from the whole translation including exe strings; fail the build on a miss (LEGO SW). Plus “ ” ‘ ’, … (one character), ·, ~, half-width ASCII. Plan no Hanja unless the style sheet asks (MS-KO prefers plain words).
- **KS X 1001 / EUC-KR has only 2,350 syllables** (B0A1-C8FE) (UMAP, WP-KSX). Missing ones hit names, slang, onomatopoeia: 똠 쌰 햏 뷁 펲 샾 쬬 뢔 쎼 쓔 잌 숖 믜 (UMAP). On a KS X 1001-only path, give the game CP949, Unicode or your own table; otherwise check every syllable at build time and re-transliterate or rephrase (record it in the glossary).
- **8-byte jamo sequences** (filler A4D4 + initial + medial + final) are not rendered by games; Python's `euc_kr` emits them silently (똠 → a4d4a4a8a4c7a4b1). Encode with `cp949` and test the range (UMAP).
- **Default for a custom path: EUC-KR-style bytes, both 0xA1-0xFE**, through your own frozen table (codes.json), so any syllable fits the 94x94 space. No collision with ASCII syntax.
- **Keep CP949 if the game already uses it.** Its extra 8,822 syllables sit at lead 81-C6, trail 41-5A, 61-7A, 81-FE: **trail bytes can be ASCII letters**, never 5C (UMAP). Byte-level `toupper`, `isalpha`, keyword search, `strchr('a')` misfire; uppercasing corrupts trails 61-7A.
- **Johab** (cp 1361) trail bytes 41-7E, 81-FD **include 0x5C** (path and escape code break, as with Shift_JIS) (UMAP). Avoid unless the game was written for it.
- **Code page**: pass 949 (or your table) instead of CP_ACP, which works only on Korean Windows and breaks on other locales and with "Beta: UTF-8".
- **Bytes per syllable**: 2 in CP949/EUC-KR, 3 in UTF-8 (an 8-byte name field = 4 or 2 syllables). Byte cuts (`%c%c%c`, first-N-bytes copies) split a syllable: force a single-byte first character and assert at build time (MM2, Stronghold's FORCE1).

## 3. Fonts and glyphs
Free licences only (FONT); verify each licence file, credit in the readme, ship OFL.txt.
- **High resolution and images**: Noto Sans KR / Noto Serif KR, Nanum Gothic / Nanum Myeongjo, IBM Plex Sans KR, Pretendard, Spoqa Han Sans; D2Coding for monospace (all OFL).
- **Pixel**: Neo둥근모 / NeoDunggeunmo (16 px, DOS-era design), GNU Unifont (16 px, full coverage) (OFL). Galmuri is OFL but its README says some glyphs follow the Nintendo DS system font: check provenance before shipping; Galmuri7 (8 px) has only 4,358 syllables (FONT).
- **Never** Gulim, Batang, Dotum, Malgun Gothic or other OS/office fonts in distributed files.
- **8 px is barely legible**: 닭, 읽, 뷁 blur. Use the DOSBox high-resolution overlay (core encoding-fonts.md, 6) with 12-16 px, or a taller line (Drakkhen, Arena, MOO1). Judge strokes on an enlarged capture.
- **Full em box**: stacked finals lose their bottom rows in a Latin-height cell; raise the line height and fix positions derived from it (EoB1).
- **Jamo composition** (initial/medial/final pieces with position variants) saves slots but looks worse; render whole syllables from an OFL font unless slots or memory force composition.
- **Advance**: one full-width advance for all syllables in most Korean fonts; Latin and digits narrower; measure in pixels. Ink-width engines need a proportional build (IWDEE).
- **Coverage**: pixel fonts often cover part of the block; check every font and size for every syllable. Player-editable text: include all 11,172 or generate on demand (fheroes2).
- Pad . , ? ! at small sizes (Hexplore, HoMM3).

## 4. Layout
- **Length**: fewer characters than English but full-width, so pixel width is similar; labels may shrink, explanations grow. Measure pixels (texttest.py) and stored bytes.
- **Shortening**: abbreviation is rare; rephrase (공격력 → 공격) or drop particles and 하다 in labels (공격하기 → 공격).
- **Two accepted break styles** (KLREQ, CSS): at word spaces (`keep-all`) or between any syllables (`normal`). Choose per title, record it in the style sheet.
- **Korean has word spaces (띄어쓰기)**: a space-only wrap works in keep-all style with no inserted break spaces, once it measures double-byte characters correctly.
- **Spacing is part of the translation**: 할 수 있다, not 할수있다; compounds closed (작은아버지 "uncle" vs 작은 아버지 "a short father") (MS-KO). Under keep-all a missing space makes an unbreakable overlong word.
- **No space between a Latin word or digit and its particle** (HP가) (KLREQ).
- **Our own wrap**: at spaces, falling back to syllables for overlong words. Never at line start: . , ! ? ) ] … closing quotes, middle dots, hyphens; never at line end: opening brackets/quotes; never split digit, … or dash runs (KLREQ). Avoid a lone last syllable.
- **Byte-counting wraps** break UTF-8 early and can split a syllable; patch the count or measure pixels.
- **Subtitles**: 2 lines of at most 16 characters (Latin, spaces, punctuation count 0.5), bottom-heavy; adults 12 chars/s, children 9; break at spaces (NF-KO, house style as reference).
- **Numbers** 1,234.5, 50% (CLDR); 만/억/조 short forms (1.2만, 3억) in tight UI, decided once (CLDR); stat fields keep digits.
- **Dates/times**: 2026. 12. 5. or 2026년 12월 5일; 오후 6:30 or 18:30 (CLDR). Touch only if the engine formats them.
- **Currency** ₩1,234, no decimals (CLDR); never convert in-game money.
- **Counters follow numbers without a space**: 3개, 10골드, 5턴, 3회; 2레벨 or 레벨 2 (pick one). Ordinals 2번째, 제2장, 1층.

## 5. Register and voice
Every Korean sentence ending encodes the relationship. Choose as Korean speakers do: age, rank, closeness, setting and the original's tone (WP-SL). Do not neutralize.
- **Levels** (WP-SL): 하십시오체 -ㅂ니다 (formal: customers, subjects to a king); 해요체 (polite everyday: shopkeepers); 해체/반말 (friends, children, gruff peers); 하게체 (older to younger); 해라체 -다 (books, narration); 하오체 (historical drama; archaic or royal voices only if the style sheet adopts it); 하소서체 (archaic, religious).
- **Sheet fields**: gender (or "unknown"), age and status, level toward the player and toward others, address for the player (name, 용사님/손님/대장, 자네, 너, none), -시- use, quirks (dialect, archaic endings, broken speech). No 반말, archaic or gendered habits without evidence.
- **Mapping**: lower or younger uses 존댓말 upward; elders and superiors may speak down; strangers and customers get 하십시오체/해요체; a king speaks down and receives 하십시오체. NF-KO's "not by gender or age alone" is subtitling house style, not the default.
- **One level per speaker → listener pair** unless the story changes the relationship (note the line). Mixed 해요/합니다 in one scene is the most visible LLM error.
- **-시-** honours the subject (polite NPC: 오셨군요, not 왔군요); never on the speaker's own actions.
- **"you"**: drop it (MS-KO); 당신 in address sounds distant or hostile. Use the name, a title or nothing; record per NPC.
- **Narration**: 해라체; second-person narration becomes subjectless (문이 보인다), not 당신은….
- **Shared speaker codes** (town crowds): 해요체, no gendered terms; list exceptions.
- **Gender**: characters keep the original's gender. 그/그녀 are normal in narration (do not ban 그녀) but overused in translationese; prefer name or title where Korean would. Unknown gender: no gendered kinship or vocatives.
- **Player gender**: address and kinship depend on both genders (older male: 오빠 or 형, older female: 언니 or 누나, by the NPC's gender; 아가씨/청년; 그/그녀). One string per player gender (BG dialog/dialogF); add a token in the patch if the engine lacks one.
- **Relative age**: brother/sister → 형/오빠/누나/언니/동생; decide and record.
- **UI**: buttons and menu items as nouns (저장, 불러오기, 설정, 게임 종료) (MC, STEAM); messages in -니다 (죽었습니다!) (MC); instructions in -세요 (PS) or -십시오 for a formal game (MS-KO keeps -십시오 for legal text: house style). Progress 저장하는 중… or 저장 중.
- **Translationese**: 들 on every plural, ~에 대한, ~을 가지고 있다, ~되어지다, ~하는 것이 가능하다, 수행/제공 padding (MS-KO), stacked 의, literal idioms (rolls her eyes → 눈을 흘기다, not 눈을 굴리다). Native onomatopoeia (Ptooo → 퉤!).

## 6. Runtime-assembled text
- **Particles follow the inserted word's last syllable**: 은/는, 이/가, 을/를, 과/와, 아/야, 이나/나, 이랑/랑, 이에요/예요, (이)다, 으로/로 (after a final / after a vowel) (MS-KO, NIKL-YO). 로 also after ㄹ: 칼로, 활로 (WIKT). 아니다 → only 아니에요 (NIKL-YO).
- **Fixes, in order**:
  1. **Resolve at draw time**: markers in the text (`{을}`, `{은}`, `{으로}`); the hook picks by final = (cp - 0xAC00) % 28, 0 = none, 8 (ㄹ) counts as none for 으로/로 (UNI). Unreal's `{Arg}|hpp(은,는)` does the same (UE).
  2. **Digits and Latin**: by pronunciation. Sino-Korean 0 영, 1 일, 3 삼, 6 육, 7 칠, 8 팔, 10 십 end in a consonant (1, 7, 8 in ㄹ); 2, 4, 5, 9 in a vowel. Latin by letter name: HP → 피, NPC → 씨 (vowel), L → 엘 (ㄹ). Unknown → 3.
  3. **Rephrase** so no particle follows: "아이템 획득: %s", "%s 획득!".
  4. **Double forms** 을(를), 이(가), 은(는), (으)로, 과(와): Microsoft's software convention (MS-KO), machine-like in dialogue. Last resort; note it in the style sheet.
  Never strip particles from prose to dodge the problem.
- **Given names + -이** in familiar speech (주영이가, 주영이예요) (NIKL-YO); foreign fantasy names normally not. Decide once.
- **No plural** (CLDR: "other" only); 들 usually dropped. Number slots take a counter, no space: 동전 %d개, %d골드, 명, 번/회, 턴, 일. "Page %d of %d" → %d/%d 페이지 (MS-KO).
- **Order**: SOV, modifiers first: Sword of Fire → 화염의 검/화염 검; "%s's %s" → %s의 %s; verb templates rebuilt whole, one per verb, verb last.
- **Lists**: "A, B, C" or "A, B와 C" (와/과 by B's last syllable); only when every item is translated (core translation.md).
- **Titles follow names**: Sir %s → %s 경, King %s → %s 왕; "%s the Brave" → 용감한 %s. Shorten the title, never the name (Trinket Mage Pryss → 마법사 프리스).
- **Pronoun tokens** (<PRO_HESHE>): name, 그/그녀 or nothing per line; the particle must match the chosen word.
- **No capitals**: emphasis by capitals becomes wording, quotes or color.

## 7. Terms and conventions
- **Loanwords and names**: 외래어 표기법 unless an established form exists: finals only ㄱ ㄴ ㄹ ㅁ ㅂ ㅅ ㅇ, no ㄲ ㄸ ㅃ for plosives (LOAN). One spelling per name (레이스틀린, never also 라이스트린). Translate descriptive names only when meant; keep Stone, Hawk as names.
- **Sources first**: official Korean releases, novels, tabletop editions; then wikis and community patches (licences, ask authors). One series sheet for classes, races, alignments, skills.
- **UI terms** (more in notes.md):

| English | Korean |
|---|---|
| Save / Load | 저장 / 불러오기 (MC, WES) |
| New Game / Continue | 새 게임 / 계속하기 (MC), 계속 (STEAM) |
| Options / Settings | 옵션 / 설정 (MC uses 설정 for Options) |
| Quit Game / Back to Game | 게임 종료 / 게임으로 (MC) |
| OK / Cancel / Yes / No | 확인 / 취소 / 예 / 아니요 (STEAM, MC, MS-KO) |
| Done / Back / Reset / Delete | 완료 / 뒤로 / 초기화 / 삭제 (MC) |
| Inventory | 보관함 (STEAM, MC); 인벤토리/소지품 in RPGs |
| Achievements | 도전 과제 (STEAM) |
| Easy / Hard | 쉬움 / 어려움 (MC) |
| HP / XP | 체력 / 경험치 (WES), or HP, MP, Lv., EXP if kept |

- **Short-word traps** (review per ID: ui_short.py, keyfix.json): compass E/N/S/W → 동/북/남/서; Space → 스페이스 바, not 우주; Save → 저장, not 구하다; Open → 열기, not 영업 중; OK → 확인, not 괜찮다; Fire → 불/발사; general-goods Plate → 접시, not 판금 갑옷; Scales → 저울, not 비늘; Divine Host → 군세; Bolts → 볼트/석궁 화살 vs 번개.
- **Punctuation**: half-width . , ? !; quotes “ ” then ‘ ’ (KLREQ, CLDR); one …; · in lists and names; ~ for ranges. No 。、「」, no full-width alphanumerics, no italics (MS-KO, NF-KO).
- **UI names in help text** in brackets: [추가]를 클릭합니다 (MS-KO).
- **Hotkeys**: Hangul needs the IME, so keep the Latin key: 저장(S) (MS-KO puts (&X) at the end) or [Q] 게임 종료; unique per menu.
- **Typed keywords**: hook the compare to accept English and Korean, or show the keyword: 촌장(MAYOR), 정답은 영어로 입력하세요 ("type the answer in English"). Riddle choices end with 직접 입력; copy protection shows (정답: …).

## 8. Review lints
```
[一-鿿]   Hanja leakage (allowlist planned Hanja)
[぀-ヿ]   Japanese kana leakage
[。、「」『』，．！？：]   CJK punctuation (use . , ! ? :)
[０-９Ａ-Ｚａ-ｚ]   full-width alphanumerics
\.\.\.   three dots (use …)
\{(을|를|은|는|이|가|과|와|으로|로)\}|\|hpp\(   unresolved particle markers
(을|이|은|과)\((를|가|는|와)\)|\(으\)로   double forms (flag in dialogue if forbidden)
%[sd](을|를|이|가|은|는|과|와|으로|로)\b   fixed particle right after a slot
(니다|니까|십시오)[.!?]?$   하십시오체 ending
요[.!?]?$   해요체 ending
(어|아|야|지|네|군|거든)[.!?]?$   해체 ending
(하게|하네|하는가|자네)   하게체
(하오|이오|구려|구료)[.!?]?$   하오체
(제가|내가)\s*\S*(시겠|셨|십니다|세요)   -시- on the speaker's own action
당신   "you" in address (check the sheet)
할수|한적|할때|수있   bound noun or auxiliary glued (할 수 있다)
\d (개|명|번|회|턴|일|골드)   counter spaced from the number
[가-힣] (을|를)(?=[ .!?]|$)   particle spaced from its noun
에 대한|[을를] 가지고 있|되어지|하는 것이 가능|수행|제공   translationese (review only)
[A-Za-z]{4,}   leftover English (allowlist names, HP, MP, Lv., keys)
```
Also in code: classify endings per speaker → listener pair; flag mixed levels or levels unlike the sheet (narration: 요/니다 where the sheet says 해라체). Particle mismatch after fixed words: final + 는/가/를/와/예요/로 (except ㄹ + 로), no final + 은/이/을/과/이에요/으로. 그/그녀 per 1,000 lines far above the source's he/she count. Syllables outside KS X 1001 on EUC-KR paths (NOT_KSX1001). Kinship terms vs. sheet gender. Spelling variants per name; one short form per term (공격 vs 공격력).

## 9. Drawn-text checks in tests
- Compare drawn.txt with the translation code point by code point after NFC normalization.
- **Mojibake**: CP949 read as cp1252 shows Latin-1 runs (한글 → ÇÑ±Û); UTF-8 read as CP949 shows wrong Hangul or Hanja; a trail byte eaten by a control code shifts every later character (MOO2).
- **Boxes or "?"** for single syllables: font or code page limited to KS X 1001.
- **Wrong particles** after names (철수을, 검를), raw `{을}` or forbidden double forms.
- **Words split across lines** (전투 / 력) under keep-all.
- **Clipped glyphs**: bottom rows of 닭, 읽; zoom at native size.
- **Typed input**: send Hangul (WM_CHAR U+AC00-U+D7A3, SDL text input); check it is accepted, stored, counted by syllable and drawn. Test the IME path (WM_IME_COMPOSITION / WM_IME_CHAR) once by hand; right Alt toggles Korean/English (IME).
- **Hotkey letters** shown with every menu item.

## 10. Release checklist additions
- [ ] Readme `README_KO.txt` / `읽어주세요.txt` in UTF-8 with BOM, CRLF.
- [ ] Zip names ASCII if possible; Hangul names either CP949 without the UTF-8 flag (older Korean extractors) or UTF-8 with it (Python's zipfile), never mixed; extract with two tools.
- [ ] VERSIONINFO 0x0412, code page 949 or 1200.
- [ ] Glyph inventory: every font and size (status lines, numbers, tooltips) has every syllable used.
- [ ] Hangul path test (`홍길동`, Korean Documents) via W-series APIs (SetCurrentDirectoryA too); save-folder and profile names stay English (BG2EE).
- [ ] Tested on locale 949, a non-Korean locale, and "Beta: UTF-8" if anything uses CP_ACP.
- [ ] Particles after inserted words correct or the agreed fallback; no raw markers.
- [ ] Names and typed answers accept Hangul via the IME, or the readme says what to type; limits count syllables.
- [ ] Font credits (Noto, Nanum, Neo둥근모, Unifont...) and OFL.txt.
- [ ] Batch files with Korean comments run from PowerShell with `chcp 65001`.
