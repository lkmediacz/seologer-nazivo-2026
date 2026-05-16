# Moderní SEO stack: DuckDB a AI jako nový standard práce s daty

Materiály k přednášce na [SEOloger naživo 2026](https://nazivo.seologer.cz/sessions/moderni-seo-stack-duckdb-a-ai-jako-novy-standard-prace-s-daty/), sobota 16. 5. 2026, Resort Amanita, Sněžné.

**Autor:** Marek Prokop, [prokopsw.cz](https://www.prokopsw.cz/) — varianta předělaná na Sitebulb (místo Screaming Frogu).

## Slidy

Online: **<https://marekprokop.github.io/seologer-nazivo-2026/>** (po přepnutí repa na public).

Zdroj: [`docs/slides.md`](docs/slides.md).

## Co tu najdete

- **`docs/`** — Marp prezentace (`slides.md`) a obrázky.
- **`data/`** — pracovní adresář pro DuckDB databázi (gitignored). Zdrojové CSV exporty leží **mimo repo, v nadřazené složce** — kvůli velikosti (~1 GB pro graf interních + externích linků).
- **`semantic-layer.md`** — popis schématu CSV tabulek (varianta pro **Sitebulb**) a vzorové SQL dotazy. Tenhle soubor čte Claude Code při dotazování, aby věděl, co která tabulka znamená a jakým CSV dialektem ji importovat.
- **`.claude/skills/crawl/`** — projektový Claude Code skill `crawl`, který autor používá k orchestraci Screaming Frog crawlu (vázaný na konkrétní infrastrukturu, slouží jako ukázka agentního workflow).
- **`CLAUDE.md`** — instrukce pro Claude Code v tomhle repu.

## Co je potřeba mít nainstalované

- **[DuckDB CLI](https://duckdb.org/docs/installation/)** — `winget install DuckDB.cli` na Windows, `brew install duckdb` na macOS.
- **[Claude Code](https://docs.claude.com/en/docs/claude-code)** — agentní AI v terminálu. Na téhle přednášce ho používáme jako orchestrátor.
- **Node.js** (volitelně, jen pro lokální preview/build slidů přes `npm run`).

**Tahle varianta repa** pracuje s exporty ze [Sitebulbu](https://sitebulb.com/) (původní verze používala Screaming Frog). CSV exporty si přines vlastní — ulož je do **rodičovské složky** vůči tomuto repu (`../`), sémantická vrstva na ně odkazuje relativně.

## Rychlý start (Claude Code)

V Claude Code v libovolné prázdné složce napište:

> Naklonuj `https://github.com/marekprokop/seologer-nazivo-2026`, přečti README a CLAUDE.md, ověř, že mám nainstalované DuckDB CLI, a ohlas mi, že je vše připravené. Žádný import zatím nedělej.

Pak dál podle prezentace.

## Lokální preview slidů

```
npm install
npm run preview
```
