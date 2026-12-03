# Átadás a chatnek · AI a marketingben

Ebben a mappában néha közvetlenül a fájlokban írjuk át a szöveget, nem a claude.ai chatben. Ez a doksi gyűjti ezeket a kézi módosításokat, dátumozott szakaszokban, a legfrissebb elöl.

**Ha az `ai-a-marketingben/` bármelyik fájljából teljes új változat készül a chatben, előbb ezt a listát kell beépíteni**, különben a következő fájlátadás némán visszaírja a régi szöveget.

A doksi munkadoksi: nem kap `cp` sort a `.cpanel.yml`-ben, nem megy ki a webre.

---

## A generátor a hiteles forrás (2026. november 4. óta)

A kezdőlap és a hat diasor a `forras/` mappában lévő generátorból készül: a szövegek a `content.py`-ban, a HTML és a CSS a `build.py`-ban van. **Minden további szövegmódosítás a `forras/`-ban készüljön**, és onnan generálódjanak a fájlok. Ha valaki mégis kézzel javít egy HTML-t, azt vissza kell vezetni a generátorba, különben a következő futtatás eltörli.

2026. november 4-én a generátor szinkronba került a kézzel szerkesztett fájlokkal: a kimenete bájtra megegyezik a kinn lévő hét HTML-lel.

**A `build.py`-t soha ne futtasd a helyén.** A saját mappája szülőjébe ír, vagyis egyenesen az `ai-a-marketingben/` mappába: ott futtatva felülírja mind a hét fájlt. Ellenőrzéshez másold a `forras/` mappát egy ideiglenes helyre, ott futtasd, és md5-tel vesd össze a kimenetet.

### A heti nyitás egyetlen szám

A `content.py` tetején:

```python
NYITVA = 1   # eddig az alkalomig kattinthatók a linkek a kezdőlapon és a felső sávban
```

Ebből származik a kezdőlap gombjainak és a felső sáv elemeinek állapota is: ami `<= NYITVA`, az élő link, ami fölötte van, az szürke `off`. A diasor saját eleme a sávban akkor is `on` marad, ha a száma nagyobb a `NYITVA`-nál. A következő alkalom megnyitása tehát: a szám átírása és egy futtatás (ideiglenes másolatban, utána a fájlok másolása a helyükre), nem kézi szerkesztés nyolc fájlban.

---

## 2026. december 3.: a deck 14 diás váza az 5. alkalom végén

Oktatói kérés, 2026. december 3. reggel: a deck összefoglaló arról, mire jutottak a hallgatók az eddigi alkalmakon, 10-15 diában; a mai (5.) alkalom utolsó feladata a deck összeállítása. Az 5. diasort a hallgatók még nem látták, ezért felülírható volt. A változás a `content.py` végén van, a „2026. december 3. reggel” fejléc alatt.

