---
name: crawl
description: Spustí, monitoruje a finalizuje Screaming Frog crawl běžící na NUC. Podle stavu dnešní daily note a běhu služby na NUC sám zvolí akci (start/status/finish). Volej, když uživatel řekne "/crawl", "spusť crawl", "stav crawlu", "dokončit crawl", nebo zadá doménu pro nový crawl.
---

# /crawl — Screaming Frog crawl orchestrace

Skill řídí celý životní cyklus SF crawlu na NUC: od zápisu zadání do daily note přes spuštění headless služby až po vytvoření DuckDB a archivaci na Google Drive mirror. Detailní metodika je v [[Screaming Frog - metodika auditu webu]], prostředí NUC v [[NUC]] — skill se na ně odkazuje, neopakuje je.

## Argumenty

- bez argumentů: auto-detekce stavu (viz níže)
- `<doména> [účel]`: nový crawl s defaulty, např. `/crawl example.cz` nebo `/crawl example.cz audit interních odkazů`
- `start [<doména> [účel]]`: explicitně mód start
- `status`: explicitně mód status
- `finish`: explicitně mód finish

## Auto-detekce módu

1. Přečti dnešní daily note `daily/YYYY-MM-DD.md`
2. Najdi sekci s nadpisem matchujícím `## [[<Projekt>]]: Screaming Frog crawl <doména>`
3. Pokud sekce **neexistuje**:
   - Pokud uživatel zadal v argumentech doménu → mód **start** (zapsat zadání + spustit)
   - Pokud ne → zeptej se na doménu, projekt, účel; pak start
4. Pokud sekce **existuje, ale chybí `### Průběh`** → mód **start** (zadání hotové, jdi spustit)
5. Pokud existuje `### Průběh` ale chybí `### Výsledek`:
   - Zjisti stav služby `ssh nuc "systemctl --user is-active sf-<slug>"`
   - `active` → mód **status** (snapshot do daily note)
   - `inactive` + úspěšný exit → mód **finish**
   - `failed` → mód **status** s chybovým hlášením
6. Pokud existuje `### Výsledek` → reportuj že je hotovo

V daily note může být víc SF sekcí (různé domény). Pokud bez argumentů, vyber tu **bez Výsledek**; pokud takových je víc, zeptej se.

## Konvence

### Slug

`<doména-pomlčky>-YYYY-MM-DD`. Pravidla:
- Tečky → pomlčky: `cesky-hosting.cz` → `cesky-hosting-cz`
- Když crawl celé domény (všechny subdomény): start z `https://www.<doména>/`, slug bez prefixu, např. `cesky-hosting-cz-2026-05-10`
- Když crawl jen konkrétní subdomény: slug s prefixem subdomény, např. `www-cesky-hosting-cz-2026-05-10`, `m-example-cz-2026-05-10`

### Heading v daily note

`## [[<Projekt>]]: Screaming Frog crawl <doména>`

Wikilink projektu odpovídá projektové složce v `D:\Můj disk\Projekty\<Projekt>\`. Pokud uživatel projekt nezadal a v `Projekty/` existuje jen jedna evidentně odpovídající složka (viz adresářový listing nebo backlinks na `<doména>`), použij ji a potvrď. Jinak se zeptej.

### Cesty

- Pracovní složka na NUC: `/home/marek/crawls/<slug>/javascript rendering/`
- Config na NUC: `/home/marek/sf-configs/<slug>.seospiderconfig`
- Archiv na PC: `D:\Můj disk\Projekty\<Projekt>\Screaming Frog\<slug>\`
- systemd unit: `sf-<slug>.service` (user, transient)

## Mód: start

### Zápis zadání do daily note (pokud chybí)

Když uživatel poskytl jen doménu + účel, sestav sekci:

```
## [[<Projekt>]]: Screaming Frog crawl <doména>

### Účel crawlu

<účel od uživatele; pokud neuvedl, napiš TODO a pokračuj>

### Nastavení

