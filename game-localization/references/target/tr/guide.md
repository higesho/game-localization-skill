# Turkish as the target language

What changes when the target is Turkish. Cases in parentheses are game titles. Sourced facts and codes are in [notes.md](notes.md). One variant: Türkiye Turkish, spelled after TDK.

## 1. Scope and variants
- Tag `tr` / `tr-TR`; Windows LANGID 0x041F (VERSIONINFO); Steam API language `turkish`; Infinity EE `lang/tr_TR` (if the engine knows it). Search exes for `tr_TR`, `tr-TR`, `TRK`, `TUR`, `turkish`, 0x41F.
- No regional variants. Spelling follows TDK's Yazım Kılavuzu (TDK). Record house choices in the style sheet: circumflex, quotes, sen/siz per category (section 5).
- Work folder `_tr\`; test prefix `<ABBR>TR_TEST`; redirected files in `%LOCALAPPDATA%\<abbr>_TR`.
- Readme in Turkish, ASCII file name `BENIOKU.txt`, UTF-8 with BOM, CRLF.
- Non-ASCII path test: Documents shown as `Belgeler` (*unverified*), user names like `Şükrü`, `Kullanıcı`.

## 2. Encoding and character set
- **Set**: ç ğ ı ö ş ü Ç Ğ İ Ö Ş Ü (12 beyond ASCII); â î û Â Î Û if the style sheet uses them; ’ “ ” … if used. ₺ only in Unicode engines, else TL or lira. No em dash needed (MS-TR).
- **Four i's**: i/İ dotted, ı/I dotless; separate codes and glyphs; they separate words (kır/kir, ılık/ilik).
- **Cedilla, not comma below**: never Romanian ș (U+0219), never ş drawn with a comma.
- **Code pages** (CP):

| Code page | Coverage |
|---|---|
| CP437 | ç Ç ö Ö ü Ü â î û; lacks ğ Ğ ı İ ş Ş Â Î Û |
| CP850 | adds ı D5, Â Î Û; lacks ğ Ğ İ ş Ş |
| CP857 (DOS Turkish) | all: ı 8D, İ 98, ğ A7, Ğ A6, ş 9F, Ş 9E, Â B6, Î D7, Û EA |
| cp1254 | cp1252 with Ğ D0, İ DD, Ş DE, ğ F0, ı FD, ş FE |
| ISO-8859-9 | Latin-1 with the same six swaps; no “ ” … |
| UTF-8 | every Turkish letter 2 bytes (ı C4 B1, İ C4 B0, ş C5 9F) |

- **Scheme**: Unicode engines as-is (only atlas glyphs may be missing). cp1252/Latin-1 fonts: feed cp1254 and redraw cells Ð Ý Þ ð ý þ as Ğ İ Ş ğ ı ş (English never uses them); unredrawn, players see "Ýstanbul, ðþý". DOS bitmap fonts: put the 6 missing letters in free slots, preferring the cp1254 or CP857 code so text files stay readable; 12-18 slots fit statically (CP857 itself matters only for VGA text mode).
- **Pass 1254** instead of CP_ACP; CP_ACP is 1254 only on a Turkish system locale (Divine Divinity, ToEE).
- **Case conversion**: i ↔ İ, ı ↔ I (UCD); others pair normally.
  - C-locale toupper: "iksir" → "IKSIR" (İKSİR), ı ğ ş stay lowercase ("KıLıÇ").
  - `& 0xDF` / `sub 0x20` on cp1254: ç ğ ö ş ü correct by luck, but i → I and ı FD → İ DD: the i's swap.
  - Lowercasing: I → ı, İ → i; default Unicode gives i + U+0307 (two code points: buffer overflow, stray dot) (UCD).
  - Route every site through a Turkish table, or NOP it and write capitals into the translation (HoMM1/2, ToEE, Dungeon Lords); MS-TR also does all-caps by hand.
- **English game on Turkish systems**: culture-aware .NET ToUpper/Equals and Java toUpperCase() without a locale give "file" → "FİLE", "ITEM" → "ıtem"; file names and keys stop matching (NET, JAVA). Your own hooks use ordinal/invariant case (`OrdinalIgnoreCase`, `ToUpperInvariant`, `Locale.ROOT`). On "file not found", first run the unpatched game on a Turkish locale.
- **Sort order**: a b c ç d e f g ğ h ı i j … o ö p r s ş t u ü v y z; strcmp puts them after z.
- **Hooked typed compares**: fold i İ ı I and accept s/ş, g/ğ, c/ç, o/ö, u/ü.
- **Initials**: one-byte `%c%c%c` initials collide (Savaşçı / Sihirbaz both S).

## 3. Fonts and glyphs
Free-licensed only; credit in the readme, ship OFL.txt.
- **High resolution**: Noto Sans/Serif, Source Sans 3, PT Sans/Serif, Fira Sans; check ş ç show a cedilla. **8x16**: GNU Unifont.
- **Pixel sizes**: draw the 6 missing glyphs in the game's style rather than swap the font; many pixel fonts are Latin-1 only.
- **Build from existing letters**: ı = i without dot (a real glyph); İ = I + dot; ğ Ğ = g G + breve; ş Ş ç Ç = s S c C + cedilla. With scarce slots, overlay the mark at a per-letter offset.
- **Headroom**: İ Ğ Â Î Û rise above cap height; ç ş Ç Ş need a descender row; ğ both. In order: shorten capitals 1 px font-wide; squeeze the mark to 1 px or let it touch; raise line height and fix positions computed from it (EoB1). Never drop İ's dot or a cedilla.
- **Widths**: ı as narrow as i; every new glyph needs a width entry. Scaleform clipped cedillas until the baseline was fixed (HoMM6).

## 4. Layout
- **Length**: up to ~30% over English (LD); labels of 1-10 characters 2-3x (W3C). Long single words (Yerleştirilemeyenlerden). Relocation is the norm; tail-shared strings rarely survive (ERKEK / KADIN).
- **Wrap**: at spaces; no kinsoku or break spaces. Do not hyphenate (TDK splits by syllable, never one letter alone; engines cannot); shorten instead.
- **Apostrophe binds**: Ankara'ya stays one word; patch wraps that break at `'` `’`. NBSP for "25 dk." is optional.
- **Abbreviations**: last resort (MS-TR). House: Sv. (Seviye), Sld. (Saldırı), Sav. (Savunma), Maks./Min., dk./sn.; community YP / TP (WES) or HP / XP. Glossary them.
- **Formats** (only where the engine formats; else leave it):
  - Numbers 1.234,5, four digits grouped too (TDK, CLDR).
  - Percent first, no space: %50 (TDK, CLDR, MS-TR); "%d%%" → "%%%d".
  - Currency "1.234,56 TL" or lira (NF-TR); CLDR ₺1.234,56 needs a Unicode font.
  - Ordinals: 15. or 15'inci, never 8.'inci (TDK); "%d. kat" fits every number. II. Dünya Savaşı; ikişer, not 2'şer.
  - Dates 31.12.2026 (CLDR d.MM.y), 31 Aralık 2026; months and weekdays lowercase outside a specific date (NF-TR). Time 18:30 in UI (CLDR); TDK and subtitles 18.30.