- Oktatói pontosítás, 10:07-10:08: a dián csak az legyen, mit tartalmazzon a deck és miért; nincs kártya, nincs prompt; a dia az 5. diasor legvégére kerül. Ezért nincs külön deckvázlat- és decképítő feladat.
- Új adat: `DECK_WHY` (14 sor: dia, mit tartalmaz, miért) és `DECK_OUTLINE_INFO`. A `build.py` `sx_outline` függvénye egyszerű táblázatként rajzolja (`.olt` CSS), a dia helyét az `S5_SLIDES` adja (`('outline',)`).
- A 14 dia: 1. Címlap, 2. A feladat, 3. Piac és verseny, 4. Márkaplatform, 5. Célcsoport, 6. Személyiség és arculat, 7. Kampánycél és fő üzenet, 8. Insight, big idea, szlogen, 9. A bevezetés menete, 10. Kulcsvizuálok, 11. Posztok, bannerek, hírlevél, 12. Weboldal és spot, 13. Médiamix és büdzsé, 14. Miért ez a kampány nyer. A készítés története a 6. alkalomon kerül a végére.
- 5. diasor: 5 kis feladat (kulcsszavak, weboldalterv, weboldal, spot, bannerek). A deckvázlat- és decképítő feladat kikerült (a `DECK_OUTLINE` adat a `content.py`-ban maradt, de nincs használatban).
- Oktatói kérés, 10:23: az élő 20 diás változat 12. diája („A tenderdeck: egy dia, egy gondolat”) marad, közvetlenül utána jön „A deck váza: 14 dia”, a többi deckes dia törölve; az AI-próba (rehearsal) sehol nem kell. Az 5. diasor így 17 dia: 1-11. változatlan, 12. „A tenderdeck: egy dia, egy gondolat” (a bevezetője 14 diát mond), 13. „A deck váza: 14 dia”, 14-16. tippek, 17. zárás. A „Próba az AI-jal” feladat és elmélete törölve; a „A tenderdeck” tippdiáról kikerült „A próba a decket javítja” és a „Mérd le az időt”.
- Verziók a 10:23-as változás után: 5. diasor v5.3, 6. diasor v6.3, 2026. december 3.
- Oktatói kérés, 10:30: a kampány célja mindenkinél az új márka bevezetése a piacra, indulás 2027. január 1., hogy a cél és az időzítés tiszta legyen. Bekerült „A deck váza” bevezetőjébe, a 7. (Kampánycél és fő üzenet) és a 9. (A bevezetés menete) sorba (`DECK_OUTLINE_INFO`, `DECK_WHY`). 5. diasor v5.4.
- Oktatói kérés, 10:33: az 5. diasor zárásáról kikerült az „Előtte szerdán, 2026. december 9-én: Nóra: Prezentációkészítés” sor (`build.py` `close_slide`, csak az 5. alkalomnál). A `THEORY[6]` adat változatlan. 5. diasor v5.5.
- Oktatói kérés, 10:38: „A deck váza” alá ajánlás került: minden kapcsolódó anyagot (videó, weboldal, hírlevél, egyéb doksi) linkeljenek be vagy ágyazzanak be a prezibe, lehet HTML-prezi vagy PPT is (`DECK_OUTLINE_INFO['note']`). Hogy elférjen, a dia bevezetője teljes szélességű (`.lead.olead`), a táblázat sorai sűrűbbek; a közös CSS miatt mind a hét fájl újragenerálódott, a többi dia tartalma nem változott. 5. diasor v5.6.
- Oktatói kérés, 10:41: „A deck váza” dia teteje csak ennyi: „A deck összefoglalja, amit az eddigi alkalmakon csináltál. Cél: az új márka bevezetése a piacra. Indulás: 2027. január 1.” 5. diasor v5.7.
- 6. diasor (12 dia): 3 kis feladat: a készítés története; utolsó simítás és export; hangos próba (a szóvivői vázlat legfeljebb 19 dia).
- `DELIV[5]`: „a 14 diás tenderdeck”. A közös CSS bővült (`.olg`, `.olt`), ezért az 1-4. diasor és a kezdőlap fájlja is újragenerálódott, a látható tartalmuk nem változott.

---

## 2026. december 2.: a 4., 5. és 6. alkalom a 3. alkalom mintájára

A változás a generátorban készült (`forras/content.py`, `forras/build.py`), nem kézzel; a hét HTML ebből lett újragenerálva. Az új rész a `content.py` végén van, a „4-6. alkalom” fejléc alatt.

