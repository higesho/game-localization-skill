# Korean target notes (sourced)

Facts that guide.md relies on, each with a source code from the table at the end. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items under "Not yet confirmed" are common practice or working assumptions that no source checked here states.

**Policy: follow the target culture.** Write the Korean a Korean player expects: the speech levels and honorifics the relationship calls for, each character's own voice, the gender the original gives each character. Real usage (Korean platform UIs, games published in Korea, the National Institute of Korean Language) is the default. MS-KO and NF-KO describe Microsoft's and Netflix's own conventions: house style, labelled as such below. Their inclusive-language guidance (gender-neutral rewording, avoiding 그/그녀) is not adopted as a default; player-gender lines get one string per gender where the Korean differs.

## Encodings (UMAP, WP-KSX, MSCP, NET, UNI)
- **KS X 1001** (formerly KS C 5601, 완성형, Wansung): 2,350 precomposed Hangul syllables (rows 16-40) and 4,888 Hanja (rows 42-93) among 8,226 double-byte characters. **EUC-KR**: both bytes A1-FE; syllables at B0A1-C8FE in 가나다 order. The full modern set is 11,172 syllables.
- **CP949** (Unified Hangul Code, 통합형, Windows-949; Microsoft's label `ks_c_5601-1987`): EUC-KR plus the other 8,822 syllables at lead 81-C6, trail 41-5A, 61-7A, 81-FE. Lead range 81-FD overall. **Trail bytes can be ASCII letters** (A-Z, a-z), never 5C. Introduced with Windows 95.
- **Johab** (조합형, code page 1361; KS X 1001 annex 3 since 1992, which standardized the commercial 조합형 already in use): every syllable encoded by bit fields (initial, medial, final, 5 bits each); syllables at lead 88-D3, trail 41-7E and 81-FD, **including 5C (backslash)**. Used by Hangul Word Processor around 1992; rarely used after Windows 95.
- **Missing from KS X 1001** (checked against the table): 똠 쌰 햏 뷁 펲 샾 쬬 뢔 쎼 쓔 잌 숖 믜. The standard's workaround is an 8-byte sequence (filler A4D4 + initial + medial + final, filler for an empty slot); most software does not support it. Python's `euc_kr` codec silently produces it (똠 → a4d4a4a8a4c7a4b1); `cp949` gives 8c63.
- Windows code pages (MSCP): 949 (ANSI/OEM Korean, UHC), 1361 Johab, 20949 Korean Wansung, 51949 euc-kr, 50225 iso-2022-kr, 10003 x-mac-korean. ko-KR: LCID 0x0412, ANSI and OEM code page 949 (NET).
- **Unicode** (UNI): syllables U+AC00-U+D7A3, 11,172 = 19 initials x 21 medials x 28 finals (index 0 = no final). Final index = (cp - 0xAC00) % 28; ㄹ is final index 8. Compatibility jamo U+3131-U+318E.

## Input (IME)
- Microsoft IME: right Alt toggles Korean/English input, right Ctrl converts to Hanja; letters are composed into syllable blocks while typing. Shift+Q W E R T gives the tense consonants, Shift+O P the compound vowels. A separate Old Hangul IME exists (IME).

## Line breaking and spacing (KLREQ, CSS, MS-KO)
- Two line-breaking styles: between any two syllables (CSS `word-break: normal`) or mainly at spaces like English (`keep-all`, "the other common behavior for Korean") (CSS). KLREQ lets the author choose per paragraph or document.
- Not at line start: closing brackets, hyphens, ! ?, middle dots, periods and commas. Not at line end: opening brackets. Do not split runs of ellipsis dots, dashes or numerals (KLREQ).
- Words are separated by spaces; no space between a Latin word and the particle after it (KLREQ). Compounds are written without a space; spacing can change meaning: 작은 아버지 (a short father) vs 작은아버지 (paternal uncle) (MS-KO).
- Horizontal text uses . , “ ” ‘ ’ (KLREQ, CLDR).

## Grammar of inserted text
- **Particles after placeholders** (MS-KO): the inserted word is unknown, so Microsoft writes both forms: 은(는), 이(가), 을(를), 과(와), (으)로 — "{0}은(는) 이미 사용 중입니다.", "%1!s!이(가) 발급한 인증서".
- **Counters** (MS-KO): attached directly after a number placeholder: %d자, %d개, %d일. "Page %d of %d" → "%d/%d 페이지"; "line %d" → "%d 줄".
- **Engine support** (UE): Unreal's `{Arg}|hpp(은,는)` picks the first form after a final consonant, the second after a vowel.
- **(으)로** (WIKT): 로 after a vowel or ㄹ (칼로, 서울로), 으로 after any other final (톱으로).
- **이에요/예요** (NIKL-YO): 이에요 after a final consonant (책이에요), 예요 after a vowel (배예요); given names that take the suffix -이 become 주영이예요; 아니다 gives only 아니에요.
- **Number** (MS-KO, CLDR): no noun plural inflection; 들 is often omitted; English plural -s on acronyms is dropped (몇몇 IFS). CLDR plural category for ko is only "other", cardinal and ordinal.
- MC writes "%s로 스크린샷을 저장했습니다" with a fixed 로: the particle-after-placeholder problem in a shipped product (MC).

## Register (WP-SL; house styles MS-KO, NF-KO)
- Speech levels (WP-SL): 하소서체 (archaic; Joseon-era drama, religion), 하십시오체 / 합쇼체 -ㅂ니다 (formal polite: announcers, customers), 해요체 (polite, everyday), 하오체 (nearly extinct; historical drama), 하게체 (older to younger, superiors), 해라체 -ㄴ다 (plain; books, newspapers, narration), 해체 (intimate 반말: friends, children).
- In actual use the level follows age, status and closeness: 하게체 from older to younger, 해체 to children and close friends, 하십시오체 to customers and strangers (WP-SL).
- Netflix house rule (NF-KO): choose from context, relationship and era, never from gender or age alone. A subtitling policy; not the default here.
- Microsoft house style (MS-KO): -세요 rather than -십시오 (keep -십시오 for EULA and legal text); messages in the -니다 style with a final period even where English ends with a colon; titles and fragments end in a noun without a period. Avoid padding verbs (수행, 제공) and hard Sino-Korean words; avoid literal "~에 대한" ("이 앱에 대한 사용 권한" → "이 앱의 사용 권한"); drop you/your/my/it where the meaning stays clear.
- MS-KO standard phrases (house style, matching common Korean UI): Cannot/Could not → ~할 수 없습니다; Failed to → ~하지 못했습니다; Cannot find → ~을(를) 찾을 수 없습니다; Do you want to continue? → 계속하시겠습니까?; progress "Saving…" → 저장하는 중….
- Platform usage: PlayStation explains in -니다 and instructs in -세요 (PS); Minecraft messages end in -니다 ("죽었습니다!") (MC).

## UI conventions (Microsoft house style unless noted)
- Access keys go at the end of the Korean label: 확인(&O), 메모리(&1); not for number-only strings; no duplicates. This is how Microsoft's own Korean UI shows them (MS-KO).
- UI names cited in text go in square brackets: [추가]를 클릭합니다 (MS-KO).
- Acronyms: "VPN 격리"; expansion in parentheses after the acronym: USB(범용 직렬 버스) (MS-KO).
- Weekdays may be abbreviated (월 화 수 목 금 토 일); months are not (MS-KO).
- Default UI font Malgun Gothic 9 pt; no italics in Korean (MS-KO); NF-KO also forbids italics in subtitles.
- MS-KO also recommends gender-neutral alternatives and avoiding 그/그녀 in generic references; not adopted here (policy above).

## Locale formats (CLDR, NF-KO, NET)
| Item | ko-KR |
|---|---|
| Number | 1,234.5 (group `,`, decimal `.`) |
| Large numbers | short forms group by 만 (10^4), 억 (10^8), 조 (10^12): 1.2만, 3억 |
| Percent | 50% |
| Currency | ₩1,234 (KRW has 0 decimals) |
| Dates | short yy. M. d.; medium y. M. d.; long y년 MMMM d일 (2026년 12월 5일); full adds the weekday |
| Time | a h:mm with 오전/오후 (오후 6:30); 24-hour HH:mm also listed |
| Weekdays | 일 월 화 수 목 금 토 |
| Quotes | “ ” then ‘ ’ |
| LCID | 0x0412 (NET) |
- Netflix house rules (NF-KO): no 24-hour clock except military contexts; do not convert money to won; convert to metric unless the unit matters to the plot.

## Subtitles (Netflix house rules, NF-KO)
- At most 2 lines of 16 characters; Latin letters, spaces and punctuation count 0.5. One line unless over 16; bottom-heavy when there is a choice.
- Reading speed: adults 12 characters/second, children 9 (SDH 14 / 11).
- Two speakers: "- " at each line start, one speaker per line, each a complete sentence.
- No italics. No period or comma at the end of a subtitle; a comma separates two sentences inside one.
- Single quotes for quoted speech, emphasis and titles of works; double quotes for on-screen text. One … character.
- Proper names are transliterated, not translated; translate nicknames only when they carry meaning. Render profanity at the same strength.
- Game subtitles may keep the game's own punctuation; these are one vendor's rules used as a reference.

## Loanword orthography (LOAN)
- Five principles: only the 24 modern letters; one phoneme, one symbol; finals only ㄱ ㄴ ㄹ ㅁ ㅂ ㅅ ㅇ; no tense consonants (ㄲ ㄸ ㅃ) for plosives; established forms are respected.
- English: voiceless stops after a short vowel become finals, elsewhere take 으; voiced stops take 으 at the end; [ʃ] is 시 at the end, 슈 before a consonant; [ʒ] is 지.

## Fonts (FONT)
- OFL: Noto Sans KR, Noto Serif KR, Nanum Gothic, Nanum Myeongjo, IBM Plex Sans KR, Pretendard, Spoqa Han Sans, D2Coding, Neo둥근모 (NeoDunggeunmo), GNU Unifont, Galmuri.
- Galmuri's README states that some glyphs follow the Nintendo DS system font design; its coverage table gives Galmuri7 (8 px) 4,358 syllables.

## Game and platform terms
| English | Korean | Source |
|---|---|---|
| Save / Load | 저장 / 불러오기 (게임 저장, 게임 불러오기) | MC, WES |
| Saved data | 저장 데이터 | PS |
| Continue | 계속 / 계속하기 | STEAM / MC |
| Options / Settings | 옵션 / 설정 (MC uses 설정 for Options) | STEAM, MC, PS |
| Controls | 조작 | MC |
| Quit Game / Back to Game | 게임 종료 / 게임으로 | MC |
| Quit / Exit | 끝내기, 나가기 / 종료 | STEAM, WES |
| OK / Cancel / Yes / No | 확인 / 취소 / 예 / 아니요 | STEAM, MC, MS-KO |
| Done / Back / Reset | 완료 / 뒤로 / 초기화 | MC |
| Inventory | 보관함 | STEAM, MC |
| Achievements | 도전 과제 (Steam); 발전 과제 (MC Advancements) | STEAM, MC |
| Delete / Upload / Download | 삭제 / 업로드 / 다운로드 | STEAM, MC, PS |
| Screenshot / Controller | 스크린샷 / 컨트롤러 | STEAM, MC |
| Difficulty: Easy / Hard | 난이도: 쉬움 / 어려움 | MC |
| HP / XP | 체력 / 경험치 | WES |
| Max Health / Attack Damage / Armor / Attack Speed / Luck | 최대 생명력 / 공격 피해 / 방어 / 공격 속도 / 행운 | MC |
| Potion / Poison / Crafting / Enchant | 물약 / 독 / 제작 / 마법 부여 | MC |
| You Died! / Respawn / Statistics | 죽었습니다! / 리스폰 / 통계 | MC |
- Steam's Korean client strings live in `steamui_koreana.txt`; the Steam language name is `koreana` (STEAM).

## Not yet confirmed
- Official Korean D&D terms: no Korean glossary was found (Wizards' Korean product pages list English only); 내성 굴림 (saving throw), 방어도 (AC), 히트 포인트 appear only in community lists.
- RPG terms common in Korean games: 인벤토리/소지품 for Inventory, 퀘스트/임무, 스킬, 장착 (Equip), 마나/MP, 레벨/Lv., 새 게임, 공격력/방어력.
- Which encoding individual DOS-era Korean games used, and the jamo-variant bitmap fonts (commonly described as 8x4x4 shape sets) of DOS Hangul drivers.
- Korean text width relative to English in pixels.
- 하오체 as a convention for archaic or royal speech in fantasy games (sources only mention historical drama).
- Game-specific guidance on 을(를)-style double particles: none found; MS-KO uses them for software.
- The Documents folder's display name on Korean Windows (문서) and the UE3 language folder `KOR`; Infinity EE accepting `ko_KR`.
- Titles after names (%s 경 for Sir, %s 왕 for King) and Sino-Korean digit readings for particle choice: working practice.

## Sources
| Code | Source |
|---|---|
| MS-KO | Microsoft Korean Localization Style Guide — https://aka.ms/korean-styleguide |
| NF-KO | Netflix Korean Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/216001127 |
| CLDR | Unicode CLDR JSON, `ko` (cldr-numbers-full, cldr-misc-full delimiters, cldr-dates-full ca-gregorian), supplemental plurals, ordinals, currencyData — https://github.com/unicode-org/cldr-json |
| UMAP | Unicode mapping tables: https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/WINDOWS/CP949.TXT ; .../OBSOLETE/EASTASIA/KSC/KSC5601.TXT and JOHAB.TXT (counts computed from them) |
| MSCP | Microsoft, Code Page Identifiers — https://learn.microsoft.com/en-us/windows/win32/intl/code-page-identifiers |
| NET | .NET `CultureInfo("ko-KR")` queried on Windows 11 (LCID, ANSI/OEM code page) |
| WP-KSX | Wikipedia "KS X 1001", English and Korean — https://en.wikipedia.org/wiki/KS_X_1001 , https://ko.wikipedia.org/wiki/KS_X_1001 |
| UNI | The Unicode Standard, ch. 3, §3.12 Conjoining Jamo Behavior — https://www.unicode.org/versions/Unicode15.0.0/ch03.pdf |
| UE | Unreal Engine, Text Localization (argument modifiers) — https://dev.epicgames.com/documentation/en-us/unreal-engine/text-localization-in-unreal-engine |
| NIKL-YO | National Institute of Korean Language, 새국어소식 2003-01 "저는 주영이예요" — https://korean.go.kr/nkview/nknews/200301/54_3.html |
| WIKT | Korean Wiktionary, 로 — https://ko.wiktionary.org/wiki/로 |
| LOAN | 외래어 표기법 (MCST notice 2014-43), Wikisource copy — https://ko.wikisource.org/wiki/외래어_표기법_(제2014-43호) |
| KLREQ | W3C, Requirements for Hangul Text Layout and Typography (Group Note Draft) — https://www.w3.org/TR/klreq/ |
| CSS | W3C, CSS Text Module Level 3, `word-break` — https://www.w3.org/TR/css-text-3/ |
| WP-SL | Wikipedia "Korean speech levels" — https://en.wikipedia.org/wiki/Korean_speech_levels |
| IME | Microsoft, Korean IME — https://learn.microsoft.com/en-us/globalization/input/korean-ime |
| STEAM | Steam client strings, steamui_koreana.txt vs steamui_english.txt — https://github.com/SteamTracking/SteamTracking (ClientExtracted/public) |
| MC | Minecraft Java 1.21.4 ko_kr.json vs en_us.json (community-translated, shipped officially) — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth po/wesnoth/ko.po (community) — https://github.com/wesnoth/wesnoth |
| PS | PlayStation Korea support — https://www.playstation.com/ko-kr/support/subscriptions/ps5-ps-plus-cloud-storage/ |
| FONT | Licence files: Google Fonts `ofl/` (notosanskr, notoserifkr, nanumgothic, nanummyeongjo, ibmplexsanskr) https://github.com/google/fonts ; notofonts/noto-cjk; orioncactus/pretendard; quiple/galmuri (README coverage table); neodgm/neodgm; naver/d2codingfont; spoqa/spoqa-han-sans (all on GitHub) |
