# Osobní stránka – Kateřina Kuberová

Statická osobní stránka vytvořená v rámci zadání „Přístupnost – Osobní stránka“.
Obsahuje informace o mně, přehled projektů, tabulku dovedností a kontakt.

Nasazená stránka: https://kuberovakata.github.io/osobni-stranka/

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| Šířka okna (`feature/sirka`) | Mobile-first rozvržení se zlomy 40 em, 60 em a 80 em přeskládá projekty do mřížky, zalamuje navigaci, zvětšuje maximální šířku a díky pevné tabulce a zalamování textu nevytváří vodorovný posuvník. |
| Tmavý režim (`feature/tmavy-rezim`) | `prefers-color-scheme: dark` přepne barevné proměnné na tmavé pozadí a světlý text a `color-scheme: light dark` v CSS i v `<meta name="color-scheme">` zajistí tmavé posuvníky při zachování dostatečného kontrastu. |
| Vyšší kontrast (`feature/vyssi-kontrast`) | `prefers-contrast: more` nastaví černý text na bílém pozadí, výraznější rámečky, podtržené odkazy a odstraní obrázky na pozadí, čímž dosáhne kontrastu AAA. |
| Omezený pohyb (`feature/omezeny-pohyb`) | `prefers-reduced-motion: reduce` vypne animaci karet, přechody i plynulé rolování, takže žádná informace není závislá na pohybu. |
| Snížená průhlednost (`feature/pruhlednost`) | `prefers-reduced-transparency: reduce` nahradí poloprůhledné pozadí karet a hlavičky plnou barvou a vypne `backdrop-filter`, aby za textem nebyl rozostřený obsah. |
| Vynucené barvy (`feature/vynucene-barvy`) | `forced-colors: active` používá systémové barvy, viditelné rámečky karet a tlačítka a zřetelný fokus i ve vysokém kontrastu Windows. |
| Kombinace: tmavý režim + vyšší kontrast | Spojená podmínka `(prefers-color-scheme: dark) and (prefers-contrast: more)` nastaví černé pozadí, bílý text a žluté odkazy i tlačítko, takže vysoký kontrast zůstane čitelný i v tmavém režimu. |

## Struktura

- `index.html` – sémantická kostra stránky
- `css/style.css` – vzhled a media rules
- `img/` – obrázky projektů
- `ACCESSIBILITY.md` – zpráva o přístupnosti