- Oktatói közlés, 2026. december 2.: 2026. december 3-án dupla alkalom (a 4. és az 5. egy napon), 2026. december 10-én a bemutató és a közös átbeszélés. Ezért `SESS` 4. alkalma 2026. november 26. helyett 2026. december 3. A kezdőlapon a 4. és az 5. alkalomnál „dupla alkalom” áll a 8:00-12:00 helyett (a pontos óra nincs megadva), és „Hat csütörtökön át” helyett „Hat alkalmon át”.
- `NYITVA = 5`: a 4. és az 5. alkalom kattintható, a 6. még szürke. A 6. megnyitása: `NYITVA = 6` és egy futtatás.
- 4. diasor (v4.0, 24 dia): címlap; „Hol tartunk?”; „Ma kis lépésekben haladunk”; „Minden kis feladat új chatben indul” (a 2. feladattól a márkaasszisztens-projektben); 6 elméleti dia a LEGO Bank példájával; 10 kis feladat: kampánybrief; márkaasszisztens; tíz big idea; szlogen és teszt a personákon; kreatív koncepció; bevezetési és médiaterv; posztok és hírlevél szövege; weboldal szövegei és spotforgatókönyv; öt kész poszt; HTML hírlevél. Utána a régi 3 tippdia és a zárás („Szünet után folytatjuk, ma: 5. alkalom”).
- 5. diasor (v5.0, 20 dia): címlap; „Hol tartunk?” (szünet előtt, ma); a mai nap; 5 elméleti dia; 8 kis feladat: kulcsszavak; weboldalterv; a weboldal megépítése; animált spot; szlogen a bannereken; a tenderdeck vázlata; a deck megépítése; próba az AI-jal. Utána a régi 3 tippdia és a zárás.
- 6. diasor (v6.0, 12 dia): címlap; „Hol tartunk?”; a mai menet; a készítés története (elmélet); 3 kis feladat: a készítés története; utolsó simítás és export; hangos próba; „A bemutató menete”; „Közös átbeszélés”; a régi 2 tippdia; zárás.
- A LEGO Bank példák forrása az oktató `LEGO_Bank` anyaga (stratégia, arculati könyv, weboldal-brief); ami ezen túlmegy (számok, célcsoport, kampányelemek, posztszöveg), a dián „kitalált” jelölést kapott.
- `GOAL`, `SCOPE` 4-5, `DELIV[5]`, `GOAL[6]` és a `SESS` 4-5. alkalmának `out` sora frissült (1. diasor évadkártyája). A 6. alkalom `out` sora változatlan.
- Generátor: új `sx_recap`, `sx_how`, `sx_info`, `sessionx_slides`; a `SPEC[4-6]` tábla tartalmazza a diák sorrendjét, a csempéket, az összefoglalót és a „hogyan dolgozunk” diát. `sx_agenda` új, elhagyható `rlab` paramétert kapott; `sx_theory` példadoboza elhagyható. A promptdoboz magassága a 4-6. diasorban is `64vh`. `task_index` a 3-6. alkalomnál 3. A `close_slide` a 4. alkalomnál a mai 5. alkalomra mutat.
- A régi `STEPS`, `SUB`, `PROMPTS`, `INLINE` és `TOOLS` a 4-6. alkalomnál nincs használatban; a `TIPS[4-6]` változatlanul megy.
- Verziók: 1. diasor v1.9, 2. diasor v2.8, 3. diasor v3.1 (csak a felső sáv, a közös CSS és a 3. diasor zárásán a dátum változott), 4. diasor v4.0, 5. diasor v5.0, 6. diasor v6.0, kezdőlap v1.7, mind 2026. december 2.
- Oktatói kérés, 2026. december 2. délután: ahol eszközt nevezünk meg, ott a Claude mellett a ChatGPT és a Gemini is szerepeljen. Márkaasszisztens: Claude-projekt, ChatGPT-projekt vagy Gemini Gem. Artifact mellett: ChatGPT-ben vagy Geminiben Canvas. Deck: Claude Slides, Gemini Canvas (Google Slidesba exportálható) vagy PPTX. A promptokban „artifactként vagy Canvasban”. A 3. diasor eszközmegnevezései is így változtak (`content.py` S3 feladatok, `build.py` `s3_recap`). Verziók ezután: 3. diasor v3.2, 4. v4.1, 5. v5.1, 6. v6.1.
- Még nincs átvezetve: a hallgatói feladatleírás (Claude-dokumentum) 4-6. alkalma.

---

## 2026. november 17.: a 3. alkalom a 2. alkalom mintájára

A változás a generátorban készült (`forras/content.py`, `forras/build.py`), nem kézzel; a hét HTML ebből lett újragenerálva.

