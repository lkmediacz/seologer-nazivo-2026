# Sémantická vrstva — SF crawl glamourcabaret.cz

Autoritativní popis dat v `data/sf/`. Claude Code tenhle soubor čte při sestavování SQL dotazů. Pokud přidáš tabulku nebo sloupec, doplň ho i sem.

## Zdroj dat

CSV exporty ze Screaming Frog SEO Spider, crawl webu **glamourcabaret.cz**, 14. 5. 2026 (JS rendering, všechny subdomény, respect robots.txt).

## Import do DuckDB

```sql
CREATE TABLE internal_all     AS FROM 'data/sf/internal_all.csv';
CREATE TABLE internal_html    AS FROM 'data/sf/internal_html.csv';
CREATE TABLE external_all     AS FROM 'data/sf/external_all.csv';
CREATE TABLE external_html    AS FROM 'data/sf/external_html.csv';
CREATE TABLE all_inlinks      AS FROM 'data/sf/all_inlinks.csv';
CREATE TABLE all_outlinks     AS FROM 'data/sf/all_outlinks.csv';
CREATE TABLE issues_overview  AS FROM 'data/sf/issues_overview_report.csv';
```

`crawl_overview.csv` je metadata crawlu pro lidské čtení, do DB se neimportuje.

## Tabulky

### `internal_all`

Všechny interní URL nalezené při crawlu (HTML, obrázky, CSS, JS, PDF…). Klíčové sloupce:

- `Address` — URL (primární klíč mezi tabulkami)
- `Content Type` — MIME type
- `Status Code`, `Status` — HTTP odpověď
- `Indexability`, `Indexability Status` — zda je indexovatelná a proč ne
- `Title 1`, `Title 1 Length`, `Title 1 Pixel Width`
- `Meta Description 1`, `Meta Description 1 Length`
- `H1-1`, `H1-1 Length`
- `Canonical Link Element 1`
- `Inlinks`, `Outlinks` — počty interních odkazů
- `Crawl Depth`

### `internal_html`

Podmnožina `internal_all` — **jen HTML stránky**. Pro většinu SEO auditů praktičtější. Stejné sloupce.

### `external_all`, `external_html`

Externí URL nalezené při crawlu. Stejná struktura jako `internal_*`.

### `all_inlinks`, `all_outlinks`

Všechny příchozí (`all_inlinks`) a odchozí (`all_outlinks`) odkazy. Tabulka odkazů, ne stránek — jeden řádek = jeden odkaz.

- `Type` — `Hyperlink`, `HTML Redirect`, `HTTP Redirect`, `Canonical`, `HTML Rel Next`, `HTML Rel Prev`, `XML Sitemap`, `JS`, `Hreflang`, …
- `Source` — URL stránky, ze které odkaz vychází
- `Destination` — URL, na kterou odkaz směřuje
- `Anchor` — anchor text
- `Alt Text` — alt u obrázkového odkazu
- `Status Code` — status code cíle (`Destination`)
- `Link Position` — kde na stránce odkaz je (Content, Navigation, Footer, Sidebar…)
- `Follow`, `Target`, `Rel`

Pozn.: `all_inlinks` obsahuje i sitemapy — `Type = 'XML Sitemap'`, `Source` = URL sitemapy, `Destination` = URL v sitemapě.

### `issues_overview`

Přehled issues z SF (duplicity, missing, too long, …). Slouží jako rychlý katalog problémů.

## Joiny

- `internal_html.Address = all_inlinks.Destination` — všechny příchozí odkazy na konkrétní HTML stránku.
- `internal_html.Address = all_outlinks.Source` — všechny odkazy z konkrétní stránky.
- `all_inlinks.Source = internal_html.Address` — kontext zdrojové stránky odkazu.

## Vzorové dotazy

### Interní 404 s počtem zpětných odkazů

```sql
SELECT i.Address, i."Status Code", COUNT(l.Destination) AS Inlinks
FROM internal_all i
LEFT JOIN all_inlinks l ON i.Address = l.Destination
WHERE i."Status Code" = 404
GROUP BY ALL
ORDER BY Inlinks DESC, Address ASC;
```

### Přímé odkazy na interní chyby 4xx

```sql
SELECT Type, Source, Destination, Anchor, "Alt Text", "Status Code", "Link Position"
FROM all_inlinks
WHERE "Status Code" BETWEEN 400 AND 499
  AND Source != Destination
  AND Destination LIKE 'https://www.glamourcabaret.cz/%';
```

### Odkazy na interní přesměrování

```sql
SELECT Type, Source, Destination, Anchor, "Alt Text", "Status Code", "Link Position"
FROM all_inlinks
WHERE "Status Code" BETWEEN 300 AND 399
  AND Destination LIKE 'https://www.glamourcabaret.cz/%';
```

### Neindexovatelné stránky v XML sitemapách

```sql
SELECT ai.Source, ai.Destination, ai."Status Code", ih."Indexability Status"
FROM all_inlinks ai
JOIN internal_html ih ON ai.Destination = ih.Address
WHERE ai.Type = 'XML Sitemap'
  AND ih.Indexability = 'Non-Indexable'
ORDER BY Source, Destination;
```

### Sirotci — stránky odkazované jen z XML sitemap

```sql
SELECT DISTINCT Destination AS Page, Source AS Sitemap
FROM all_inlinks
WHERE Type = 'XML Sitemap'
  AND Destination NOT LIKE '%/sitemaps/%.xml'
  AND Destination NOT IN (
    SELECT DISTINCT Destination
    FROM all_inlinks
    WHERE Type IN ('Hyperlink', 'HTTP Redirect')
      AND Destination != Source
  )
ORDER BY Destination;
```

### Indexovatelné stránky, které nejsou v žádné XML sitemapě

```sql
SELECT *
FROM internal_html
WHERE Indexability = 'Indexable'
  AND Address NOT IN (
    SELECT DISTINCT Destination
    FROM all_inlinks
    WHERE Type = 'XML Sitemap'
  );
```

### Statistika URL podle jednotlivých XML sitemap

```sql
SELECT Source, COUNT(DISTINCT Destination) AS n_destinations
FROM all_outlinks
WHERE Type = 'XML Sitemap'
GROUP BY Source;
```

### Neindexovatelné stránkování (rel=next/prev)

```sql
SELECT ai.Source, ai.Destination, ai."Status Code",
       ih."Indexability Status", ih."Canonical Link Element 1"
FROM all_inlinks ai
JOIN internal_html ih ON ai.Destination = ih.Address
WHERE ai.Type IN ('HTML Rel Next', 'HTML Rel Prev')
  AND ih.Indexability = 'Non-Indexable';
```
