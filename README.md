# Az elveszett gyűrű — SÓ-001

Interaktív, önálló HTML nyomozós oktatójáték az Árpád-házi királylányokról (Piroska, Erzsébet, Jolán, Margit és Kinga), a 1001 Történet „Nyomozói Akták" sorozatának tagja.

## Fájl
- **`az_elveszett_gyuru.html`** — a teljes alkalmazás, egyetlen önálló fájlban (nincs szükség szerverre, telepítésre vagy internetkapcsolatra a futtatáshoz).

## Megnyitás
Elég duplán kattintani a fájlra, bármely böngészőben megnyílik. Feltölthető változtatás nélkül GitHub Pages-re, a base44-re, Google Drive-ra (megosztott linkkel), vagy bármilyen egyszerű webtárhelyre is.

## A játék felépítése (7 fül)
1. **A bánya** — motiváló kerettörténet (a wieliczkai gyűrű legendája)
2. **Útmutató** — cél, lépések, csapatszerepek 2–3 fős csoportmunkához
3. **Nyomok** — 24 logikai nyom, kipipálható lista
4. **Nyomozati tábla** — a valódi logikai rács: 5 hercegnő × 4 kategória (szülők, házastárs, híres tett, híres gyermek), soronként összekevert legördülő opciókkal — csak a nyomokból következtethető ki, nem "ránézésre"
5. **A gyűrű története** — csak a tábla helyes kitöltése után nyílik meg; itt derül ki, ki volt a hercegnő (Kinga) és „a másik kettő" (IV. Béla és Laszkarisz Mária)
6. **Beküldés** — reflexiós kérdések, majd e-mailes beküldés (mailto) a tanár címére
7. **Kreatív feladat** — három választható feladat (képregény / gesta-legendatöredék / illusztráció), leírás beküldésével

## Pontozás
- Indulás: 100 pont
- Első ellenőrzés ingyenes, minden további −15 pont
- Minden érdemi segítségkérés (nyom felfedése) −10 pont
- Minimum pontszám: 10

## Beküldési cím
A „Beküldés" és a „Kreatív feladat" fülön a mailto-link a **szabotanarno@gmail.com** címre nyitja meg a levelezőt, előre kitöltött tárggyal és a diákok válaszaival.

## Tanári megjegyzés — megoldókulcs
A helyes megoldás:

| Hercegnő | Szülei | Házastársa | Híres tette | Híres gyermeke |
|---|---|---|---|---|
| Piroska | Szent László és Adelhaid | Ióannész Komnénosz, bizánci császár | Kolostort és 50 ágyas kórházat alapított | Mánuel Komnénosz, bizánci császár |
| Erzsébet | II. András és Merániai Gertrúd | IV. (Kegyes) Lajos, türingiai tartománygróf | Ferences harmadrendi szegénygondozás | II. Hermann, türingiai őrgróf |
| Jolán | II. András és Courtenay Jolán | I. (Hódító) Jakab, Aragónia királya | Versenyfutás egy közrendű lánnyal | Aragóniai Izabella, francia királyné |
| Margit | IV. Béla és Laszkarisz Mária | — szerzetesnő lett | Visszautasította a cseh és lengyel házassági ajánlatot | — nem volt gyermeke |
| **Kinga** | **IV. Béla és Laszkarisz Mária** | V. (Szemérmes) Boleszláv, krakkói fejedelem | A wieliczkai sóbánya létrehozása | — nem volt gyermeke |

A rejtély végső megoldása: a gyűrű gazdája **Kinga**, „a másik kettő" pedig **IV. Béla** (az ajándékozó király) és **Laszkarisz Mária** (a gyűrűre ráismerő királyné).

## Technikai megjegyzések
- A jelenlegi verzió **nem** menti el a haladást (nincs localStorage) — ha a diák frissíti az oldalt vagy bezárja a böngészőt, elölről kezdi a táblát. Szólj, ha szeretnéd, hogy ezt pótoljam.
- Mobilon és tableten is használható, nincs drag-and-drop elem.
- A fájl nevében és a böngészőlap címében szándékosan nem szerepel „Kinga", nehogy elárulja a megoldást a nyomozás előtt.