- `NYITVA = 3`: a kezdőlapon és a felső sávban a 3. alkalom is kattintható. A kezdőlap „A feladat” gombja a 3. diára („Ma kis lépésekben haladunk”) mutat.
- A 3. diasor (v3.0, 24 dia) a 2. alkalom mintájára: címlap; „Hol tartunk?” (mi készült múlt héten, mit hozz, milyen eszközökkel dolgozol; névsor nélkül); „Ma kis lépésekben haladunk”; „Minden kis feladat új chatben indul” (szerep, brief, prompt, vissza a briefbe, és a piros TIPP magyarázata); 7 elméleti dia a LEGO Bank példájával (az oktató `LEGO_Bank` anyagából); 9 kis feladat „Ehhez kell” listával, TIPP gombokkal és rögzített kimeneti formátumú promptokkal; 3 tippdia; zárás.
- Oktatói döntések 2026. november 17.: logófeladat nincs, mert a logó megvan; minden eredménytermék kötelező; a példa a LEGO Bank; az összefoglalón nincs névsor.
- A 9 kis feladat: vizuális irány; színek és betűk; képi világ és alapprompt; három kulcsvizuál; három posztsablon; két banner; óriásplakát-mockup; csomagolás vagy termék; az arculati kézikönyv összerakása.
- Mára elkészül (`DELIV[3]`): arculati kézikönyv PDF, 3 kulcsvizuál, 3 posztsablon, 2 banner, plakát-mockup, csomagolás- vagy terméklátvány. A „Logó SVG” kikerült; a `SESS` 3. alkalmának `out` sora is változott (1. diasor évadkártyája, kezdőlap).
- Oktatói kérés, 2026. november 17. este: minden prompt három részből áll: `SZEREP:` (egy mondat, LLM-persona, kobaltkék kiemeléssel), `BRIEF:` (az addig felépült brief, inputként), `FELADAT:`. Minden kis feladat új chatben indul, a legfrissebb brieffel. A 3. alkalomban a „márkadokumentum” helyett „brief” a neve annak, amibe az eredmények gyűlnek („Eredmény, a briefedbe”). A TIPP-ablakok promptjai is így épülnek (a 2. alkalommal közös kulcsok helyett saját `draftbrief3`, `promise3`). A kiemelést a `build.py` `pfmt()` függvénye csinálja, csak a `SZEREP:`/`ROLE:` kezdetű promptoknál.
- Oktatói kérés, 2026. november 17. este: minden feladatdián piros TIPP (`.ask`) egy kérdéssel, amit a hallgató nyugodtan megkérdezhet a modelltől a feladat szerkezetéről (például „Mit tartalmaz egy arculati kézikönyv…?”), hogy a háttértudása is nőjön. Adat: a `S3_TASKS` `ask` mezője.
- A 3. alkalom első tippdiája „A logó és az új iparág” lett a régi „Logó” tippek helyett.
- Generátor: az `s2_*` függvények általánosítva (`sx_agenda`, `sx_theory`, `sx_task`, és a `SPEC` tábla a `content.py` végén); a 2. diasor kimenete ettől nem változott (md5-tel ellenőrizve). Új: `s3_recap`, `s3_agenda`, `s3_how`, `session3_slides`, `pfmt`; adatok: `S3_THEORY`, `S3_TASKS`, `S3_NEED`, `S3_SLIDES`, `S3_TILES`, `EXAMPLE3`, új `TIP_PROMPTS` kulcsok és `TIP_NOTE`. A 3. diasorban a feladatdiák promptdoboza magasabb (`html[data-deck="3"] .tk .prompt pre{max-height:64vh}`), hogy ne kelljen görgetni.
- A régi `STEPS[3]`, `SUB[3]`, `PROMPTS[3]` és `TOOLS[3]` nincs használatban.
- Verziók: 1. diasor v1.8, 2. diasor v2.7 (csak a felső sáv és a közös CSS változott), 3. diasor v3.0, a 4-6. diasor v1.5, kezdőlap v1.6, mind 2026. november 17.
- Még nincs átvezetve: a hallgatói feladatleírás (Claude-dokumentum) logófeladata.

---

## 2026. november 11., este: promptok rögzített kimeneti formátummal

Oktatói kérés: minden prompt mondja meg, milyen formában kérje vissza az eredményt, hogy a hallgató tovább tudja vinni, és legyen világos, melyik korábbi eredménnyel megy tovább. A 2. diasor (v2.2, 24 dia):

- Az 5. dia („Minden eredmény egy dokumentumba kerül”) oktatói kérésre kikerült (v2.3, 23 dia); a generátorban az `s2_doc()` megvan, de az `S2_SLIDES` nem használja. Helyette minden kis feladatnál „Ehhez kell” lista: minden szükséges előzmény külön sor, saját sárga TIPP gombbal („Ha nincs meg”), ami saját felugró ablakot nyit (`<dialog>`) egy önálló, helyben használható prompttal, ami a hiányzó előzményt most rögtön elkészíti. Visszautalás nincs (oktatói kérés: elvesznének). Adatok: `S2_NEED`, `TIP_PROMPTS` a `content.py` végén. A régi `S2_TIPS` már nincs használatban. 2. diasor v2.5.
- A „Ma kis lépésekben haladunk” dia menete négy lépés: rövid elmélet, kis feladat, márkadokumentum, továbbviszed.
- Minden kis feladat diáján „Ehhez kell:” sor (mit másoljon be) és „Eredmény, a márkadokumentumodba:” sor. Minden prompt a végén rögzített, nagybetűs mezőkből álló blokkot kér vissza („Csak ezt a blokkot add vissza: …”), és a bemásolandó részt szögletes zárójellel jelöli ([2. feladat eredménye]). Az adatok a `content.py` végén: `_FMT`.

