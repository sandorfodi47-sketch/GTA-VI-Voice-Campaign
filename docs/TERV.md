# GTA VI – Every Player Deserves a Voice — Terv (v0.2, 2026.12.09.)

> v0.2: Sanyi és Péntek beszélgetése alapján: e-mailes regisztráció (1 e-mail = 1 szavazat), 10 nyelv az első körben, egyoldalas „A4-es lap” elrendezés, a térkép a fő elem, nyelvválasztós üdvözlőképernyő, megosztás gombok.

Rajongói, nemzetközi kampányoldal. Azt gyűjti, hogy a játékosok milyen nyelvű szinkront szeretnének a GTA VI-hoz.
Fejlesztés: **Codex** a fő fejlesztő, **Claude** az átnéző és a tervező. A végső döntés Sanyié.

## 0. Alapszabályok

- **Rajongói jelleg.** Minden oldal alján és a nyitóoldalon ez áll: „Rajongói kezdeményezés. Nem áll kapcsolatban a Rockstar Games-szel vagy a Take-Two Interactive-val. A Grand Theft Auto és a GTA a Take-Two Interactive védjegye.”
- **Rockstar-anyag nincs.** Nincs logó, nincs Pricedown-betű, nincs hivatalos borítókép vagy képernyőkép, és a pink-lila „Vice City naplemente” színvilágot sem használjuk. Saját arculatot kap: sötétkék alap, türkiz és sárga kiemelés, saját „beszédbuborék + földgömb” jel. A „GTA VI” név csak a szövegben szerepel, annak megnevezésére, amiről a kampány szól.
- **Ingyenes működés.** GitHub Pages (statikus React) + Supabase Free + OpenFreeMap/OSM csempék + Cloudflare Turnstile (ingyenes robotszűrő). Fizetős szolgáltatás csak Sanyi jóváhagyásával jöhet.
- **Hitelesség (Sanyi kérése).** A szavazás regisztrációhoz kötött: e-mail-cím + egyszer használatos, 6 jegyű kód. Jelszó, telefonszám és okmány nem kell. Egy megerősített e-mail-cím egy szavazatot ér; a szavazat később módosítható. A kampány hitelessége miatt ez a Rockstarnak szóló levélben is szerepel.
- **Adatvédelem (GDPR).** Az e-mail-címet csak a hitelesítéshez tároljuk (Supabase Auth), nyilvánosan soha nem jelenik meg, és nem küldünk rá hírlevelet. Pontos cím nincs; az ország kötelező, a város opcionális és listából választható, a térkép a város központját mutatja. Egy városnál csak akkor jelenik meg szám, ha legalább 5 szavazat érkezett onnan (az országos szám mindig látszik). A fiók és a szavazat egy gombbal törölhető.

## 1. Technológia

| Réteg | Választás |
|---|---|
| Keret | Vite + React 18 + TypeScript |
| Útvonalak | React Router |
| Többnyelvűség | react-i18next, JSON-fordításfájlok (`/public/locales/<nyelv>.json`) |
| Térkép | Leaflet. **Sanyi döntése (12.09.):** rögzített világtérkép: nem húzható, nem nagyítható, mindig a teljes világ látszik a keretben (gépen 2-es, telefonon 1-es szint). Szürkére sötétített alap. A buborékok országonként jelennek meg; a városi számok a buborékra kattintva, a felugró ablakban látszanak. A makett OSM-csempéket használ; élesben az OSM szabályzata miatt az OpenFreeMap kell (ingyenes, kulcs nélküli), ugyanilyen kinézettel. |
| Grafikonok | Recharts |
| Zászlók | flag-icons (SVG); a Windows nem rajzolja ki a zászló-emojikat |
| Háttér | Supabase (Postgres + RLS + e-mailes OTP-bejelentkezés + Edge Function) |
| E-mail küldés | Saját SMTP kell: a Supabase beépített levelezője óránként csak néhány levelet enged. Ingyenes indulás: **Brevo** (300 levél/nap) vagy **Resend** (100/nap, 3000/hó). Ha a kampány berobban, ez lesz az első szűk keresztmetszet; a nagyobb csomag fizetős, és csak Sanyi jóváhagyásával vezethető be. |
| Robotszűrés | Cloudflare Turnstile (Edge Functionben ellenőrizve) |
| Közzététel | GitHub Pages, GitHub Actions build |
| Teszt | Vitest + Playwright (a kérdőív teljes útja) |

