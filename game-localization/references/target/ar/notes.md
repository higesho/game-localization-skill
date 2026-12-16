# Arabic target notes (sourced)

Facts behind guide.md, each with a source code. Where sources disagree both are given; pick one per title. "Computed" = derived here from the cited tables. "Not yet confirmed" lists working practice no source checked here states.

**Policy: follow the target culture.** Write what Arab players read in games, platform UIs, books and communities: MSA, gendered "you", each character's own gender. MS-AR and NF-AR are house styles: MS-AR's gender-neutral rewording is not adopted, since PlayStation and Minecraft address the player in the masculine singular and fiction uses gendered forms; player-gender lines get one string per gender. Religious content is translated faithfully under guide.md section 5 rules, with a content notice.

## Script, shaping, bidi (UCH9, UCD, UAX9, ALREQ)
- Joining (ArabicShaping 18.0): right-joining آ أ ؤ إ ا ة د ذ ر ز و; non-joining ء; dual-joining the other letters of 0621-064A; tatweel join-causing. FE70-FEFC holds 125 letter and lam-alef forms (computed).
- Presentation forms "should not be used in general interchange"; harakat are combining marks after the base; lam-alef ligatures obligatory; renderers convert logical to visual order (UCH9).
- UAX #9 (rev. 52): W2 makes digits after Arabic letters AN; L1-L4 run per line after wrapping, widths from shaped glyphs; L4 mirrors Bidi_Mirrored characters; LRM, RLM, ALM U+061C; isolates preferred over embeddings. Classes: ٠-٩ ٫ ٬ AN, ٪ ET, ، CS, ؛ ؟ AL (UCD).
- ALREQ: wrap between words; justification by spaces, kashida or tatweel, warning against excessive kashida; ZWJ, not tatweel, to force joining; Arabic extends further above and below than Latin; digits: European in the Maghreb, Arabic-Indic in Egypt, Saudi Arabia, Iraq; Arabic ٪ shown before the number.

## Encodings (CP, PYCP, WP864, WP8859; read from the tables)
- cp1256 letters C1-D6, D8-DB, DD-DF, E1, E3-E6, EC-ED; harakat F0-F3 F5 F6 F8 FA; ZWNJ 9D ZWJ 9E; پ 81 چ 8D ژ 8E گ 90 ک 98 ے FF; French à-ü in E0-FC; no ٠-٩.
- ISO-8859-6: ، AC ؛ BB ؟ BF ـ E0, harakat EB-F2. Mac Arabic: ٠-٩ B0-B9, ٪ A5, ASCII punctuation duplicated as right-to-left codes A0-BF, Persian letters.
- CP720 ("Transparent ASMO") keeps CP437 box drawing and moves the letters (WP8859); Python's cp720 has no ، ؛ ؟ (PYCP).
- CP864: 72 presentation forms, ٠-٩ B0-B9, ٪ 25; most letters isolated (= final) and initial (= medial) only; ع غ four forms, ه ي three (computed).
- Latin-1 uppercasing maps cp1256 م ن ه و ى ي to أ ؤ إ ئ ج ح (computed).

## Windows locale data (WIN, GDI, KBD, WPKB)
- LCIDs: ar-SA 0x0401 (also `ar`), IQ 0x0801, EG 0x0C01, LY 0x1001, DZ 0x1401, MA 0x1801, TN 0x1C01, OM 0x2001, YE 0x2401, SY 0x2801, JO 0x2C01, LB 0x3001, KW 0x3401, AE 0x3801, BH 0x3C01, QA 0x4001; all ANSI 1256, OEM 720, Mac 10004, RTL layout.
- Native ٠-٩ with context substitution except MA, DZ, TN, LY (Western, none); MA/DZ/TN dd-MM-yyyy and H:mm:ss, others dd/MM/yyyy hh:mm:ss tt.
- ExtTextOut uses Uniscribe when needed; ETO_IGNORELANGUAGE and ETO_GLYPH_INDEX skip language processing; ETO_RTLREADING; ETO_NUMERICSLOCAL/LATIN pick digits (GDI).
- Keyboards Arabic (101) 00000401, (102) 00010401, (102) AZERTY 00020401, (101, Legacy) 00030401 (KBD); Latin letters on all Arabic keyboards (WPKB).