---

## 2026. november 11., este: a márka neve és logója marad

Oktatói döntés: a hallgatók a valódi márka nevével és logójával dolgoznak, csak az iparág új („Az IKEA marad IKEA, csak légitársaság lesz”). Ez órai játék, a kész anyagokat nem teszik közzé. A korábbi „saját név és logó, nem almárka” szabály ezzel megszűnt. Generátorban átvezetve:

- 1. diasor (v1.7): a „Mit csinálunk” dia kártyái (Megtartod · Áthelyezed · Elindítod) és alatta az órai játék szabálya; a Követelmények „Védjegyek” kártyája helyett „Órai játék”; a „Mi lenne, ha…” márkaválasztó alatti mondat; egy tipp („Erre épül a márkaplatform, az arculat és a kampány”).
- 2. diasor (v2.1, 23 dia): új 3. dia „Mi a feladat?” (Marad: név, logó, személyiség, értékek, vizuális kódok · Új: iparág, termék vagy szolgáltatás, célcsoport, ár, kampány); a névadás elmélete és a két névadó feladat kikerült, 9 kis feladat maradt; a promptok „[márka] mint [új kategória]” alakúak; a kitalált példa neve Twist helyett Rubik; az első tippdia „Mi marad, mi új”; „Mára elkészül: márkabrief (platform, personák)”. A kezdőlap „A feladat” gombja a 4. diára mutat. Kezdőlap v1.5.
- Még nincs átvezetve: a 3. alkalom logófeladata („3 logóirány… a kiinduló márka logóját ne másold”), a 3-6. alkalom többi szövege és a hallgatói feladatleírás (Claude-dokumentum). Ezeket a következő alkalmak előtt kell igazítani.

---

## 2026. november 11.

A változás a generátorban készült (`forras/content.py`, `forras/build.py`), nem kézzel; a hét HTML ebből lett újragenerálva.

- `NYITVA = 2`: a kezdőlapon és a felső sávban a 2. alkalom is kattintható.
- A 2. alkalom diasora (v2.0, 24 dia) kis feladatokra bontva, mert az 1. alkalmon a hallgatók nem nagyon értették a feladatot (oktatói visszajelzés). Szerkezet: címlap, „A mai nap” (11 kis feladat két blokkban, percekkel, a „Mára elkészül” sorral), utána témánként egy elméleti dia kitalált példával (Rubik-kocka mint cipőmárka, „Twist”), és minden kis feladatnál egy dia: mit csinálsz, eredmény, másolható promptjavaslat. Végén a 3 tippdia és a zárás. A sorrend a feladatleírás sorrendjét követi: név, márkaplatform, personák, opcionális árazás, plusz egy bemelegítés az elején és a márkabrief összerakása a végén.
- Az adatok a `content.py` végén: `S2_TASKS`, `S2_THEORY`, `S2_SLIDES`, `S2_BLOCKS`, `EXAMPLE`. A 2. alkalomnál a régi feladattáblázat és a régi promptdia nem jelenik meg (a `deck_slides` a 2. alkalomnál a `session2_slides()`-t használja).
- Verziók: 1. diasor v1.6, 2. diasor v2.0, a kezdőlap és a 3-6. diasor v1.4, mind 2026. november 11.
- A 2. diasor 2. diája új összefoglaló: mi volt a múlt heti feladat, és ki melyik márkát választotta 2026. november 5-én (`ROSTER`, `NOBRAND` a `content.py` végén). Oktatói döntés: a nevek teljes névvel kerülnek a fájlba és a repóba; Neptun-kód nem kerül bele. A diasor most 25 dia, a kezdőlap „A feladat” gombja a 3. diára („A mai nap”) mutat.
- A 3. dia („A mai nap”) oktatói kérésre nem sorolja fel a kis feladatokat: azt mondja el, hogy a mai témát kis feladatokra szedjük, és ezekből áll össze a márkabrief (név + pozicionálás + ígéret és értékek + személyiség és hangnem + célcsoport és persona + árazás = márkabrief), alatta a menet: rövid elmélet, kis feladat, eredmény.