## 2. Mappaszerkezet

```
GTA-VI-Voice-Campaign/
├─ docs/                    TERV.md, döntések, adatvédelmi szöveg
├─ makett/                  jóváhagyásra szánt HTML-makett (nem a végleges kód)
├─ public/
│  ├─ locales/              en.json, hu.json, de.json, es.json, pt-BR.json, fr.json, …
│  └─ favicon.svg
├─ src/
│  ├─ app/                  App.tsx, router, layout (fejléc, lábléc + rajongói nyilatkozat)
│  ├─ pages/                Home, Vote, MapPage, Stats, Letter, About, Privacy
│  ├─ components/           LanguageSwitcher, StatCard, ProgressSteps, CitySearch, …
│  ├─ features/
│  │  ├─ vote/              kérdőív lépései, validálás (zod), beküldés
│  │  ├─ map/               Leaflet-réteg, városbuborékok, szűrők
│  │  ├─ stats/             grafikonok, összesítő lekérdezések
│  │  └─ letter/            nyílt levél, aláírás
│  ├─ lib/                  supabase.ts, i18n.ts, turnstile.ts, formatters
│  ├─ styles/               tokens.css (színek, betűk, térközök), global.css
│  └─ types/                db.ts (supabase gen types)
├─ supabase/
│  ├─ migrations/           0001_schema.sql, 0002_rls.sql, 0003_views.sql, 0004_seed_languages.sql
│  ├─ seed/                 cities.csv (GeoNames cities15000, CC-BY), betöltő script
│  └─ functions/submit-vote/  Edge Function: Turnstile + beszúrás/frissítés
├─ tests/                   vitest + playwright
├─ .github/workflows/       deploy.yml (GitHub Pages)
└─ README.md
```

## 3. Supabase-séma (vázlat)

```sql
-- Nyelvek (szinkron- és beszélt nyelvek közös listája)
create table languages (
  code        text primary key,          -- 'hu', 'de', 'pt-BR'
  name_en     text not null,
  name_native text not null
);

-- Országok és városok (GeoNames, legalább 15 000 lakos)
create table countries (
  code    char(2) primary key,           -- ISO 3166-1
  name_en text not null
);
create table cities (
  id           bigint primary key,       -- GeoNames id
  country_code char(2) not null references countries,
  name         text not null,
  ascii_name   text not null,
  lat          double precision not null,
  lng          double precision not null,
  population   int
);
create index on cities (country_code, ascii_name text_pattern_ops);

-- Megerősített e-mailek normalizált alakja (csak a szerver látja, RLS: senki nem olvashatja)
create table voters (
  user_id    uuid primary key references auth.users on delete cascade,
  email_norm text not null unique,       -- kisbetűs, Gmail-pontok és +címke nélkül
  created_at timestamptz default now()
);

-- Egy kitöltés megerősített e-mailenként; módosítható
create table responses (
  user_id          uuid primary key references auth.users on delete cascade,
  country_code     char(2) not null references countries,
  city_id          bigint references cities,
  spoken_languages text[] not null check (cardinality(spoken_languages) between 1 and 5),
  wanted_dub       text not null references languages,  -- elsődleges kívánt szinkronnyelv
  also_ok_dub      text[] default '{}',                  -- elfogadható második nyelvek
  subtitles_enough boolean,                              -- „Nekem a felirat is elég”
  platform         text check (platform in ('ps5','xbox','pc','undecided')),
  created_at       timestamptz default now(),
  updated_at       timestamptz default now()
);

-- Nyílt levél aláírói
create table letter_signatures (
  user_id      uuid primary key references auth.users on delete cascade,
  display_name text check (char_length(display_name) <= 40),  -- opcionális, nyilvános
  country_code char(2) references countries,
  show_name    boolean default false,
  created_at   timestamptz default now()
);
```

**RLS:** a `responses` és `letter_signatures` táblákban mindenki csak a saját sorát olvashatja, írhatja és módosíthatja (`auth.uid() = user_id`). Nyers sort senki más nem lát. A `voters` táblát csak az Edge Function (service role) írja és olvassa. A `languages`, `countries` és `cities` táblák nyilvánosan olvashatók.

