# CLAUDE.md

Instrukce pro Claude Code v repozitáři **seologer-nazivo-2026**.

## Co tenhle repozitář je

Materiály k přednášce *Moderní SEO stack: DuckDB a AI jako nový standard práce s daty* (SEOloger naživo 2026). Repo slouží zároveň jako reprodukovatelný demo kit — kdokoli si ho naklonuje a může si zopakovat všechno, co se na přednášce ukáže.

**Databáze v tomhle repu je vždy DuckDB.** Když uživatel mluví o „databázi" bez upřesnění, předpokládej DuckDB.

## Sémantická vrstva

Soubor [`semantic-layer.md`](semantic-layer.md) je **autoritativní popis dat**. Když uživatel chce dotaz nad daty, **vždy si nejdřív přečti sémantickou vrstvu** — jsou v ní:

- popis CSV exportů ze Sitebulbu (jaké sloupce, co znamenají, jaké hodnoty, kde leží — zdrojová data jsou v **nadřazené složce vůči repu**, ne uvnitř `data/`)
- jakým CSV dialektem se který soubor importuje (Sitebulb není konzistentní — viz pozn. v sémantické vrstvě)
- vzorové SQL dotazy pro typické SEO úlohy

Pak teprve sestav SQL. Nehádej názvy sloupců.

## Práce s DuckDB

DuckDB ovládej **přes CLI** (`duckdb` binary), volaný z Bash. Žádné MCP servery, žádné R wrappery.

### Pojmenování databáze

Konvence: `sb-<slug>.duckdb`, kde `<slug>` je `<doména-pomlčky>-YYYY-MM-DD`. Doménu vezmi z `semantic-layer.md` (sekce *Zdroj dat*), datum z `mtime` zdrojových CSV nebo dohodnuté hodnoty s uživatelem. DB ulož do `data/` v repu (zdrojové CSV leží mimo repo, v nadřazené složce). DB je v `.gitignore` (vždy se regeneruje).

### Import CSV do DuckDB

Než cokoli importuješ nebo se ptáš nad daty, **vždy si přečti `semantic-layer.md`** — definuje, jaké CSV se mají importovat, **jakými parametry** (Sitebulb má mezi soubory různý CSV dialekt) a do jakých tabulek. Pak sestav `CREATE TABLE ...` a spusť přes `duckdb` CLI.

**Po úspěšném importu** spusť agregační dotaz nad tabulkou `internal` (vzor v `semantic-layer.md`, sekce *Stav crawlu*) a uživateli krátce shrň kontext: kolik HTML stránek, rozložení HTTP statusů (2xx/3xx/4xx/5xx), kolik z toho je indexovatelných a maximální `Crawl Depth`. Sitebulb nemá samostatný `crawl_overview` export, tohle ho nahrazuje.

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