---

## 2026. november 4.

Érintett fájlok: `ai-a-marketingben/index.html` (v1.2) és a hat diasor, `ai-a-marketingben/ai-marketing-2026-alkalom-1..6.html` (v1.1). Minden szövegnek a magyar és az angol változata is módosult.

### 1. Nincs óráról órára leadás

A hallgatók a félév alatt órán dolgoznak, részfeladatot nem adnak le, a végén mutatják be a decket.

- A feladatdiák alján és a záródiák címében a **„Leadandó:”** helyett **„Mára elkészül:”** áll. Angolul **„Deliverable:”** helyett **„Done by today:”**. Ugyanez a kezdőlap hat alkalom-kártyáján is.
- A záródiákról törölve: „A leadás helyét és határidejét az oktató adja meg.” (angolul „The instructor will tell you where and when to upload.”) — **az 1–5. alkalomból**. A 6. alkalomban szándékosan maradt, mert ott valós a végleges deck és a portfólió átadása.
- A feladattáblázatok „Részfeladat” és „Eredménytermék” oszlopa változatlan.

### 2. Az 1. alkalom Követelmények diája

A „Leadás” kártya helyén:

> **Munka és bemutató** · A félév alatt órán dolgozol, részleadás nincs. Az aláírás feltétele a december 10-i tenderprezentáció és a végleges deck.

Angolul:

> **Work and presentation** · You work in class through the semester; there are no interim submissions. The condition for the course signature is the pitch presentation on 10 December and the final deck.

### 3. Apró szövegjavítások, ahol még leadásra utalt a szöveg

| Hol | Régi | Új |
|---|---|---|
| 1. alkalom, Féléves terv részfeladat | „a deck öt blokkját és a leadandókat” | „a deck öt blokkját és az eredménytermékeket” |
| 1. alkalom, tipp (Egy mappa a félévre) | „ments bele mindent, amit leadsz” | „ments bele mindent, ami elkészül” |
| 1. alkalom, AI-használat kártya | „A leadott anyagban írd oda” | „A kész anyagban írd oda” |
| 3. alkalom, tipp | „A leadáshoz és a deckhez is ezek kellenek.” | „A deckhez ezek kellenek.” |
| 5. alkalom, tipp (Válogass) | „Nem kell minden leadandó a deckbe.” | „Nem kell minden eredménytermék a deckbe.” |

Angol párjaik: „the five blocks of the deck and the deliverables” → „the five blocks of the deck and the outputs”; „save everything you hand in” → „save everything you produce”; „In the material you hand in, note which tool” → „In the finished material, note which tool”; „You need them for submission and for the deck.” → „You need them for the deck.”; „Not every deliverable needs to be in the deck.” → „Not every output needs to be in the deck.”

A magyar „eredménytermék” angol párja mindenütt **output**, ez a feladattáblázat oszlopfejléce is („Sub-task · Output · Where it goes in the deck”). A „deliverable” szó nem szerepel többé a mappában.

### 4. Kezdőlap: egyszerre csak a soron következő alkalom nyitható

Jelenleg csak az 1. alkalom gombjai élnek. A 2–6. alkalom „Prezentáció” és „A feladat” gombja szürke és nem kattintható, és alkalomról alkalomra nyitjuk ki őket.

- A halott gombokon nincs `href` és nincs `data-href`; helyettük `class="off"` (a fő gombon `class="main off"`), `aria-disabled="true"`, a cél pedig `data-off="ai-marketing-2026-alkalom-N.html"` és `data-off-hash="#d2"` attribútumban van eltéve.
- Új CSS-sor közvetlenül a `.links a.main` szabály után:
  `.links a.off,.links a.main.off{background:transparent;border-color:var(--line);color:var(--soft);cursor:default}`
- A nyelvváltó JS csak az `a[data-href]` elemeket írja át, a halott gombokhoz nem nyúl.
- A diasorok fájljai URL-ről továbbra is elérhetők, csak a kezdőlapról nem lehet rájuk kattintani.