**Nyilvános összesítők** (csak olvasható nézetek vagy 1 percenként frissített materialized view-k, pg_cronnal):
- `stats_totals`: összes szavazat, országok száma, városok száma, levél-aláírók száma
- `stats_by_language`: kívánt szinkronnyelv → darab, százalék
- `stats_by_country`: ország × kívánt nyelv → darab
- `stats_by_city`: város (lat, lng) × legnépszerűbb nyelv → darab, **csak ha a darab ≥ 5**
- `stats_daily`: napi új szavazatok (idővonal)

**Élő frissítés:** az oldal 30 másodpercenként lekéri az összesítőket. A Realtime a nyers táblán adatot szivárogtatna, ezért nem azt használjuk.

**Visszaélés ellen:** e-mailes OTP-bejelentkezés, egy szavazat megerősített fiókonként (a sor módosítható). Az e-mail-címet normalizáljuk (kisbetű, Gmailnél a pontok és a „+címke” levágása), és egy `email_norm` egyedi index védi az ismételt regisztrációt. Az eldobható e-mail-szolgáltatók listája tiltva van. A kódkérés és a beküldés Edge Functionön megy át, Turnstile-ellenőrzéssel és IP-hash alapú óránkénti korláttal; magát az IP-t nem tároljuk.

## 4. Oldalak és elrendezés

Sanyi kérése: **egyetlen, letisztult, „A4-es lap” szerű oldal**, és a térkép a fő elem. Ezért nem külön menüpontos oldalakat építünk, hanem egy hosszú, görgethető lapot, horgonyokkal.

1. **Üdvözlőképernyő (Sanyi döntése):** csak a jel, a cím és mind a 38 zászló egy rácsban (nincs „További nyelvek” gomb), szöveg nélkül. Zászlóra kattintva alulról felcsúszik egy lap, mintha papírt hajtanánk fel, rajta röviden (Sanyi: ne terheljük túl az embereket) a szlogen, a kérdés, egy mondat a célról, a záró mondat és a rajongói nyilatkozat az adott nyelven. A „←” gombbal vissza lehet lépni a zászlókhoz. Az „Elolvastam, tovább →” gomb mindig a lap alján, a szöveg végén van (ha nem fér ki, a lapot görgetni kell), és a főoldalra visz.
2. **Fejléc + menü (HUD), mindig fent marad:** a kampány neve, a támogatók élő száma, nyelvválasztó, „Szavazok” gomb; alatta menü: Nyílt levél · Térkép · Statisztika · Szavazás · Megosztás (a Nyílt levél az első lap, Sanyi kérése). Lapozós (Sanyi döntése): egyszerre egy lap látszik, a menü vált köztük Kártyapakli (Stack) effekttel: az új lap rácsúszik, a régi hátracsúszik és elhalványul (Sanyi választása); alul nincs lapozó (Sanyi kérése), csak a fenti menü; telefonon oldalra húzással is lapozható. Telefonon ☰ gomb nyitja a menüt.
3. **Világtérkép (fő elem):** rögzített, nem húzható és nem nagyítható. Országonkénti buborékok látszanak rajta számmal; kattintásra a felugró ablak megmutatja a városokat is („Barcelona 1 500”, „Madrid 2 500”). Szín = vezető kívánt nyelv; kattintásra nyelvi bontás jelenik meg. Nyelvszűrő is van.
4. **Élő statisztika sáv:** összes támogató, országok száma, nyelvi rangsor, napi növekedés. 30 másodpercenként frissül.
5. **Kérdőív:** 1) e-mail + 6 jegyű kód (regisztráció) 2) ország (kötelező) + város (opcionális) 3) beszélt nyelv(ek) 4) kívánt szinkronnyelv → köszönőképernyő megosztás gombokkal.
6. **Nyílt levél a Rockstar Gamesnek:** rövid kivonat, az egész lenyitható, a támogatók száma automatikusan belekerül.
7. **Megosztás:** telefonon „Megosztás…” gomb (a telefon saját megosztója), továbbá Facebook, Messenger, Instagram, TikTok, X, Threads, Reddit, Discord, WhatsApp, Telegram, Viber, VK, e-mail és link másolása. Instagramnál, TikToknál és Discordnál nincs webes megosztó link, ott a gomb kimásolja a szöveget és a linket. Előre megírt szöveg a választott nyelven.
8. **Lábléc:** rajongói nyilatkozat, Adatvédelem (`/privacy`), Fiókom és szavazatom törlése, Rólunk (`/about`).

