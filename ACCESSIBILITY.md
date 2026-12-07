# Zpráva o přístupnosti

Jednostránkový statický web (HTML + CSS) – osobní stránka
Kateřina Kuberová.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 / 100 | 100 / 100 |
| WAVE (Errors a Contrast Errors) | 0 errors, 1 contrast error | 0 errors, 0 contrast errors |
| Test klávesnicí | Vše dosažitelné Tabem, skip link je první, žádná past, fokus vždy viditelný | Vše dosažitelné Tabem, skip link je první, žádná past, fokus vždy viditelný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Indikátor fokusu `#0056b3` měl v tmavém režimu na pozadí `#121212` kontrast jen 2,66 : 1, tedy pod hranicí 3 : 1 | Ruční kontrola CSS a výpočet kontrastu, potvrzeno WAVE (1 contrast error) | `6a890b4` – barva obrysu přesunuta do proměnné `--focus-color`, v tmavém režimu `#66b2ff` (8,36 : 1) | 1.4.11 |
| Lepivá hlavička (118 px) překrývala nadpis cílové sekce – po skoku na `#dovednosti` skončil nadpis na 16 px od horního okraje, tedy 102 px pod hlavičkou a nebyl vidět | Ruční test klávesnicí a měření polohy prvku po aktivaci odkazu v navigaci | `1c42486` – `scroll-padding-top: 8rem` v media query pro šířku od 60 em; nadpis nyní končí 128 px od okraje, tj. 10 px pod hlavičkou | 2.4.11 |
| Anglický název projektu „Find differences in the lab!“ nebyl označen jazykem, čtečka ho vyslovovala českou výslovností | Ruční kontrola HTML (`lang` u částí stránky) | `23be010` – doplněno `lang="en"` na nadpis projektu | 3.1.2 |
| Při zvětšení textu na 200 % se navigace v hlavičce nevešla do řádku a vzniklo vodorovné posouvání (přetečení o 68 px při šířce 1024 px) | Ruční test zvětšení textu na 200 % při šířce 1024 a 1280 px | `bc6cd67` – hlavička i seznam odkazů mají `flex-wrap: wrap`, přetečení zmizelo (naměřeno 0 px) | 1.4.4 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí `#121212`, světlý text `#e0e0e0`, světle modré odkazy i tlačítka `#66b2ff`, poloprůhledné karty `rgba(30, 30, 30, 0.88)`; nejnižší kontrast textu 8,37 : 1 | Ano |
| prefers-contrast: more | Bílé pozadí, černý text, odkazy `#0000cc` podtržené a tučné, rámečky karet a tabulky 2 px černé, tlačítko černé s bílým textem; kontrast textu 21 : 1 | Ano |
| prefers-reduced-motion: reduce | Vypnutá animace karet, všechny přechody i plynulé rolování; karty se při najetí myší neposouvají a nemají stín | Ano |
| prefers-reduced-transparency: reduce | Karty i hlavička mají plnou barvu (`#ffffff`, v tmavém režimu `#121212`) a `backdrop-filter` je vypnutý, za textem není rozostřený obsah | Ano |
| forced-colors: active | Systémové barvy (`Canvas`, `CanvasText`, `LinkText`, `ButtonFace`, `ButtonText`, `Highlight`), rámečky karet 2 px, zřetelný fokus v barvě `Highlight`, tlačítko s podtržením | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všech šest obrázků projektů má výstižný `alt` popisující obsah snímku; dekorativní obrázky se na stránce nevyskytují. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video s mluveným obsahem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje žádný živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické prvky `header`, `nav`, `main`, `footer`; jedna `h1`, sekce mají `h2`, projekty `h3`; tabulka má `caption` a buňky `scope="col"`/`scope="row"`; navigace je seznam odkazů; sekce jsou svázané s nadpisem přes `aria-labelledby`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v DOM odpovídá vizuálnímu pořadí (skip link → hlavička → O mně → Projekty → Dovednosti → Kontakt); mřížka projektů jen mění rozmístění karet, ne jejich pořadí. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádná instrukce se neodkazuje na tvar, polohu, velikost ani barvu; odkazy mají popisný text („Přejít na obsah“, „Napsat e-mail“). |
| 1.3.4 | Orientation | AA | Splněno | Zobrazení není uzamčeno na jednu orientaci; rozvržení se řídí šířkou okna a funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje žádná formulářová pole, kontakt je odkaz `mailto:`. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy v textu zůstávají podtržené (podtržení se neodebírá), tlačítko „Napsat e-mail“ je odlišeno tvarem a rámečkem, stav není sdělen pouze barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává žádné audio. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Naměřeno: nejnižší kontrast textu 8,37 : 1 v tmavém režimu; ve světlém režimu text 16,5 : 1, odkazy 5,25 : 1, tlačítko 7 : 1, buňky tabulky 14,7 : 1 – vše nad 4,5 : 1. |
| 1.4.4 | Resize Text | AA | Splněno | Všechny velikosti jsou v `rem` a řádkování bez jednotky, žádné pevné výšky; ověřeno při 200 % velikosti textu na šířce 1024 a 1280 px – žádné přetečení ani oříznutí, hlavička se zalomí. |
| 1.4.5 | Images of Text | AA | Nevztahuje se | Obrázky jsou snímky herního a programového rozhraní jako ukázky projektů; text v nich není potřeba ke čtení stránky a jeho obsah shrnuje `alt` i okolní odstavec. |
| 1.4.10 | Reflow | AA | Splněno | Ověřeno při šířce 320, 400 a 640 px: `scrollWidth` se rovná `clientWidth`, nevzniká vodorovný posuvník, tabulka i mřížka se přizpůsobí. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Obrys fokusu má kontrast 6,7 : 1 ve světlém a 8,36 : 1 v tmavém režimu (původně 2,66 : 1 – opraveno), rámeček tlačítka 7 : 1; v režimu vynucených barev přebírá ohraničení systémové `ButtonText`/`CanvasText`. Rámečky karet a tabulky jsou dekorativní, k rozlišení prvků je nepotřebuji. |
| 1.4.12 | Text Spacing | AA | Splněno | Žádná pevná výška ani `overflow: hidden` u textu, řádkování 1,6; ověřeno s vynuceným řádkováním 1,5, mezerami mezi písmeny 0,12 em a slovy 0,16 em – obsah se neořízne (`scrollWidth` = `clientWidth`) a žádný prvek neskrývá text. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí myší nebo fokusu se nezobrazuje žádný další obsah, pouze dekorativní stín a posun karty. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny funkce jsou dostupné klávesnicí: skip link, čtyři odkazy v navigaci, e-mailový odkaz i tlačítko „Napsat e-mail“; ověřeno Tabem a Enterem. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Na stránce nejsou dialogy ani vlastní ovládání; fokus projde všechny odkazy a vrátí se na začátek, nikde neuvízne. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá žádné klávesové zkratky ani JavaScript. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Žádný obsah není omezen časem. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Jediná animace (vstup karet, 0,45 s) je jednorázová, kratší než 5 s, neopakuje se a při `prefers-reduced-motion: reduce` se vypne. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Stránka neobsahuje blikající ani stroboskopický obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | První prvek v pořadí Tabu je skip link „Přejít na obsah“ na `#obsah`, při fokusu se zobrazí. |
| 2.4.2 | Page Titled | A | Splněno | `<title>Kateřina Kuberová – osobní stránka</title>` vystihuje obsah stránky. |
| 2.4.3 | Focus Order | A | Splněno | Ověřené pořadí: skip link → navigace (O mně, Projekty, Dovednosti, Kontakt) → e-mail → tlačítko; odpovídá pořadí v DOM i vizuálnímu rozvržení. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů jsou popisné („O mně“, „Projekty“, e-mailová adresa, „Napsat e-mail“), nikde není „zde“ ani „více“. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web tvoří jediná stránka, orientace je řešena navigací a skip linkem; kritérium předpokládá sadu více stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Jedna `h1` s názvem, `h2` pro sekce, `h3` pro názvy projektů, popisek tabulky i navigace (`aria-label="Hlavní navigace"`) jsou výstižné. |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` kreslí obrys 0,25 rem s odstupem 0,2 rem; kontrast obrysu je 6,7 : 1 ve světlém a 8,36 : 1 v tmavém režimu. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Lepivá hlavička dříve překrývala nadpis cílové sekce (102 px pod ní); doplněno `scroll-padding-top: 8rem`, naměřeno 10 px světlé mezery mezi hlavičkou a nadpisem. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje žádné vícenásobné ani tažené gesto. |
| 2.5.2 | Pointer Cancellation | A | Nevztahuje se | Interakci zajišťují pouze nativní odkazy, které se aktivují při uvolnění tlačítka. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich přístupnému jménu, žádné `aria-label` ho nepřepisuje. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nereaguje na pohyb ani naklopení zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádné přetahování ani posouvání prvků. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci měří 48–81 × 21 px; výška pod 24 px je krytá výjimkou pro rozestupy (svisle 25,6 px mezi řádky, vodorovně 16 px, vzdálenosti středů přes 40 px) a e-mailový odkaz je vložený v textu (výjimka Inline). |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">` a celý obsah je v češtině. |
| 3.1.2 | Language of Parts | AA | Splněno | Anglický nadpis „Find differences in the lab!“ má `lang="en"` (opraveno), ostatní cizí výrazy jsou vlastní jména technologií (Java, Unity, Blender). |
| 3.2.1 | On Focus | A | Nevztahuje se | Fokus žádnou změnu nespouští – nerozbaluje se menu ani se neodesílá formulář. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje vstupní pole ani přepínače. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Navigace je na stránce jen jedna, ve stejném pořadí a se stejnými názvy sekcí, na které odkazuje. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky mají stejné označení – oba odkazy na e-mail vedou na stejnou adresu a jsou pojmenované shodně. |
| 3.2.6 | Consistent Help (nové) | A | Splněno | Jediným mechanismem pomoci je kontaktní e-mail, který je na stálém místě v sekci „Kontakt“ a na jednosloupcové stránce se jeho umístění nemění. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formuláře, chyby vstupu nevznikají. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Nejsou zde žádná pole vyžadující popisek ani instrukci. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Bez formulářů nevzniká chybová zpráva. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí transakce ani neukládá či nemaže data uživatele. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícestupňový proces ani opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na stránce není žádné přihlašování ani ověřování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity jsou pouze nativní prvky (`a`, `nav`, `main`, `table`, `img`), které nejsou jméno i roli samy; žádné vlastní ARIA widgety ani JavaScript. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka je statická, nezobrazuje žádné dynamické stavové zprávy. |