### 5. Új főcím

A kezdőlap `<h1>`-e és az 1. diasor „Mit csinálunk” diájának `<h2>`-je:

- magyarul: „Egy ismert márka, egy új kategória” → **„Marketing tender: valós márka egy elképzelt iparágban”**
- angolul: „A well-known brand, a new category” → **„Marketing pitch: a real brand in an imagined industry”** („pitch”, mert a deck neve is „pitch deck”, a 6. alkalom pedig „Pitch presentation”.)

Az 1. diasorban a cím alatti mondat („Például: mi lenne, ha a Coca-Cola autómárka lenne?”) változatlan.

### 6. Felső témasáv: csak a soron következő alkalom él

A diasorok tetején lévő `<nav class="strip">` sávban ugyanaz a logika, mint a kezdőlap gombjainál: most csak az 1. alkalom és a kezdőlap kattintható, a 2–6. alkalom szürke, és alkalomról alkalomra nyitjuk ki őket. Mind a hat diasorban.

- A letiltott sávelemeken nincs `href` és `data-href`; helyettük `class="off"`, `aria-disabled="true"`, a cél `data-off="ai-marketing-2026-alkalom-N.html"`.
- Az aktuális diasor saját eleme marad `class="on" aria-current="page"` és élő, az nem navigációs link.
- Új CSS-sorok közvetlenül a `.strip a.on` szabály után:
  `.strip a.off{opacity:.45;cursor:default}` és `.strip a.off b{color:var(--ink-soft)}`
- Az 1. diasor két `<div class="season">` blokkjában (a „Hat csütörtök, 8:00 és 12:00 között” dia magyar és angol változata) a 2–6. alkalomra mutató linkek **szándékosan élők maradtak**, oda nem nyúltunk.

### 7. A sáv nyitott magassága a tartalomhoz igazodik

A sáv korábban fix 64 pixelre nyílt ki, és a leghosszabb feliratoknál (2., 4., 5. alkalom) ez kevés volt: a `overflow:hidden` miatt a szám és a felirat alja levágódott. Most a magasságot a tartalom adja:

- `.strip{…height:auto;max-height:10px;…;transition:max-height .2s,box-shadow .2s}` — csukva továbbra is 10 pixeles csík
- `.strip:hover,.strip:focus-within{max-height:240px;…}` — nyitva annyi, amennyi a felirat, a 240 pixel csak felső korlát

Így keskenyebb ablakban és nagyobb böngésző-nagyítás mellett sem vág le semmit. Mind a hat diasorban.

### 8. A 8. dia kártyái nem kattinthatók

Az 1. diasor 8. diáján („Hat csütörtök, 8:00 és 12:00 között”) a hat kártya korábban linkelt a diasorokra. Berti kérésére ez megszűnt:

- a kártya `<a class="ep">` helyett `<div class="ep">`, `href` és `data-href` nélkül, a tartalma változatlan
- CSS: `.slide a.ep` → `.slide .ep`, `.slide a.ep.now` → `.slide .ep.now`, a `:hover` emelkedés törölve (ha nem kattintható, ne is viselkedjen úgy). A `.ep .n`, `.ep .d`, `.ep b`, `.ep .o` érintetlen.
- A dia alatti mondatból kimaradt az „Az alkalmakra kattintva megnyílik a saját diasoruk.” / „Click a session to open its own slides.” tagmondat, mert kattinthatatlan kártyák mellett valótlan lenne.
- A `.ep` CSS közös, ezért a 2–6. diasor stíluslapja is ezt kapta. Látható változás nincs bennük (nincs season kártyájuk), ezért a verziójuk nem emelkedett.

### Verziószámok

`ai-marketing-2026-alkalom-1.html` **v1.4**, `index.html` és a 2–6. diasor **v1.3** · 2026. november 4. (angolul 4 November 2026). A fájlonkénti eltérést a `content.py` `VER_KIVETEL` táblája kezeli.

---

## Korábbi kézi módosítás, ami szintén érvényben van

A kezdőlap alcíme a főcím alatt kézzel került be, nem a chatből: **„Mi lenne, ha a Coca-Cola autómárka lenne.”** Ez maradjon a helyén, és ne kerüljön feljebb, a belépő doboz „Belépés” címe alá semmiképp.