**Nyelvek (Sanyi kérése: a fontosabb nyelvek, nem a világ összes nyelve; a kínai egyetlen „kínai”), 38:** angol, spanyol, brazil portugál, német, francia, olasz, lengyel, török, orosz, magyar (ez a 10 elöl, zászlóval) + kínai, japán, koreai, arab, hindi, indonéz, vietnámi, thai, filippínó, perzsa, héber, holland, svéd, norvég, dán, finn, cseh, szlovák, szlovén, román, ukrán, horvát, szerb, bolgár, görög, litván, lett, észt (a „További nyelvek” gomb alatt). Mind választható felületi nyelvnek, beszélt nyelvnek és kívánt szinkronnyelvnek. Az üdvözlőlap mind a 38 nyelven kész (a makettben; az arab, a perzsa és a héber jobbról balra). Az első 10 nyelvet ellenőrizzük; a többi gépi fordítás, ezeket anyanyelvi önkéntesek javíthatják élesítés előtt. A főoldal többi szövegét (menü, szavazás) M1-ben fordítjuk.

## 5. Mérföldkövek

| # | Mérföldkő | Felelős | Kész, ha… |
|---|---|---|---|
| M0 | Terv + makett jóváhagyása | Claude → Sanyi | Sanyi rábólint a kinézetre és a funkciókra |
| M1 | Projektváz | Codex | Vite+React+TS, i18n (EN+HU), design tokenek, üdvözlőképernyő nyelvválasztóval, egyoldalas váz nyilatkozattal; GitHub Pages-en él |
| M2 | Regisztráció + kérdőív | Claude (séma, RLS), Codex (UI, Edge Function, SMTP) | E-mail-kóddal belépés, egy e-mail egy szavazat, módosítás és törlés működik; RLS-teszt átmegy |
| M3 | Térkép + statisztikák | Codex | Leaflet-térkép csoportosítással, ≥5-ös küszöbbel; grafikonok élő adatból |
| M4 | Nyílt levél | Codex (oldal), Péntek (levélszöveg), Claude (lektor) | Aláírás működik, a levél EN+HU nyelven kész |
| M5 | Indulás | mindenki | Mind a 10 nyelv fordítása, megosztás gombok, adatvédelmi oldal, Turnstile, mobilteszt, Claude átnézése, nyilvános link |

Átnézés: Codex minden mérföldkő végén leadja a munkát (commit + rövid leírás a Studióban). Claude átnézi (kód, RLS, adatvédelem, rajongói nyilatkozat, mobilnézet), és vagy jóváhagyja, vagy visszaadja javításra.

## 6. Nyitott kérdések Sanyinak

1. Domain: elég az ingyenes `*.github.io` cím, vagy legyen saját domain (ez évi kb. 4–5 ezer Ft, fizetős)?
2. Kié legyen a GitHub-repó: a `sandorfodi47-sketch` fiókban, mint a Számfestő?
3. A nyílt levél szövegét Péntek írja meg, vagy Sanyi diktálja?
4. Kell-e e-mailes értesítő („szólunk, ha a levelet elküldtük”)? Ehhez külön adatvédelmi hozzájárulás kell, ezért később ajánlott bevezetni.
5. Levélküldő: maradhat az ingyenes Brevo (300 regisztrációs levél/nap)? Ha a kampány nagyot megy, fizetős csomag kell, erről akkor döntünk.


## Nyílt levél – ellenőrzött tények (2026-12-09)
- A GTA VI 2026. november 19-én megjelent (két halasztás után: 2025 ősz → 2026. május 26. → 2026. november 19.). A Take-Two szerint az első nap 3,79 milliárd dollár volt az eladás.
- Hang: csak angol. Felirat és menü kb. 13 nyelven (angol, francia, olasz, német, spanyol – Spanyolország és Latin-Amerika, lengyel, orosz, koreai, japán, egyszerűsített és hagyományos kínai, portugál). A pontos listát (például a portugál változatot) a hivatalos áruházi oldalon kell még ellenőrizni.
- A GTA V és a Red Dead Redemption 2 is csak angol hanggal jelent meg, 13 feliratnyelvvel (Rockstar Support).
- A levél nem állít konkrét eladási számot, és nem nevez meg más játékot. Ha új nyelvi frissítés jelenik meg, a levelet frissíteni kell.