## CLDR (cldr-json, 2026)
- Numbering: `ar` and ar-AE latn (". ,"); ar-SA, EG, IQ, JO, LB, KW, QA, BH, OM, SY, YE, SD, PS arab (٫ ٬, ٪ + ALM); ar-DZ, MA, TN, LY latn (", .").
- Percent #,##0% (latn sign LRM % LRM); currency "RLM #,##0.00 NBSP ¤"; grouping from 4 digits.
- Plurals: zero 0; one 1; two 2; few n%100 3-10; many n%100 11-99; other. Ordinals: other only.
- Dates "EEEE، d MMMM y", short "d‏/M‏/y" (RLM); time h:mm a, ص / م. Months: ar يناير…; LB/IQ كانون الثاني، شباط، آذار…; DZ/TN جانفي، فيفري، أفريل، جوان، جويلية، أوت; MA ماي، يوليوز، غشت، شتنبر، نونبر، دجنبر. Umm al-Qura second in SA, AE, KW, QA.
- List "{0} و{1}"; delimiters ” “ / ’ ‘; punctuation set includes « » ، ؛ ؟; auxiliary پ چ ژ ڤ گ ک ی.

## Style guides vs games
| Item | MS-AR | NF-AR | Games, platforms |
|---|---|---|---|
| Digits | Western | Western | Western: PS, XBOX, STK; MC 366 Western vs 14 Arabic-Indic |
| 0/1/2 items | لا يوجد / noun + واحد / dual | 1-10 in words | MC "1 مستوى سحر" |
| Quotes | straight " " | straight " " | MC straight; CLDR ” “ and « » |
| ؟ ، ؛ | required | no space before | MC 65 ؟, 0 "?"; 169 ، vs 66 "," |
| Ellipsis | as source | … only | MC "..." |
| Gender | neutral rewording (house style) | — | PS masculine imperatives; MC masculine verbs |
| Tooltips | verbal nouns | — | MC/WES verbal-noun buttons; STK imperatives |
| Access keys | avoid أ, ج ب ي و ر ز ؤ | — | MC Latin key names |
| Percent | sign visually left | spelled out | — |
| Tatweel + Latin/number | kashida for dashes | "الـ15" | MC "لِـ %s", "الـIP"; WES "بـ $gold" |
- NF-AR: 42 × 2; 20/17 cps (SDH 23/20); no italics; 12-hour; أغسطس-type months; currency spelled out; harakat only against ambiguity; never censor; transliterate names; MSA only (separate dialect playbook).
- MS-AR: English plural may be Arabic dual; NBSP between number and unit; version numbers keep "."; abbreviations rare.

## Engines and libraries
- Unity: full RTL only in UI Toolkit's Advanced Text Generator (HarfBuzz, ICU, FreeType; opt-in in 6.0; ICU data ≈4.8 MB); staff: not uGUI/TextMeshPro (UNITY-RTL, UNITY-ATG). RTLTMPro: MIT, realtime, input fields (RTLTMP). Arabic Support for Unity: MIT, `ArabicFixer.Fix`, caller supplies line breaks (KONASH).
- Unreal: ETextShapingMethod FullShaping for complex RTL/bidi; EFlowDirectionPreference Culture / RightToLeft (UE-SHAPE, UE-FLOW).
- Godot 4: mirrors UI anchors, alignment, container order; not sprites; ICU break data must be exported (GODOT).
- HarfBuzz Old MIT (HB); FriBidi LGPL-2.1, shapes to presentation forms with FRIBIDI_FLAG_SHAPE_ARAB_PRES/_LIGA (FRIBIDI); python-arabic-reshaper MIT, python-bidi LGPL-3.0, SheenBidi Apache-2.0 (GH).

## Fonts (GF, UNIFONT, UNIXEL, ARABIXEL)
- OFL with Arabic subset: the families in guide.md section 3, plus Vazirmatn (Persian-oriented).
- GNU Unifont 18.0.02: OFL 1.1 / GPL-2+ with font exception; 8 or 16 × 16; one glyph per code point (last resort for complex scripts) but includes Presentation Forms-A/B.
- Unixel: OFL-1.1, Unifont-inspired Persian/Arabic pixel font, harakat planned. Arabixel Adventure: CC BY 4.0, 13 × 13, 2-px joining stroke.

## Grammar (WPGRAM, WPNOUN, WPSUN)
- أنتَ أنتِ أنتما أنتم أنتنّ; informal Arabic avoids the dual and feminine plural. SVO: full agreement; VSO: gender agreement, singular verb.
- Numerals: 1-2 agree after the noun; 3-10 polarity + genitive plural; 11-99 accusative singular; 100, 1000 genitive singular; rarely written out in practice.
- Inanimate plurals take feminine singular agreement. Sun letters (ت ث د ذ ر ز س ش ص ض ط ظ ل ن) assimilate al- in speech only.

