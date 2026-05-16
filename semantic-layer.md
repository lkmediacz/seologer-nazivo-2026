# Sémantická vrstva — Sitebulb crawl

Autoritativní popis dat z exportů Sitebulbu. Claude Code tenhle soubor čte při sestavování SQL dotazů. Pokud přidáš tabulku nebo sloupec, doplň ho i sem.

## Zdroj dat

CSV exporty ze [Sitebulbu](https://sitebulb.com/). Sitebulb exporty defaultně pojmenovává `<host>_<report>.csv` (např. `www_example_com_internal.csv`). Soubory leží v **nadřazené složce** vůči tomuto repu (`../`) — kvůli velikosti (řádově stovky MB pro link grafy) se nekopírují dovnitř.

| Report | Obsah | Typická velikost |
|---|---|---|
| `*_internal.csv` | Interní URL (HTML stránky) s SEO metadaty | jednotky MB |
| `*_allexternalurls.csv` | Externí URL nalezené při crawlu | stovky KB |
| `*_internal_links.csv` | Graf interních odkazů (linking → destination) | stovky MB |
| `*_external_links.csv` | Graf odkazů ven (z interní stránky na externí URL) | stovky MB |

> **Pozor na zvláštnost Sitebulbu:** `*_internal.csv` má **hlavičku oddělenou středníkem**, ale **data oddělená čárkou** (bez quotingu). Ostatní tři soubory jsou konzistentně středníkem oddělené s uvozovkami. Importní příkazy níže to řeší.

## Import do DuckDB

Konkrétní cesty si dosaď podle hostu, jehož CSV importuješ (`<host>` = např. `www_example_com`).

```sql
-- Interní URL: čárka v datech, hlavička jde mimo — sloupce definujeme ručně.
CREATE TABLE internal AS
SELECT * FROM read_csv(
  '../<host>_internal.csv',
  delim=',',
  header=false,
  skip=1,
  names=['URL','UR','Scheme','HTTP Status Code','HTTP Status','Content Type','Title','Title Length','No. Titles','Meta Description','Meta Description Length','No. Meta Descriptions','H1','H1 Length','No. H1s','No. Content Words','No. Template Words','No. Words','No. Internal Linking URLs','Indexable Status','Crawl Depth','Crawl Source','URL Source','First Parent URL']
);

-- Ostatní tři: středník + uvozovky, autodetekce typů.
CREATE TABLE external       AS FROM read_csv('../<host>_allexternalurls.csv', delim=';', quote='"', header=true);
CREATE TABLE internal_links AS FROM read_csv('../<host>_internal_links.csv', delim=';', quote='"', header=true);
CREATE TABLE external_links AS FROM read_csv('../<host>_external_links.csv', delim=';', quote='"', header=true);
```

Pozn.: U trojice se `;`-souborů občas objeví prázdný koncový sloupec (`column11`, `column25`) — pochází z trailing středníku v hlavičce. Lze ho ignorovat nebo `ALTER TABLE … DROP COLUMN`.

## Tabulky

### `internal`

Interní URL nalezené při crawlu (Sitebulb tento export defaultně omezuje na HTML — žádné obrázky/CSS/JS). Klíčové sloupce:

- `URL` — primární klíč, používej pro joiny
- `UR` — URL Rank (Sitebulb skóre interního link equity, 0–100)
- `HTTP Status Code`, `HTTP Status` — HTTP odpověď
- `Content Type` — typ (`HTML`, `Redirect`, …)
- `Title`, `Title Length`, `No. Titles` — title tag (počet kvůli detekci duplicitních titles na stránce)
- `Meta Description`, `Meta Description Length`, `No. Meta Descriptions`
- `H1`, `H1 Length`, `No. H1s`
- `No. Content Words`, `No. Template Words`, `No. Words` — slovní rozsah (obsah vs. šablona)
- `No. Internal Linking URLs` — počet unikátních URL, které na tuhle stránku odkazují (= „inlinks distinct")
- `Indexable Status` — `Indexable` nebo důvod neindexovatelnosti (např. `Canonicalized`, `Noindex`, `Redirect`, `Blocked by Robots.txt`)
- `Crawl Depth` — vzdálenost od root URL (`0` = root)
- `Crawl Source` — jak Sitebulb URL našel (`Crawler`, `XML Sitemap`, `Robots.txt`, …)
- `URL Source` — kontext odkazu, který URL přivedl (`Root`, `Anchor`, `Redirect`, `Canonical`, …)
- `First Parent URL` — první stránka, ze které byl URL nalezen

### `external`

Externí URL nalezené při crawlu (různá host). Sloupce navíc oproti `internal`:

- `URL Type` — vždy `External`
- `Crawl Status` — `Success`, `Excluded`, `Disallowed`, …
- `Host`, `Scheme`, `Is Subdomain`
- `Time to First Byte (ms)`
- Sada `No. Internal Links to URL`, `No. Internal Followed Links`, `No. Internal Nofollow Links` (+ varianty `Content Links` a `Linking URLs`) — kolikrát na tuhle externí URL odkazujeme zevnitř

### `internal_links`

**Graf interních odkazů.** Jeden řádek = jeden odkaz mezi dvěma interními URL. Sloupce:

- `Linking URL` — zdrojová stránka odkazu
- `Destination URL` — cíl odkazu
- `Anchor Text` — anchor (u obrázkového odkazu může být prázdný)
- `Non-Descriptive Text` — `Yes`/`No` (Sitebulb si všímá generických ancorů typu „klikni sem")
- `Location` — kde na stránce: `Content`, `Navigation`, `Footer`, `Sidebar`, `Aside`
- `Nofollow` — `Yes`/`No`
- `Image` — `Yes`/`No` (odkaz je v `<a><img></a>` nebo prostý anchor)
- `JavaScript` — `Yes`/`No` (odkaz vznikl JS renderem)
- `Has URL Rank` — `Yes`/`No` (zda cíl má spočítaný UR)
- `Node Ref From`, `Node Ref To` — interní ID uzlů v Sitebulb grafu (pro pokročilou analýzu)

> ⚠️ **Limitace oproti Screaming Frog:** Sitebulb v tomhle exportu **nerozlišuje** typ odkazu (Hyperlink / Canonical / Hreflang / XML Sitemap / Rel Next/Prev). Tabulka obsahuje pouze klasické `<a href>` odkazy z těla HTML. Kanonikály, sitemapy a hreflang Sitebulb řeší v jiných reportech, které tady **nejsou**.

### `external_links`

Stejná struktura jako `internal_links`, ale `Destination URL` směřuje ven. Chybí sloupce `Non-Descriptive Text` a `Has URL Rank`.

## Joiny

- `internal.URL = internal_links."Destination URL"` — všechny příchozí interní odkazy na konkrétní stránku
- `internal.URL = internal_links."Linking URL"` — všechny odkazy vycházející z konkrétní stránky
- `internal.URL = external_links."Linking URL"` — odkazy z naší stránky ven
- `external.URL = external_links."Destination URL"` — kdo z nás odkazuje na konkrétní externí URL

## Vzorové dotazy

### Stav crawlu (náhrada za chybějící `crawl_overview`)

```sql
SELECT
  COUNT(*) FILTER (WHERE "Content Type" = 'HTML')      AS html_pages,
  COUNT(*) FILTER (WHERE "HTTP Status Code" = 200)     AS http_200,
  COUNT(*) FILTER (WHERE "HTTP Status Code" BETWEEN 300 AND 399) AS http_3xx,
  COUNT(*) FILTER (WHERE "HTTP Status Code" BETWEEN 400 AND 499) AS http_4xx,
  COUNT(*) FILTER (WHERE "HTTP Status Code" >= 500)    AS http_5xx,
  COUNT(*) FILTER (WHERE "Indexable Status" = 'Indexable') AS indexable,
  MAX("Crawl Depth")                                   AS max_depth
FROM internal;
```

### Interní 4xx s počtem zpětných odkazů

```sql
SELECT i.URL, i."HTTP Status Code", COUNT(l."Destination URL") AS inlinks
FROM internal i
LEFT JOIN internal_links l ON i.URL = l."Destination URL"
WHERE i."HTTP Status Code" BETWEEN 400 AND 499
GROUP BY ALL
ORDER BY inlinks DESC, i.URL;
```

### Odkazy směřující na interní přesměrování (3xx)

```sql
SELECT l."Linking URL", l."Destination URL", l."Anchor Text", l.Location, i."HTTP Status Code"
FROM internal_links l
JOIN internal i ON i.URL = l."Destination URL"
WHERE i."HTTP Status Code" BETWEEN 300 AND 399
  AND l."Linking URL" != l."Destination URL";
```

### Neindexovatelné stránky, na které někdo aktivně odkazuje

```sql
SELECT i.URL, i."Indexable Status", COUNT(*) AS inlinks
FROM internal i
JOIN internal_links l ON i.URL = l."Destination URL"
WHERE i."Indexable Status" != 'Indexable'
GROUP BY ALL
ORDER BY inlinks DESC, i.URL;
```

### Sirotci (zero-inlink stránky) podle `No. Internal Linking URLs`

```sql
SELECT URL, "Indexable Status", "Crawl Source", "First Parent URL"
FROM internal
WHERE "No. Internal Linking URLs" = 0
  AND "Indexable Status" = 'Indexable';
```

> Tip: `Crawl Source` pomůže rozlišit, jak Sitebulb sirotka vůbec našel (typicky `XML Sitemap` nebo `Manual URL list`).

### Title / H1 / Meta description audit

```sql
SELECT URL,
       Title,            "Title Length",
       "Meta Description", "Meta Description Length",
       H1,               "H1 Length"
FROM internal
WHERE "Indexable Status" = 'Indexable'
  AND (
    "Title Length" = 0 OR "Title Length" > 60
    OR "Meta Description Length" = 0 OR "Meta Description Length" > 160
    OR "No. H1s" != 1
  );
```

### Top 20 stránek podle URL Rank

```sql
SELECT URL, UR, "No. Internal Linking URLs", "Crawl Depth"
FROM internal
WHERE "Indexable Status" = 'Indexable'
ORDER BY UR DESC, "No. Internal Linking URLs" DESC
LIMIT 20;
```

### Generické anchory ve velkém

```sql
SELECT "Anchor Text", COUNT(*) AS n
FROM internal_links
WHERE "Non-Descriptive Text" = 'Yes'
  AND Image = 'No'
GROUP BY ALL
ORDER BY n DESC
LIMIT 30;
```

### Externí domény, kam se nejvíc odkazuje

```sql
SELECT e.Host, COUNT(*) AS link_count, COUNT(DISTINCT el."Linking URL") AS source_pages
FROM external_links el
JOIN external e ON e.URL = el."Destination URL"
GROUP BY ALL
ORDER BY link_count DESC
LIMIT 30;
```
