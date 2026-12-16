# Arabic as the target language

What changes when the target is Arabic: a right-to-left, cursively joined script whose glyphs depend on their neighbours, with left-to-right digits and Latin inside, and grammar that marks the gender and number of "you". Default: Modern Standard Arabic (MSA), Western digits. Engine method: core/encoding-fonts.md, 11. Sources: [notes.md](notes.md).

## 1. Scope and variants
- Tag `ar`; LANGID 0x0401 (ar-SA; Windows maps `ar` to it) for VERSIONINFO, code page 1256 or 1200. Regional LANGIDs in notes. ANSI code page 1256, OEM 720, Mac 10004 for every Arabic locale (WIN).
- **Steam**: API `arabic`, Web API `ar`, "game support only": no Arabic client and Steamworks APIs never report it (STEAMW). The patch selects Arabic itself. PlayStation has Arabic as a system language (PS).
- **One written variant: MSA** for UI, narration and subtitles (NF-AR, REV); 68.5% of surveyed Arab gamers preferred MSA even for voice (REV). Dialect only as character voice (section 5). Markets: Gulf/Saudi, Egypt, Levant, Maghreb; they differ in digits, month names and keyboards.
- **Digits**: Western 0-9 by default, as in PS, XBOX, MC, STK, MS-AR and NF-AR. CLDR and Windows list ٠-٩ as native for Saudi Arabia, Egypt, the Levant and Iraq, Western for the Maghreb (CLDR, WIN, ALREQ). One set per game.
- Work folder `_ar\`; test prefix `<ABBR>AR_TEST`. Readme `README_AR.txt` (section 10).
- Non-ASCII path test: an Arabic user name and Documents shown as `المستندات` (unconfirmed).

## 2. Encoding and character set
- **Letters**: ء آ أ ؤ إ ئ ا ب ة ت ث ج ح خ د ذ ر ز س ش ص ض ط ظ ع غ ف ق ك ل م ن ه و ى ي; harakat ً ٌ ٍ َ ُ ِ ّ ْ ٰ (combining); auxiliary پ چ ژ ڤ گ for foreign names (CLDR). No case.
- **Punctuation**: ، ؛ ؟ ٪ ٫ ٬ ـ « » … plus ! : . ( ) [ ]; controls ZWNJ, ZWJ, LRM U+200E, RLM U+200F, ALM U+061C (CLDR, UAX9).
- **Store logical order**, NFC (أ U+0623, not ا + U+0654). Presentation forms (FB50-FDFF, FE70-FEFF) are compatibility characters not for interchange (UCH9): create them only in build output or at draw time.
- **Pre-shaped set**: 125 forms in FE70-FEFC (23 dual-joining letters × 4, 11 right-joining × 2, ء, ى × 2, لا لأ لإ لآ × 2) plus harakat and digits (UCD). Lam + alef must become one ligature (UCH9, ALREQ).

| Code page | Holds (CP, PYCP; Mac Arabic in notes) | Trap |
|---|---|---|
| cp1256 | logical letters C1-FE, ، A1 ؛ BA ؟ BF ـ DC, harakat F0-FA, LRM FD RLM FE, Persian letters | French letters interleaved E0-FC; no ٠-٩ |
| ISO-8859-6 / ASMO 708 | logical letters C1-DA, E0-EA | no Persian letters, no ٠-٩ |
| CP720 (DOS) | logical letters 98-AD, E0-EF | CP437 box drawing kept B0-DF |
| CP864 (IBM DOS) | **shaped** forms, لا, ٠-٩ B0-B9 | text is already shaped; most letters 2 shapes |

- **Scheme**: Unicode engine → UTF-8 plus shaping. ANSI path → cp1256 if it reaches GDI (Uniscribe shapes), else pre-shape. DOS font → pre-shaped codes in a free range (≈130, fewer with two shapes, section 3), visual order per line, frozen in codes.json.
- **cp1256 traps**: Latin-1 toupper (-0x20) turns م ن ه و ى ي into أ ؤ إ ئ ج ح (computed from CP); remove every case site. `c >= 0xC1` also catches à-ü, × D7, ÷ F7. ے = 0xFF hits 0xFF sentinels.
- **Pass 1256 instead of CP_ACP** (Divine Divinity, ToEE pattern).
- **Digit substitution**: on Arabic locales GDI can draw stored 0-9 as ٠-٩ by context (Saudi, Egypt; not the Maghreb) (GDI, WIN). Check drawn digits, not bytes.
- **Keyboard**: Arabic (101) 00000401, (102) 00010401, (102) AZERTY 00020401 (KBD); all Arabic keyboards also carry Latin letters (WPKB). Arabic letters arrive only via WM_CHAR / text input in the Arabic layout.

## 3. Fonts and glyphs
Free licences only; credit them and ship OFL.txt (GF).
- **Shaping first**: without a shaper letters stay isolated (م ا ل س ل ا) (KONASH). GDI/DirectWrite, browsers/Electron, Unreal (FullShaping, HarfBuzz) and Godot 4 shape; Unity TextMeshPro/uGUI do not, UI Toolkit does with the Advanced Text Generator (UNITY-RTL, UNITY-ATG, UE-SHAPE, GODOT, HB). TMP: RTLTMPro (MIT) (RTLTMP). Glyph-by-glyph engines: pre-shape (core 11).
- **High resolution** (all OFL, GF): Naskh (fantasy, history): Noto Naskh Arabic, Amiri, Scheherazade New, Lateef. Sans: Noto Sans Arabic (UI), IBM Plex Sans Arabic, Readex Pro, Harmattan, Tajawal, Almarai, Cairo, Rubik. Kufi (sci-fi, HUD): Noto Kufi Arabic, Reem Kufi, Kufam, Changa, El Messiri. Ruqʿa (handwritten notes): Aref Ruqaa. Style pairing is working practice.
- **Pixel sizes**: no complete free Arabic pixel font with harakat. GNU Unifont (16 px, OFL/GPL) has every presentation form, so it works with pre-shaped text (UNIFONT); Unixel (OFL, Persian-oriented, no harakat yet) (UNIXEL); Arabixel (CC BY 4.0, 11-13 px) (ARABIXEL). Usually draw letters in the game's style.
- **Two-shape model**: CP864 gives most letters one isolated/final and one initial/medial shape, four only for ع غ, three for ه ي (CP). Half the glyphs, still readable at small sizes.
- **Joining stroke**: joined sides touch the cell edge at one baseline height; advance = ink width; no tracking or shadow gap (core 7).
- **Vertical room**: tall ا ل ك ط, deep ي ر و ن م ع ج, dots and harakat above and below; Arabic extends beyond Latin both ways (ALREQ). At 8-10 px drop harakat, use one-pixel dots, raise line height and fix what depends on it (EoB1 pattern).
- **Harakat** are zero-advance marks on the preceding base (UCH9); glyph-by-glyph drawers need negative offsets and must keep a mark with its base when reversing (core 11).

## 4. Layout
- **Length**: ≈6% shorter than English in volume (ALC); agency tables say +20-25% (ANDI). Count pixels.
- **Direction**: base RTL, right-aligned, ragged left; rows and options start on the right where the layout can mirror.
- **Breaking**: at spaces only, no hyphenation, never inside a word (ALREQ). Keep together preposition + noun, number + counted noun, a genitive pair, vocative + noun (NF-AR); U+00A0 between number and unit (MS-AR).
- **Wrap before reordering**, with shaped widths (UAX9 3.4, core 11); wrapping a reversed string puts the first line at the bottom.
- **No kashida justification**: print limits it (ALREQ) and in games it looks broken. Never put tatweel in text for spacing.
- **Subtitles** (NF-AR): 2 lines × 42 characters, bottom-heavy; 20 cps adults, 17 children; no italics; MSA; numbers one to ten in words; single …; no ؟! pairs; "- " per speaker.
- **Numbers**: Western 1,234.5 (CLDR ar); Maghreb 1.234,5 (CLDR ar-MA/DZ/TN); Arabic-Indic ١٬٢٣٤٫٥ (U+066C, U+066B). Percent: number then sign in logical order; CLDR's LRM-wrapped % shows "50%" as in English, ٪ with Arabic-Indic digits shows on the left (CLDR, ALREQ); MS-AR wants it visually left, NF-AR spells it out. One rule per title.
- **Dates** (CLDR): "31 ديسمبر 2026", short d/M/y; month names differ by region (notes); default يناير فبراير مارس… (Egypt, Gulf; NF-AR). Hijri is secondary in the Gulf (CLDR); keep the game's calendar.
- **Time**: 12-hour with ص / م (CLDR, NF-AR); Windows uses 24-hour for the Maghreb (WIN).
- **Currency**: number then symbol (ر.س. ج.م. د.إ.) (CLDR); NF-AR spells it out. **Ordinals**: الأول الثاني…; two-digit as "الـ15" (NF-AR).

## 5. Register and voice
- **MSA throughout**: literary past-tense narration, plain UI; translate meaning, not idioms (MS-AR).
- **"You" marks gender and number**: أنتَ m., أنتِ f., أنتما two, أنتم m./mixed pl., أنتنّ f. pl. (WPGRAM); verbs, imperatives, adjectives and suffixes follow (ذهبتَ / ذهبتِ, اذهب / اذهبي, مستعدّ / مستعدّة, لك / لكِ).
- **Player address**: platform UIs use the masculine singular as the generic form (PS: انتقل، حدد). Where the game knows the player's gender, one string per gender (section 6). MS-AR's gender-neutral rewording is house style, not the default.
- **Buttons**: verbal nouns (حفظ، تحميل، خروج، رجوع) are the norm (MC, WES) and carry no gender (MS-AR); imperative buttons (احفظ، ارجع) also occur (STK). One style per title.
- **Groups**: أنتم mixed, أنتنّ women only, dual for exactly two; English plurals of two items become dual (MS-AR).
- **Character sheet**: gender (or unknown, decided from evidence), number, address to and from the player, titles, quirks. First-person verbs hide gender, adjectives show it (أنا متعب / متعبة). Characters keep gender and voice; never slash forms.
- **Archaic and royal**: مولاي، سيّدي، جلالة الملك; classical particles (إنّ، لعلّ) for thee/thou; MSA has no T/V, so politeness lives in titles.
- **Dialect for flavour**: a few dialect words in MSA sentences where the English marks speech; NF-AR keeps MSA even for dialect content.
- **Profanity**: as strong as the source, not censored, not added (NF-AR).

### Religion and fictional faiths
Arabic separates the proper name of God in Islam and Christianity (الله) from the generic word for a deity (إله, pl. آلهة) (WPALLAH, NAV). Owner's rules:
- **Translate faithfully.** Fictional gods, worship, demons, magic, alcohol and gambling stay; nothing is cut or softened (official releases have softened, e.g. The Witcher 3 generalized pork, REV). Add a content notice instead (section 10).
- **Fictional deities**: إله / إلهة / آلهة / الآلهة, ربّة for a goddess where natural. Never الله for a fictional deity.
- **No Islamic formulae for fictional faiths**: الحمد لله، إن شاء الله، سبحان الله، بسم الله، لا إله إلا الله، ما شاء الله، اللهم، والله as an oath. "Thank the gods" → شكرًا للآلهة; "By the gods" → أقسم بالآلهة; "gods willing" → إن شاءت الآلهة.
- **Real-world God**: when the source means the God of a real Abrahamic faith (modern or historical Earth), الله is right; Arab Christians and Arabic Bibles use it (WPALLAH, NAV). "Oh my God" → يا إلهي (Arabic Bibles render "my God" إلهي, NAV). A fictional single god → الإله or its name.
- **Islamic ritual words stay out of fictional rites**: no صلاة (ritual prayer), وضوء، مسجد، قبلة (qibla; the same letters mean "kiss", so do not lint it), حج، إمام، قرآن، سورة، نبي، رسول. Use دعاء، تضرّع، ابتهال، معبد، مزار، هيكل، كاهن / كاهنة, the faith's own "كتاب مقدّس", عرّاف، نبوءة (section 7).
- **Do not insert Islamic phrases** to make fantasy NPCs sound local.
- **Real Islamic content** (Quran text, the call to prayer) is the most sensitive material: Kakuto Chojin was withdrawn and LittleBigPlanet recalled over Quranic text in audio (WPKC, WPLBP). Translate accurately what the source says and name it in the notice.

## 6. Runtime-assembled text
- **Plurals** (CLDR, six): zero 0; one 1; two 2; few n%100 = 3-10; many n%100 = 11-99; other 100-102, 200…, fractions. gettext nplurals=6 (WES, STK). CLDR pairs: {0} ولد / ولد واحد / ولدان / {0} أولاد / {0} ولدًا / {0} ولد.
- **Number agreement** (WPGRAM): 1-2 follow the noun and agree (سيف واحد، سيفان); 3-10 take the opposite gender and a genitive plural (ثلاثة سيوف، ثلاث جرعات); 11-99 a singular accusative (15 سيفًا); 100+ a genitive singular (100 سيف). Digits do not remove the noun change.
- **Seen failures**: "%s مستويات سحر" for every count; "%s يوم (أيام)" (MC). Fix: six plural keys; the colon pattern "المستوى المطلوب: %s" (MC); MS-AR's words for 0-2 (لا يوجد…, … واحد, dual).
- **Definiteness**: ال is attached and the adjective repeats it (سيف حديدي / السيف الحديدي). Store indefinite and definite forms; a template cannot prefix ال to `%s`. Sun letters change only pronunciation (WPSUN).
- **Attached words**: و ب ل ك ف join the next word (CLDR list "{0} و{1}"). Before a slot, digit or Latin word, join with tatweel: لـ%s، بـ%s، الـIP (MC, WES, NF-AR). ل + ال → لل (للملك): a definite name in "لـ%s" needs a variant or a rephrase.
- **Gender agreement**: "%s قُتل" m. / "%s قُتلت" f.; MC uses the masculine for everyone. Verb-first order agrees in gender but stays singular (WPGRAM). Non-human plurals take feminine singular agreement (WPNOUN). Tag nouns and names: gender, human or not.
- **Player gender**: one string per gender for every line addressing or describing the player (أنتَ جاهز / أنتِ جاهزة). No token: add one that reads the player's sex at draw time.
- **Order**: Long Sword → سيف طويل; Sword of Fire → سيف النار; Raistlin's Staff → عصا رايستلين (no ال on the first noun; adjective last: عصا رايستلين السحرية). Reorder `%1$s %2$s`.
- **Lists**: A وB وC, conjunction repeated, no comma (CLDR, NF-AR).
- **Mixed runs**: Latin and numbers stay LTR; punctuation after a Latin slot can jump sides ("!Raistlin"); isolate risky slots with FSI…PDI where the engine runs UAX #9 (UAX9).

## 7. Terms and conventions
- **House conventions** (style sheet): digit set; quotes (straight " " in MS-AR, NF-AR, MC; « » in the CLDR punctuation set; CLDR delimiters ” “); button style; … or "..."; stats spelled out or abbreviated.
- **Punctuation**: ، ؛ ؟ for , ; ? (MS-AR, NF-AR, MC); no space before, one after; brackets stored logically, mirrored on display (UAX9 L4).
- **No capitals**: quote UI names when they must stand out (MS-AR).
- **Names**: transliterate by pronunciation (NF-AR): v → ف (ڤ in places), p → ب, long vowels with ا و ي; one spelling per name; meaningful nicknames translated.
- **Abbreviations**: rare (MS-AR: م. for معلومات, كم); spell stats out when they fit.

| English | Arabic (sources in notes.md) |
|---|---|
| Continue | متابعة (MS-AR), استمر (MC), مواصلة (WES) |
| Save / Load | حفظ / تحميل (WES, MC) |
| Settings / Options | الإعدادات (WES, PS) / الخيارات (MC) |
| Quit Game | الخروج من اللعبة (WES, MC) |
| Back / Cancel / OK / Done | رجوع / إلغاء / موافق / تم (MC) |
| Easy / Normal / Hard | سهل / عادي / صعب (WES) |
| Inventory / Achievements | الحقيبة (MC) / الإنجازات (WES, STK) |
| Level / XP / HP | المستوى / نقاط الخبرة / نقاط الحياة (WES) |
| Attack / Defense / Damage / Armor | هجوم / الدفاع / ضرر / درع (WES, MC) |
| Victory / Defeat / You Died! | انتصار / الهزيمة / لقد مت! (WES, MC) |
| Upload / Download | تحميل / تنزيل (PS): clashes with Load |

| Fictional-faith term | Arabic |
|---|---|
| god / goddess / the gods | إله / إلهة، ربّة / الآلهة |
| prayer, pray (to them) | دعاء، تضرّع، ابتهال / يدعو، يبتهل |
| temple / shrine / sanctuary | معبد (WES) / مزار / هيكل |
| priest / priestess | كاهن (MC) / كاهنة |
| scripture / prophecy / oracle | النصوص المقدّسة / نبوءة / عرّاف، عرّافة |
| Thank the gods / By the gods | شكرًا للآلهة / أقسم بالآلهة |
| Oh my God (modern) | يا إلهي |

- **Genre terms are unsettled**: the same English term gets different Arabic renderings across games (REV); fix one per series.
- **Hotkeys**: keep keys Latin and show them: "[S] حفظ"; key names stay Latin ("Shift الأيسر", MC). Arabic-letter keys work only in the Arabic layout and an underline cannot mark a letter in a joined word; MS-AR avoids أ and ج ب ي و ر ز ؤ as access keys.
- **Typed answers**: accept English and Arabic (fold أ إ آ → ا, ة → ه, ى → ي; strip harakat, tatweel) or show "العمدة (MAYOR)".

## 8. Review lints
```
[ﭐ-﷿ﹰ-﻿]   presentation forms in a translation file
\?|[ء-ْ]\s?[,;]   Latin ? , ; in Arabic text (use ؟ ، ؛)
[یکہۀەھ۰-۹]   Persian/Urdu/Kurdish look-alikes ی ک ہ ۀ ە ھ, Persian digits
(?<![ء-ي])[وفبلك]\s+(?=%|\{|\d|[A-Za-z])   clitic detached from a slot, digit or Latin word
(?<![ء-ي])و\s+(?=[ء-ي])   detached conjunction و
ـ(?![%{\dA-Za-z٠-٩"«(\[])   stray tatweel
[٠-٩][^\n]*[0-9]|[0-9][^\n]*[٠-٩]   mixed digit systems
ى(?=[ء-ي])   alef maqsura inside a word
\b(فى|الى|إلي|انا|اذا|هذة)\b   Egyptian ى for ي, missing hamza, هذه misspelled
[ء-ي]ه\b   final ه: check for ة (hint)
[A-Za-z]{3,}   leftover English (allowlist names, keys, HP/XP)
[‎‏؜‪-‮⁦-⁩]   bidi controls (only where allowed)
\s[،؛؟!:.]|[،؛؟](?=[^\s"»)\]])   spacing around punctuation
[؟!]{2}|\.\.\.   ؟! pairs; three dots (if … chosen)
\b(أنتِ|لكِ|عليكِ|تريدين|اذهبي)\b   feminine "you": check sheet / player variant
\b(أنتم|لكم|أنتما|لكما)\b   plural or dual "you" toward one listener
(%\w|\{\w+\})\s+[ء-ي]+   number + noun: plural category
(%\w|\{\w+\})\s+(قُ?تل|انضم|غادر|مات|وجد)\b   masculine verb after a slot
\bالله\b|اللهم|إن ?شاء ?الله|الحمد ?لله|سبحان ?الله|بسم ?الله|لا إله إلا الله|ما ?شاء ?الله|\bوالله\b   Islamic name/formulae
\b[وفبل]?(ال)?(صلاة|صلوات|وضوء|مسجد|مساجد|حج|إمام|قرآن|سورة|نبي|أنبياء|رسول|رسل)\b   Islamic ritual words
```
The last two are errors when the chunk is tagged fictional-faith or the glossary marks the game's religions as fictional; elsewhere they become `Note:` lines.

**Review focus**: add types agreement / plural / gender-of-you / bidi. Seen in MC: Inventory as both جرد (stocktaking) and الحقيبة; passive calque "%1$s تم قتله من قبل %2$s". Reject neutral rewrites, merged player-gender pairs, dialect drift and Islamic phrases in fantasy dialogue.

## 9. Drawn-text checks in tests
- **Unjoined letters** (no shaping); **wrong forms** (initial shape at a word end, ل ا for لا): shaped in the wrong order or across spaces.
- **Reversed**: whole words backwards (no reordering); Latin or numbers reversed ("emaG", "52" for 25) because the whole line was reversed; line order inverted (wrapped after reversing).
- **Alignment**: left-aligned lines; punctuation on the wrong end.
- **Mirroring**: ( ) [ ] « » facing the wrong way; arrows and progress bars against the reading direction; maps, clocks and keyboard-relative hints mirrored when they should not be (Godot mirrors UI only, never sprites) (GODOT).
- **Marks**: harakat on the next letter (separated from the base when reversing); dots or marks clipped in buttons and rows.
- **Mojibake** (from CP): `ط§ظ„ط¹ط±ط¨` UTF-8 read as cp1256; `ÇáÚÑÈ` cp1256 read as cp1252; ? or boxes = missing forms.
- **Digits**: the chosen set; GDI substitution can show ٠-٩ for stored 0-9 (GDI).
- **Test strings** per font and size: `ببب ججج ععع ههه ييي`, `لا لأ لإ لآ`, `مُحَمَّدٌ`, and `حصلتَ على 25 قطعة ذهبية من Raistlin (مرتين)!`.
- **Agreement**: counts 0, 1, 2, 3, 11, 100, 101; m., f., non-human nouns; both player genders. **Input**: a typed Arabic name joins while typing, caret at the left end, Backspace removes the last logical letter.

## 10. Release checklist additions
- [ ] Shaping test strings correct in every font and size; lines right-aligned, wrapped in logical order, mixed runs correct.
- [ ] Hotkeys shown as Latin keys, working in both layouts; typed names accept Arabic or the readme says Latin only.
- [ ] Plural, number-noun and gender forms checked (0/1/2/3/11/100, m./f./non-human, both player genders).
- [ ] Religion rules applied; one neutral content notice in the readme and on the download page listing only what the game has, e.g. `تنبيه: تحتوي اللعبة على آلهة وعبادات خيالية، وشياطين، وسحر، وكحول، وقمار.` ("contains fictional gods and worship, demons, magic, alcohol and gambling").
- [ ] `README_AR.txt` UTF-8 with BOM, CRLF; states MSA, the digit choice and how to switch keyboard layout; Notepad shows it left-aligned until switched to right-to-left reading order (notes).
- [ ] Zip names ASCII; Arabic names only as UTF-8 with the UTF-8 flag. VERSIONINFO 0x0401.
- [ ] Arabic chosen by the patch, not by the Steam language (STEAMW).
- [ ] Tested on Arabic (1256) and non-Arabic system locales; path test with an Arabic user name; save folders stay English.
- [ ] Font credits, OFL.txt (CC BY credit for Arabixel); LGPL shapers (FriBidi, python-bidi) only at build time, not linked into a shipped DLL (core 11).