## Variants, markets, reception (REV)
- 613 gamers: 68.5% MSA vs 31.5% dialect for voice; 64.3% prefer partial localization; 48.6% from the Gulf. SauDial: MSA plus four Saudi dialects.
- Spider-Man 2 (2023) Egyptian dub lukewarm outside Egypt; Assassin's Creed Mirage MSA praised. Defects reported: disconnected letters, RTL layout failures (Assassin's Creed Odyssey UI), inconsistent terms. The Witcher 3: alcohol kept, pork generalized.

## Religion
- Arab Christians use الله for God; "Allah" is most likely al- + ilāh (WPALLAH). NAV: Gen 1:1 خلق الله; Ex 20:2-3 الرب إلهك … آلهة أخرى; Mt 27:46 إلهي إلهي.
- Kakuto Chojin (2003) withdrawn over Quran verses in a song, after a Saudi protest (WPKC); LittleBigPlanet (2008) recalled, lyrics removed (WPLBP).
- Saudi ratings 3/7/12/16/18/21; unrated games are effectively barred; content may be cut for a rating (WPGAMR). No official religious criteria found.
- Religious taboo words in 90 subtitled films: foreignized in about two-thirds of cases (SAH). MC Cleric → كاهن; WES Temple → معبد.

## Game and platform terms
Rows used in guide.md section 7 come from MC, WES, STK, PS and MS-AR as cited there. Additional:
- Save Game / Load Game حفظ اللعبة / تحميل لعبة; Quit Game مغادرة اللعبة; Loading… جارٍ التحميل...; Objectives الأهداف (WES). Easy سهلة (feminine, MC) vs سهل (WES).
- Saved data البيانات المحفوظة; Cloud storage التخزين السحابي; trophy grades البلاتينية والذهبية والفضية والبرونزية (PS).
- Steam's language picker label: العربية (STEAM).

## Not yet confirmed
- Documents folder shown as `المستندات` on Arabic Windows; Notepad's right-to-left reading-order switch (context menu / Ctrl+Right Shift).
- New Game = لعبة جديدة; Quest = مهمة; Skill = مهارة; Equip = تجهيز; Mana = مانا as the usual game terms; HP/XP left in Latin in some Arabic games.
- Style pairing Naskh = fantasy, Kufi = sci-fi; the claim that no complete free Arabic pixel font with harakat exists (only the fonts above were checked).
- Fictional-faith vocabulary (ربّة، مزار، هيكل، تضرّع، ابتهال، عرّاف، إن شاءت الآلهة) and يا إلهي as the usual rendering of "Oh my God" in Arabic subtitles; NAV only shows إلهي = "my God".
- لـ + ال → لل contraction and the other clitic spellings (standard orthography, not checked against a cited grammar here).
- Positions of ، ؟ ـ and the lam-alef key on Arabic keyboards beyond MS-AR's two notes (comma Shift+ن, kashida Shift+J).
- Nintendo: no Arabic system language.
- Under Ash (2001) and Quraish (2005) text storage format (source notes).