Startovací adresa: https://www.<doména>/
Všechny subdomény
Respektovat robots.txt
Rendering: Javascript
Zbytek default.
```

Defaulty: všechny subdomény, respect robots, JS rendering. Když uživatel řekne odchylky (např. "ignoruj robots", "jen subdoména m.", "vyloučit /admin"), promítni je do textu nastavení.

### Sestavení configu

Identifikuj odchylky od defaultu (defaultconfig už má JS rendering ON, mSearchAllSubdomains True, mRobotsTxtMode IGNORE, žádný exclude). Typicky stačí jeden patch: `mRobotsTxtMode → RESPECT`.

Další podporované patche (přidané do ALLOWLIST 2026-05-13):
- `mCrawlConfig.mFollowInternalNoFollow` → `false` pro respektování interního `rel=nofollow`
- `mCrawlConfig.mRequestAuthentication` → `true` (forms-based auth toggle; pro HTTP Basic to nestačí, viz níže)
- `mInteralURLConfig.mSearchAllSubdomains` → `false` pro omezení crawlu na výchozí host (zabrání úniku na sourozenecké subdomény)

```bash
ssh nuc 'export SF_HOME=/usr/share/screamingfrogseospider && cd ~/sf-config-tool && ./scripts/run.sh --build --template ~/.ScreamingFrogSEOSpider/defaultconfig --output ~/sf-configs/<slug>.seospiderconfig --patches "{\"mCrawlConfig.mRobotsTxtMode\": \"RESPECT\"}"'
```

Ověř `changes` v JSON output. Pokud uživatel chce odchylku, kterou tool nepatchuje (chybí v `ALLOWLIST`), vysvětli a navrhni rozšíření whitelistu (úprava `~/sf-config-tool/src/ConfigBuilder.java` + `./scripts/build.sh`).

### HTTP Basic / Standards-based auth

SF přijímá auth credentials **jen** přes proprietární `.seospiderauthconfig` soubor (Java-serializovaný, nelze sestavit automaticky):

1. Uživatel v SF GUI na PC: **Configuration → Authentication → Standards Based → Add** → URL, Username, Password → **Export** jako `.seospiderauthconfig`.
2. Uživatel hodí soubor do `~/Downloads/` a oznámí skillu.
3. Skill ho jednorázově nahraje na NUC jako `~/sf-configs/<host>.seospiderauthconfig` (per host, ne per slug — reusable mezi crawly téhož webu).
4. Při startu SF: přidat flag `--auth-config /home/marek/sf-configs/<host>.seospiderauthconfig` do `systemd-run` příkazu.

URL-embedded credentials (`https://user:pass@host/`) SF stripuje — **nepoužívat**.

Pokud uživatel napoprvé pošle obyčejný `.seospiderconfig` (Save Configuration As), credentials v něm nejsou — vysvětlit rozdíl a vyžádat správný export.

### Spuštění služby

```bash
ssh nuc 'mkdir -p "/home/marek/crawls/<slug>/javascript rendering" && systemd-run --user --unit=sf-<slug> --description="SF crawl <doména> <YYYY-MM-DD>" /usr/bin/screamingfrogseospider --headless --crawl https://www.<doména>/ --config /home/marek/sf-configs/<slug>.seospiderconfig --output-folder "/home/marek/crawls/<slug>/javascript rendering" --project-name <doména-bez-data-slug> --task-name <slug> --save-crawl --export-tabs "Internal:All,Internal:HTML,External:All,External:HTML,JavaScript:All" --bulk-export "Links:All Inlinks,Links:All Outlinks" --save-report "Crawl Overview,Issues Overview" --export-format csv --overwrite'
```

Po 5-10 sekundách ověř `systemctl --user is-active sf-<slug>` = `active`. Když `failed`, zobraz `journalctl --user -u sf-<slug> -n 30`.

### E-mail notifikace

Pokud na NUC existuje `~/bin/notify-crawl-done.sh` (msmtp setup, viz [[NUC]]), zabalit SF spuštění do wrapperu, který po dokončení pošle e-mail. Když script chybí, varuj uživatele a pokračuj bez notifikace.

### Zápis Průběh do daily note

```
### Průběh

Crawl started: <D. M. YYYY HH:MM:SS> CEST

- Spuštěno na NUC jako systemd-user služba `sf-<slug>.service`
- Output: `/home/marek/crawls/<slug>/javascript rendering/`
- Config: `/home/marek/sf-configs/<slug>.seospiderconfig` (<patche stručně, např. `mRobotsTxtMode=RESPECT`, nebo "default">)
- Status check: `ssh nuc "systemctl --user status sf-<slug>"`
```

## Mód: status

```bash
ssh nuc "systemctl --user is-active sf-<slug>; journalctl --user -u sf-<slug> --no-pager 2>&1 | grep -E 'SpiderProgress|Crawl saved|Spider changing state' | tail -5"
```

Z logu vytáhni nejnovější `SpiderProgress` (počet hotových/čekajících URL, %), případně `Crawl saved` event. Doplň do daily note do sekce *Průběh* nový subnadpis se snapshotem:

```
#### <D. M. YYYY HH:MM>

Crawl běží. Hotovo X URL z Y, uplynulo Z.
```

Když je služba `inactive`, oznam dokončení a navrhni `/crawl finish`. Když je `failed`, vypiš posledních 30 řádků logu a poraď.

## Mód: finish

### Ověření

```bash
ssh nuc "systemctl --user show sf-<slug> -p Result,ExecMainStatus"
```

