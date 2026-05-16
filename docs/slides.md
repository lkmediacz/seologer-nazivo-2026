---
marp: true
theme: default
paginate: true
title: Moderní SEO stack – DuckDB a AI
author: Marek Prokop
---

# Moderní SEO stack nejen pro velké crawly

## DuckDB a AI jako nový standard práce s daty

**Marek Prokop** – SEOloger naživo 2026
Sněžné, 16. 5. 2026

---

## Kdo jsem

- SEO konzultant a datový analytik v digitálním marketingu.
- 25+ let v oboru.
- Poslední 3 roky každodenní uživatel generativní AI/LLM.
- Poslední rok každodenní uživatel agentní AI Claude Code.
- [prokopsw.cz](https://www.prokopsw.cz/), [mprokop@prokopsw.cz](mailto:mprokop@prokopsw.cz).

---

<style scoped>
section { position: relative; }
h1 {
  position: absolute;
  top: 0.5em;
  left: auto;
  right: auto;
  background: white;
  padding: 0.4em 0.8em;
  border-radius: 8px;
}
</style>

![bg](images/chatbot-vs-agent.png)

# Chatboty jsou pro děcka. Profíci maj agenty.

---

## Co se posunulo od SEO Bootcampu v září 2025

1. **Sémantická vrstva** – markdown popis tabulek a jejich sloupců.
1. **DuckDB přes CLI**, žádné otravné a pomalé MCP servery.
1. **Víc agentní přístup** – Claude Code jako hlavní orchestrátor.
1. **Skill `crawl`** propojený s Obsidianem.
1. **Živá ukázka**, abyste si mohli snadno rozchodit sami.

---

# Od Screaming Frogu ke konverzační analytice

Praktické demo

---

## Přivítejte na pódiu Pavla!

![bg right fit](images/pavel-ungr.png)

Pavel si vše projde se mnou živě, přímo před vašima očima.

---

## A vy si to zkuste taky, ať už teď, nebo doma

1. Založte si novou složku, přepněte se do ní a spusťte v ní Claude Code.
2. Zadejte prompt:

    > Naklonuj `https://github.com/marekprokop/seologer-nazivo-2026`,
    > přečti README a CLAUDE.md, ověř, zda mám nainstalované,
    > nebo nainstaluj DuckDB CLI a ohlas mi, že je vše připravené.
    > Žádný import zatím nedělej.

3. Pokračujte podle dalších snímků.

---

## Krok 0: co jsem předem udělal, abyste vy nemuseli

- Nacrawloval jsem web **glamourcabaret.cz** Screaming Frogem (14. 5. 2026).
- Ze Screaming Frogu jsem exportoval následující CSV a uložil je do `data/sf/`:
  - `internal_all.csv`, `internal_html.csv` – všechny / jen HTML interní URL,
  - `external_all.csv`, `external_html.csv` – externí URL,
  - `all_inlinks.csv`, `all_outlinks.csv` – všechny příchozí a odchozí odkazy,
  - `issues_overview_report.csv` – přehled issues z SF,
  - `crawl_overview.csv` – metadata crawlu.

---

## Krok 1: import CSV do DuckDB

### Prompt do Claude Code

> Importuj soubory z `data/sf/` do nové databáze.

### Co se stane

Claude přečte sémantickou vrstvu, sestaví `CREATE TABLE ...` a spustí přes `duckdb` CLI.

---

## Krok 3: příklady dotazů

<div data-marpit-fragment>

**Přehled problémů podle typu a priority**
> Vypiš tabulku počtu problémů podle typu a priority.

</div>

<div data-marpit-fragment>

**Issues s podílem z celku**
> Vypiš tabulku problémů typu Issue s prioritou, počtem URL a podílem z celkového počtu.

</div>

<div data-marpit-fragment>

**A ještě typ Warning**
> A ještě typ Warning.

</div>

---

## Krok 3: příklady dotazů (pokračování)

<div data-marpit-fragment>

**Odkazy na 404 podle typu**
> Vypiš tabulku počtu odkazů na chyby 404 podle typu odkazu.

</div>

<div data-marpit-fragment>

**Unikátní 404 podle typu odkazu**
> Vypiš počty unikátních chyb 404 podle typu odkazu a počtu odkazů.

</div>

<div data-marpit-fragment>

**Export pro klienta**
> Vytvoř CSV soubor všech odkazů na chyby 404 se sloupci Typ odkazu, Odkud, Kam, Text odkazu, Alt. Prvních 10 řádků pro kontrolu vypiš. Napiš mi i vysvětlující text pro klienta, který mu spolu se souborem pošlu.

</div>

---

# Bonus: agentní workflow s Obsidianem

---

## Obsidian – můj druhý mozek

Obsidian vault je všechno najednou: znalostní báze, CRM, projektový tracker, deník, archiv textů.

- **Daily notes** – co se kdy stalo, zápisy ze schůzek s odkazy na lidi a projekty.
- **Projekty** – pro každého klienta obsahuje aktuální stav, úkoly, důležité informace.
- **CRM** – složky `People/`, `Companies/` s metadaty a odkazy.
- **Writing**, **Backlog**, **Knowledge Base** – co píšu, na co se chci podívat, co už vím.
- **Osobní** a **Business** – o mě a mém podnikání pro kontext.

Vše čistý markdown v lokálních souborech. Žádný cloud, žádný proprietární formát.

---

## Claude Code jako operátor, asistent, pomocník...

Claude Code orchestruje práci nad vaultem:

- Pomocí Obsidian CLI čte a píše poznámky, přesouvá, vytváří složky apod.
- Pracuje s Google Workspace, Fakturoidem, Gmailem přes MCP/CLI.
- Má **skills** – pojmenované workflows: `/crawl`, `/backlog`, `/write`, `/council`.
- Má **paměť** napříč konverzacemi (`~/.claude/memory/`, `CLAUDE.md`).
- Má **kontext** – veškerý obsah Obsidian vaultu.

Z přátelského chatbota se tak stává osobní operační systém.

---

## Skill `/crawl`

![bg right fit](images/crawl-daily-note.png)

Claude Code orchestruje celý život crawlu – od zápisu zadání do Obsidian daily note přes spuštění Screaming Frogu na NUC (můj domácí linuxový servřík) až po build DuckDB a archivaci.

Skill = pravá ruka, ne magie. Agentní workflow zhmotněné v souborech.

---

# Více o DuckDB

---

## Co je DuckDB

Analytická SQL databáze v jednom souboru – jako SQLite, ale optimalizovaná pro velké tabulky a sloupcové dotazy. Žádný server, žádná instalace.

**Čte přímo:** CSV, Parquet, JSON, Excel, XML, lokální soubory i z URL nebo z S3.

**Jak ji používat:**

- **CLI** (`duckdb` binárka) – to, co používáme tady.
- **Webové rozhraní** – [DuckDB UI](https://duckdb.org/docs/stable/extensions/ui) (`duckdb -ui`).
- **Programovací jazyky** – Python, R, Node.js, Java, Go.
- **GUI klienti** – DBeaver, Beekeeper Studio.
- **Notebooky** – Jupyter, Quarto, Observable.
- **Cloud** – [MotherDuck](https://motherduck.com/) pro sdílení a spolupráci.

---

## Co dalšího se s DuckDB dá v marketingu dělat

- **Keyword research s klasifikací** – desítky tisíc dotazů z Marketing Mineru, Ahrefs nebo Skliku. Klasifikace regulárními výrazy nebo skriptem nad OpenAI API, pak dotazování na intent, klastry, dimenze, hledanost.
- **GSC z BigQuery exportu** – roční historie GSC v Parquet souborech, lokálně bez BQ poplatků. Dimenze, které GSC UI neumí (dotaz × stránka × země × zařízení).
- **Server logy** – desítky GB syrových Apache/Nginx logů. Googlebot vs Bingbot vs AI crawlery, špičky 5xx, identifikace plýtvání crawl budgetem.
- **XML sitemapy** – `read_xml()` načte sitemap index i jednotlivé sitemapy přímo z URL. Audit struktury, počty URL, `lastmod` v čase.

---

# Závěr

---

## Co si odnést

- Agentní AI ≠ chatbot.
- DuckDB + CSV exporty = SEO stack bez DB infrastruktury.
- Sémantická vrstva v markdownu = AI rozumí vašim datům.
- Všechno přes CLI, žádné MCP zbytečně.

---

## Materiály

- **Repo:** [github.com/marekprokop/seologer-nazivo-2026](https://github.com/marekprokop/seologer-nazivo-2026)
- **Slidy live:** [marekprokop.github.io/seologer-nazivo-2026](https://marekprokop.github.io/seologer-nazivo-2026)
- **DuckDB docs:** [duckdb.org/docs](https://duckdb.org/docs)
- **Claude Code:** [docs.claude.com/claude-code](https://docs.claude.com/claude-code)

---

# Díky!

Otázky teď krátce, dlouhé diskuse večer u jídla.

**Marek Prokop** · [mprokop@prokopsw.cz](mailto:mprokop@prokopsw.cz)