## Sources
| Code | Source |
|---|---|
| UCH9 | Unicode Standard 18.0, ch. 9 (Arabic) — https://www.unicode.org/versions/Unicode18.0.0/core-spec/chapter-9/ |
| UCD | Unicode Character Database 18.0: ArabicShaping.txt, BidiMirroring.txt, UnicodeData — https://www.unicode.org/Public/UCD/latest/ucd/ |
| UAX9 | UAX #9 Unicode Bidirectional Algorithm, rev. 52 — https://www.unicode.org/reports/tr9/ |
| ALREQ | W3C, Arabic & Persian Layout Requirements — https://www.w3.org/TR/alreq/ |
| CLDR | Unicode CLDR JSON (ar, regional ar-*, plurals, calendars) — https://github.com/unicode-org/cldr-json |
| CP | Unicode mapping tables CP1256, CP864, 8859-6, APPLE/ARABIC — https://www.unicode.org/Public/MAPPINGS/ |
| PYCP | Python cp720 codec (Microsoft table) — https://docs.python.org/3/library/codecs.html |
| WP864 | Wikipedia, "Code page 864" — https://en.wikipedia.org/wiki/Code_page_864 |
| WP8859 | Wikipedia, "ISO/IEC 8859-6" (CP710/CP720) — https://en.wikipedia.org/wiki/ISO/IEC_8859-6 |
| WIN | Windows NLS API GetLocaleInfoEx / LocaleNameToLCID — https://learn.microsoft.com/windows/win32/api/winnls/nf-winnls-getlocaleinfoex |
| GDI | Microsoft, ExtTextOutW — https://learn.microsoft.com/windows/win32/api/wingdi/nf-wingdi-exttextoutw |
| KBD | Microsoft, Windows keyboard layouts — https://learn.microsoft.com/globalization/windows-keyboard-layouts |
| WPKB | Wikipedia, "Arabic keyboard" — https://en.wikipedia.org/wiki/Arabic_keyboard |
| MS-AR | Microsoft Arabic (Saudi Arabia) Localization Style Guide — https://download.microsoft.com/download/5/6/d/56d1774f-ac3f-4ad9-80af-a6dfd5df419d/ara-sau-StyleGuide.pdf |
| NF-AR | Netflix Arabic Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215517947 |
| STEAMW | Steamworks, Languages Supported on Steam — https://partner.steamgames.com/doc/store/localization/languages |
| STEAM | Steam client steamui_english.txt — https://github.com/SteamDatabase/SteamTracking |
| PS | PlayStation ar-ae support (ps5-ps-plus-cloud-storage, how-to-earn-trophies-on-playstation--consoles), ar-qa legal/language-support — https://www.playstation.com/ar-ae/support/ |
| XBOX | Xbox ar-SA games page (Western-digit prices) — https://www.xbox.com/ar-SA/games |
| MC | Minecraft Java 1.21.4 ar_sa.json — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth ar.po (community) — https://github.com/wesnoth/wesnoth |
| STK | SuperTuxKart ar.po (community) — https://github.com/supertuxkart/stk-code |
| REV | Arabic Video Game Localization: A PRISMA-ScR Scoping Review, J. Intercultural Communication 26(3) — https://immi.se/index.php/intercultural/article/view/10.36923.jicc.v26i3.1528 |
| ALC | Alconost text-length study (Game World Observer, 2016) — https://gameworldobserver.com/2016/06/20/localization_guidelines |
| ANDI | Andiamo, text expansion table — https://www.andiamo.co.uk/?p=122 |
| UNITY-RTL | Unity Discussions, "Announcing Full RTL Language Support" (2024) — https://discussions.unity.com/t/announcing-full-rtl-language-support/1544214 |
| UNITY-ATG | Unity Manual, Advanced Text Generator — https://docs.unity3d.com/6/Documentation/Manual/UIE-advanced-text-generator.html |
| RTLTMP | RTLTMPro — https://github.com/pnarimani/RTLTMPro |
| KONASH | Arabic Support for Unity — https://github.com/Konash/arabic-support-unity |
| UE-SHAPE | Unreal API, ETextShapingMethod — https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/SlateCore/ETextShapingMethod |
| UE-FLOW | Unreal API, EFlowDirectionPreference — https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/SlateCore/EFlowDirectionPreference |
| GODOT | Godot docs, Internationalizing games — https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html |
| HB | HarfBuzz (COPYING; project site) — https://github.com/harfbuzz/harfbuzz , https://harfbuzz.github.io/ |
| FRIBIDI | GNU FriBidi (README, fribidi-arabic.h) — https://github.com/fribidi/fribidi |
| GH | GitHub licence metadata: mpcabd/python-arabic-reshaper, MeirKriheli/python-bidi, Tehreer/SheenBidi — https://github.com/ |
| GF | Google Fonts METADATA.pb — https://github.com/google/fonts |
| UNIFONT | GNU Unifont — https://unifoundry.com/unifont/index.html |
| UNIXEL | Unixel — https://github.com/MDarvishi5124/Unixel |
| ARABIXEL | Arabixel Adventure — https://arabiandev.itch.io/arabixel-adventure-font |
| WPGRAM | Wikipedia, "Arabic grammar" — https://en.wikipedia.org/wiki/Arabic_grammar |
| WPNOUN | Wikipedia, "Arabic nouns and adjectives" — https://en.wikipedia.org/wiki/Arabic_nouns_and_adjectives |
| WPSUN | Wikipedia, "Sun and moon letters" — https://en.wikipedia.org/wiki/Sun_and_moon_letters |
| WPALLAH | Wikipedia, "Allah" — https://en.wikipedia.org/wiki/Allah |
| NAV | Ketab El Hayat (Bible Gateway) — https://www.biblegateway.com/passage/?search=Genesis+1%3A1%3BExodus+20%3A2-3%3BMatthew+27%3A46&version=NAV |
| WPKC | Wikipedia, "Kakuto Chojin: Back Alley Brutal" — https://en.wikipedia.org/wiki/Kakuto_Chojin:_Back_Alley_Brutal |
| WPLBP | Wikipedia, "LittleBigPlanet (2008 video game)" — https://en.wikipedia.org/wiki/LittleBigPlanet_(2008_video_game) |
| WPGAMR | Wikipedia, "General Authority of Media Regulation" — https://en.wikipedia.org/wiki/General_Authority_of_Media_Regulation |
| SAH | A corpus-based study of subtitling religious swear words from English into Arabic (FORUM, Benjamins; abstract only) — https://benjamins.com/catalog/forum.23027.sah |
