# CLAUDE.md

Instrukce pro Claude Code v repozitáři **seologer-nazivo-2026**.

## Co tenhle repozitář je

Materiály k přednášce *Moderní SEO stack: DuckDB a AI jako nový standard práce s daty* (SEOloger naživo 2026). Repo slouží zároveň jako reprodukovatelný demo kit — kdokoli si ho naklonuje a může si zopakovat všechno, co se na přednášce ukáže.

**Databáze v tomhle repu je vždy DuckDB.** Když uživatel mluví o „databázi" bez upřesnění, předpokládej DuckDB.

## Sémantická vrstva

Soubor [`semantic-layer.md`](semantic-layer.md) je **autoritativní popis dat**. Když uživatel chce dotaz nad daty, **vždy si nejdřív přečti sémantickou vrstvu** — jsou v ní:

- popis CSV tabulek v `data/sf/` (jaké sloupce, co znamenají, jaké hodnoty)
- vzorové SQL dotazy pro typické SEO úlohy

Pak teprve sestav SQL. Nehádej názvy sloupců.

## Práce s DuckDB

DuckDB ovládej **přes CLI** (`duckdb` binary), volaný z Bash. Žádné MCP servery, žádné R wrappery.

### Pojmenování databáze

Konvence: `sf-<slug>.duckdb`, kde `<slug>` je `<doména-pomlčky>-YYYY-MM-DD`. Slug si odvoď z kontextu crawlu — doménu a datum najdeš v `semantic-layer.md` (sekce *Zdroj dat*), případně v `data/sf/crawl_overview.csv`. DB ulož do `data/sf/` vedle CSV, ze kterých vznikla. Je v `.gitignore` (vždy se regeneruje).

### Import CSV do DuckDB

Než cokoli importuješ nebo se ptáš nad daty, **vždy si přečti `semantic-layer.md`** — definuje, jaké CSV se mají importovat a do jakých tabulek. Pak sestav `CREATE TABLE ...` a spusť přes `duckdb` CLI.

**Po úspěšném importu** přečti `data/sf/crawl_overview.csv` a uživateli krátce shrň kontext crawlu: web, kdy běžel (od–do), jak dlouho trval (`Elapsed`), kolik URL nalezeno (`Total URLs Encountered`), z toho kolik interních a externích a kolik z interních je HTML a indexovatelných.

### Dotazy

```bash
duckdb <db-soubor>.duckdb -c "SELECT ..."
```

Pro tabulkový výstup do terminálu stačí výchozí formát. Pro strojové zpracování přidej `-json` nebo `-csv`.

## Slidy

Marp source: [`docs/slides.md`](docs/slides.md). Obrázky v `docs/images/`. Build:

```bash
npm run build   # → docs/index.html (GH Pages root)
npm run pdf     # → docs/slides.pdf
```

## Skill `crawl`

V `.claude/skills/crawl/SKILL.md`. Je to ukázkový skill autora, vázaný na jeho konkrétní infrastrukturu (NUC se Screaming Frogem). Posluchač ho **nespustí** bez vlastní úpravy — slouží jako příklad agentního workflow, ne jako out-of-the-box nástroj.