`Result=success, ExecMainStatus=0` → pokračuj. Jinak nahlas chybu, pipeline dál neběží.

### Build DuckDB

```bash
ssh nuc 'cd "/home/marek/crawls/<slug>/javascript rendering/" && /home/marek/.local/bin/duckdb sf-<slug>.duckdb <<SQL
CREATE TABLE internal_all AS FROM '\''internal_all.csv'\'';
CREATE TABLE internal_html AS FROM '\''internal_html.csv'\'';
CREATE TABLE external_all AS FROM '\''external_all.csv'\'';
CREATE TABLE external_html AS FROM '\''external_html.csv'\'';
CREATE TABLE javascript_all AS FROM '\''javascript_all.csv'\'';
CREATE TABLE all_inlinks AS FROM '\''all_inlinks.csv'\'';
CREATE TABLE all_outlinks AS FROM '\''all_outlinks.csv'\'';
CREATE TABLE issues_overview AS FROM '\''issues_overview_report.csv'\'';
SQL'
```

Ověř všech 8 tabulek a počty (řádek `internal_all` ≈ Total Internal URLs z `crawl_overview.csv`):

```bash
ssh nuc '/home/marek/.local/bin/duckdb -list "/home/marek/crawls/<slug>/javascript rendering/sf-<slug>.duckdb" "SELECT table_name, estimated_size FROM duckdb_tables() ORDER BY table_name"'
```

### Cleanup

Přejmenuj seospider, smaž **všechny** importované CSV (včetně `issues_overview_report.csv` — viz [[Screaming Frog - metodika auditu webu|metodika]]):

```bash
ssh nuc 'cd "/home/marek/crawls/<slug>/javascript rendering/" && mv crawl.seospider <slug>.seospider && rm internal_all.csv internal_html.csv external_all.csv external_html.csv javascript_all.csv all_inlinks.csv all_outlinks.csv issues_overview_report.csv'
```

V pracovní složce zůstanou jen 3 soubory: `<slug>.seospider`, `crawl_overview.csv`, `sf-<slug>.duckdb`.

### Archivace na PC

```bash
mkdir -p "D:/Můj disk/Projekty/<Projekt>/Screaming Frog/<slug>"
scp "nuc:/home/marek/crawls/<slug>/javascript\ rendering/<slug>.seospider" "nuc:/home/marek/crawls/<slug>/javascript\ rendering/crawl_overview.csv" "nuc:/home/marek/crawls/<slug>/javascript\ rendering/sf-<slug>.duckdb" "D:/Můj disk/Projekty/<Projekt>/Screaming Frog/<slug>/"
```

Drive for Desktop si zařídí upload na GD na pozadí (throttling v jeho preferences).

### Zápis Výsledek do daily note

Přečti `crawl_overview.csv` z archivu a hodnoty doplň:

```
### Výsledek

Crawl ended: <D. M. YYYY HH:MM:SS> CEST
Elapsed: <HH:MM:SS>
Total URLs Encountered: X
Total URLs Crawled: Y
Internal blocked by robots.txt: A, External blocked: B
Total Internal: C (z toho indexable I, non-indexable N)
Total External: E

DuckDB databáze `sf-<slug>.duckdb` (<MB>) obsahuje 8 tabulek podle [[Screaming Frog - metodika auditu webu|metodiky]]: internal_all (n), internal_html (n), external_all (n), external_html (n), javascript_all (n), all_inlinks (n), all_outlinks (n), issues_overview (n).

Archiv: `D:\Můj disk\Projekty\<Projekt>\Screaming Frog\<slug>\`. Drive for Desktop synchronizuje na pozadí.
```

## Co skill **nedělá** (zatím)

- **Re-spider 5xx + no-response**: pokud je v zadání explicitně, varuj a nech uživatele řešit ručně
- **Issues reports per-issue** (samostatné CSV pro každý issue): nový workflow je nemá
- **Custom extraction / API integrace**: pokud je v zadání, varuj a nech uživatele rozšířit config přes GUI; skill to nepřidává automaticky
- **Vytvoření projektu**: předpokládá, že projekt v `D:\Můj disk\Projekty\` už existuje. Když ne, varuj a nech uživatele

## Co je potřeba mít předem připravené (jednorázové, viz [[NUC]])

- SSH alias `nuc`, passwordless
- `screamingfrogseospider` v PATH na NUC, aktivní licence
- `sf-config-tool` zbuildovaný v `~/sf-config-tool/`
- `duckdb` v `~/.local/bin/duckdb`
- Linger zapnutý pro `marek`
- `~/bin/notify-crawl-done.sh` + `msmtp` pro e-mail (volitelné, doporučené)
- GD mirror v `D:\Můj disk\` na PC