- **Subtitles** (NF-TR): 2 lines, 42 chars, 17 cps (children 13); break after gerunds, adverbs, postpositions (için, dek) and punctuation, before conjunctions; keep gibi/diye with their phrase; never split noun/adjective or verb/auxiliary; one to nine in words.

## 5. Register and voice
Address is marked in every verb and possessive (gidiyorsun, kılıcın / gidiyorsunuz, kılıcınız); switching changes the whole line.
- **Player-directed**: game text uses sen ("Öldün!" MC; SPD); platforms siz ("…emin misiniz?" STEAM, PS) and so does MS-TR house style. Default: sen in narration and game messages; siz only for a formal tone or meta UI deliberately in platform style. Record per category; never mix within a speaker or menu (SPD mixes: a defect).
- **Buttons**: bare imperative in either register (Kaydet, Yükle, Sil, Devam Et, Oyundan Çık). Instructions follow the register: "Bir sınıf seç" / "seçin".
- **Character sheet**: gender (or "unknown"), address to the player (sen / siz / 3rd person + title), player's address to them, vocabulary layer (everyday, slang, Ottoman-flavoured), quirks, kinship choice.
- **Typical**: sen among adventurers, friends, enemies, rough speakers, gods to mortals; siz from servants, merchants, officials to strangers, often + efendim; Ahmet Bey, Ayşe Hanım; royalty in the 3rd person (Majesteleri emrederse…).
- **Old and royal speech**: efendim, zira, lakin, hükümdar, kulunuz (the layer MS-TR's avoid-list targets) for speakers who need age or rank; readable; never in UI.
- **Gender**: no grammatical gender, one pronoun o; most player-gender variants collapse. Gendered words remain (kral/kraliçe, lordum/leydim, beyefendi/hanımefendi, abi/abla, oğlum/kızım, adam/kadın): one string per player gender where the original has a token (BG dialogF) or Turkish needs such a word.
- **Do not flatten**: characters keep their gender; when English he/she carries who-did-what, use the name or adam/kadın, not an ambiguous o; do not invent gender for singular they.
- **Kinship**: aunt teyze/hala/yenge, older brother abi/ağabey, sibling kardeş (NF-TR); record in the sheet.
- **Colloquial speech** fits the character's age and tone; over-literal dialogue was the main fault of Uncharted 4's subtitles (U4). Match profanity strength (NF-TR). Gamer anglicisms ("level atladım") only in casual character speech.
- **Religion and fictional faiths** (core/translation.md, "Religious vocabulary in the target culture"; *unverified* working practice): fictional deities are tanrı / tanrıça / tanrılar ("Thank the gods" → Tanrılara şükür; "By the gods" → Tanrılar adına), never Allah; no Islamic set phrases for fictional faiths (inşallah, maşallah, Allah'a şükür, bismillah, vallahi, Allah aşkına); keep namaz, abdest, cami, mescit, kıble, hac, imam, Kuran, sure, peygamber out of fictional rites (dua, ibadet, tapınak, mabet, sunak, rahip / rahibe, kâhin instead). A real-world monotheistic God can be Allah or Tanrı as the setting suggests; "Oh my God" → Aman Tanrım. Content stays uncut; add a content notice (section 10).

## 6. Runtime-assembled text
Suffixes attach to the inserted word: "Send to %s" → Rodrigo'ya / Elly'ye (MS-TR). Never leave a fixed suffix on a variable.
- **Harmony** from the last vowel. Two-way (e i ö ü → e; a ı o u → a): -e, -de, -den, -ler, -le. Four-way (e i → i; a ı → ı; o u → u; ö ü → ü): -i, -in, possessive -i, mi, -inci.
- **Buffers** after a vowel: y (Baltayı, Baltaya), n (Baltanın), s (Baltası). **Assimilation** after f s t k ç ş h p: -te/-ten (kitapta, Ahmet'ten).
- **Possessive compounds** add n: Ateş Kılıcı → Ateş Kılıcını, Kılıcına.
- **Exceptions**: softening in common nouns (kitap → kitabı); names keep spelling (Ahmet'i; TDK writes Ahmedi); front suffixes on some loanwords (saate, kontrolü, rolü).
- **Apostrophe** before inflection on names, abbreviations, numerals (Ankara'ya, TDK'nin, 1985'te); not on common nouns (kılıca), derivations and plurals of names (Türkçe, Ahmetler), institution names (Türk Dil Kurumundan) (TDK). Foreign names follow pronunciation: Tommy'ye, FBI'a, TV'ye, Raistlin'e (NF-TR, MS-TR).
- **Numbers** by the last spoken word (units, else tens, else yüz, else bin: 1985'te, 300'e, 2000'de):

| Last word | Dat / acc / loc |
|---|---|
| bir 1, beş 5, sekiz 8 | 'e / 'i / 'de (5'te) |
| iki 2, yedi 7, yirmi 20, elli 50 | 'ye / 'yi / 'de |
| üç 3, dört 4, yüz 100 | 'e / 'ü / 'te (100'de) |
| altı 6 | 'ya / 'yı / 'da |
| dokuz 9, on 10, otuz 30, milyon | 'a / 'u / 'da |
| kırk 40, altmış 60 | 'a / 'ı / 'ta |
| yetmiş 70, seksen 80, bin 1000 | 'e / 'i / 'te (80'de) |
| doksan 90, sıfır 0, milyar | 'a / 'ı / 'da |

  Ordinals likewise: 1'inci, 2'nci, 3'üncü, 6'ncı.
- **Fixes, preferred first**: (1) rephrase so the slot needs no suffix: subject or label ("%s seni gördü", "Hedef: %s"), a fixed head noun ("%s adlı oyuncuya" LD; "%2$s oyuncusuna" MC), passive with tarafından ("%1$s, %2$s tarafından katledildi" MC); (2) closed sets store nom/acc/dat/loc/abl/gen forms picked by token; (3) open sets: draw-time resolver for `%s{dat}` reading last vowel and final letter, adding the apostrophe for names, with per-name override tags; (4) unknown content: no suffix, rephrased (MS-TR).
- **Verb-final**: "%s hits %s with %s" → "%1$s, %3$s ile %2$s{acc} vurdu". Unnumbered arguments keep their order (MS-TR); reorder in the hook per caller (context.json).
- **Possessives**: "%s's %s" → two suffixes (Raistlin'in Asası); translate whole phrases per item.
- **Plurals**: CLDR one/other; nouns stay singular after numerals ("3 altın", "%d öğe silinemiyor"), so one string fits all counts.
- **Lists**: "A, B ve C"; the last item carries the suffix (kılıç, kalkan ve miğfere).

## 7. Terms and conventions
| English | Turkish (sources in notes.md) |
|---|---|
| Settings / Options | Ayarlar / Seçenekler |
| New Game / Continue | Yeni Oyun / Devam Et |
| Save / Load / Loading | Kaydet / Yükle / Yükleniyor |
| Quit Game / Back to Game / Exit | Oyundan Çık / Oyuna Dön / Çıkış |
| Yes / No / Cancel / Back | Evet / Hayır / İptal / Geri |
| Inventory / Item / Quests | Envanter / Eşya / Görevler |
| Level / Experience / Health | Seviye / Tecrübe or Deneyim / Can or Sağlık |
| Attack / Armor / Strength / Skill | Saldırı / Zırh / Güç or Kuvvet / Yetenek |
| Easy / Normal / Hard | Kolay / Normal / Zor |
| Achievements / You Died! | Başarımlar (Steam) / Öldün! |

- **Short-word traps**: N/S/E/W → K/G/D/B; Space key → Boşluk (not uzay); "save the prince" → kurtar; Load/Install/Upload all Yükle; Open → Aç, not Açık (shop sign); Free → bedava/serbest; Light → ışık/hafif; goods Plate → tabak, Scales → terazi (ui_short.py, keyfix.json).
- **False friends** (WV): aktüel ≠ actual (gerçek), eventüel ≠ eventually (sonunda), apartman ≠ apartment (daire), petrol ≠ petrol UK (benzin).
- **Calques** (MS-TR): "bir" for every "a"; needless pronouns (Senin kılıcın → Kılıcın); overused passive and "için"; "üzgünüz" for routine sorry (maalesef); suretiyle, vasıtasıyla in UI.
- **Messages**: "Kaydediliyor..."; errors passive ("… yüklenemedi") (MS-TR).
- **Capitalization**: sentence case; lowercase after a colon unless a sentence follows; all-caps by hand with Turkish pairs (KILIÇ, İKSİR).
- **Circumflex** (TDK): homographs (hâlâ "still" / hala "aunt", kâr/kar), palatal k g l in loanwords (kâğıt, dükkân), -î (askerî); NF-TR requires it on homographs. Decide once.
- **Punctuation**: no em dash, no "&" (MS-TR); fewer exclamations than English; suffix on the word before a parenthesis.
- **Quotes**: “ ” with ‘ ’ inside (print, CLDR) by default where the font has them; MS-TR and NF-TR use straight " " (house style). Add none the source lacks (SpellForce).
- **Names**: shorten titles, keep names (Trinket Mage Pryss → Büyücü Pryss); no replacement (Drake ≠ Ejderha) or cut letters (Glantris ≠ Glatris). Each proper noun gets a suffix tag.
- **D&D**: no current official Turkish edition found; Zırh Sınıfı, Can Puanı are community terms (*unverified*); one series glossary.
- **Hotkeys**: letters of the translated label (Kaydet → K), unique per menu; never ç ğ ı İ ö ş ü; avoid I (types ı on Turkish Q) (KBD). Scan-code games see positions, which differ on Turkish F. Fallback "Çıkış (Q)".
- **Typed keywords**: "belediye başkanı (MAYOR)" + "type the answer in English", unless the hook accepts both.

## 8. Review lints
```
\b(icin|degil|cok|simdi|sey|boyle|cikis|kilic)\b       ASCII Turkish (many hits: fix the encoding step)
[ÝýÞþÐð]|Å[Ÿž]|Ä[±°Ÿ]                                   mojibake (cp1254 or UTF-8 read as cp1252)
[șȘțȚ]                                                 Romanian comma-below letters
[əƏ]                                                   Azerbaijani drift
(m[ıiuü]s[ıiuü]n[ıiuü]z|s[ıiuü]n[ıiuü]z|[ıiuü]n[ıiuü]z)\b   siz forms (vs sheet; plural you is fine)
\b(sen|sana|seni|senin)\b|m[ıiuü]s[ıiuü]n\b            sen forms (vs sheet)
(%\d*\$?[sdi]|\{\w*\})'?[a-zçğıöşü]+                   suffix fused to a placeholder, no resolver token
\b\d+\s+\w+(ler|lar)\b                                 plural noun after a numeral
\d+\s?%(?!%)|%[ds]%%                                   percent sign after the number
\d+\.'                                                 ordinal with period and suffix
\b[Üü]zgün(üz|üm)\b|\b(aktüel|eventüel)\b              calque, false friend
—|\s&\s                                                em dash, ampersand
\bhala\b                                               hâlâ "still"? check the English
\b[A-ZÇĞİÖŞÜ]*I[A-ZÇĞİÖŞÜ]*\b                          all caps with I: compare glossary (i → İ)
\b(the|and|you|of|with|your)\b                         leftover English
\bAllah|inşallah|maşallah|bismillah|vallahi|\b(namaz|abdest|cami|mescit|kıble|imam|Kuran|peygamber)   Islamic name, phrases, ritual words (errors in fictional-faith text)
```
Also: glossary name + suffix without apostrophe (Ankaraya), common noun with one (kılıç'a); suffix vowel vs the name's harmony tag; menu mixing Seç and Seçin; variant counts (Can/Sağlık, Tecrübe/Deneyim, abbreviations); low share of ı ş ğ per 1,000 letters; mid-sentence Title Case; abla, kraliçe, leydim vs sheet gender.

## 9. Drawn-text checks in tests
- Log drawn strings with hex bytes or code points; NFC both sides; compare per character.
- **Count** ç ğ ı i İ I ö ş ü per string in translation and drawn.txt; any difference fails (count i and ı apart).
- **Dropped marks** (ş → s, ğ → g, İ → I, ı → i), replacement glyphs (?, box, blank).
- **Mojibake**: `Ýstanbul`, `þ ý ð` (cp1254 as cp1252); `ÅŸ Ä± Ä°` (UTF-8 as cp1252); box drawing (cp1254 as CP437/850); `ì ÿ º ƒ` (CP857 as CP850/437).
- **Test string** `ÇĞIİÖŞÜ ÂÎÛ çğıiöşü âîû` placed once per font and size (title, menu, dialogue, small status and number fonts), read at native size.
- **Clipping**: zoom into top and bottom rows of İ Ğ Ç Ş ğ in labels, buttons, tight list rows, highlighted rows.
- **Case**: headings show İ for i, I for ı, no lowercase ğ ş.
- **Suffixes**: assembled lines with vowel-final, consonant-final, foreign names and numbers 6, 40, 100 inserted.
- **Typed input** of ç ğ ı İ ö ş ü: accepted, stored, drawn.
- **Turkish locale**: run unpatched and patched once (or .NET/Java/Unity culture tr-TR); if unpatched also fails ("items.dat" → "İTEMS.DAT"), the patch is not the cause.

## 10. Release checklist additions
- [ ] Religion rules (section 5) applied; a neutral content notice (fictional gods and worship, demons, magic, alcohol, gambling as applicable) in the readme and on the download page.
- [ ] Every font and size has all 12 letters (plus â î û, “ ” ’ if used); small fonts too; ı is a real glyph; no clipped marks.
- [ ] All-caps uses Turkish pairs; the game's case conversion is patched or bypassed.
- [ ] Hotkeys unique per menu, no Turkish letters, none on I; pressed with the Turkish Q layout (and F where scan codes are read).
- [ ] Typed input takes Turkish letters, or ASCII spellings are accepted with Turkish-aware folding and the readme says so.
- [ ] Tested once on a Turkish system locale, patched and unpatched.
- [ ] Non-ASCII path test (Şükrü, Kullanıcı, Belgeler); W-series APIs (HoMM3); save-folder names stay English (BG2EE).
- [ ] `BENIOKU.txt` in UTF-8 with BOM and CRLF; zip names ASCII, or UTF-8 with the UTF-8 flag (never cp1254/CP857 bytes with the flag).
- [ ] Readme names the address form (sen or siz) if players may ask, and TDK as spelling reference.
- [ ] VERSIONINFO 0x041F; font credits and OFL.txt.
