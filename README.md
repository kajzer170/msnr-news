# MSNR News — automat NEWS (wydarzenia + alerty)

Skrypt obsługuje dwa osobne strumienie (dwa webhooki/kanały):

| Kanał (webhook) | Co wysyła | Kiedy | Czego nie ma |
|---|---|---|---|
| `📅・wydarzenia` (`WEBHOOK_KALENDARZ`) | kalendarz makro USA (High + Medium): digest dnia + alert **30 min przed** publikacją High Impact | digest codziennie **07:00** czasu PL (raz dziennie, do końca dnia), **tylko w dni robocze** | nagłych newsów/nagłówków |
| `🚨・alerty` (`WEBHOOK_ALERTY`) | **nagłe newsy/nagłówki** rynkowe wykryte w RSS (filtrowane słowami-kluczowymi) | **WYŁĄCZONE domyślnie** — po włączeniu przy każdym przebiegu `auto`, cron co 10 min | kalendarza dnia, zaplanowanych wydarzeń, alertów „30 min przed” |

> **Stan na 03.12.2026:** kanał `🚨・alerty` jest wyłączony — `news.js` nie wysyła nagłówków RSS.
> Ponowne włączenie: `HEADLINES_ENABLED=1` (env) albo `"headlinesEnabled": true` w `config.json`.

Zero zależności — wymaga Node 18+.

## Źródła danych

### Kalendarz makro (📅・wydarzenia)
1. **TradingView economic calendar** (główne) — stabilne, zawiera też odczyty `actual`.
2. **Forex Factory mirror** (`nfs.faireconomy.media`, best-effort) — uzupełnienie (np. mowy Fed, których TV czasem nie ma). FF ma agresywny rate limit, więc używamy osobnego cache (`ff-cache.json`, domyślnie 6 h) i traktujemy jako dodatek.

Domyślnie tylko **USA** (`COUNTRIES=["US"]`). Można zmienić w `config.json`: `"countries": ["US","CA",...]`.
Odrzucany szum: aukcje bonów, NOPA, „reserve assets" itp.

### Nagłe newsy (🚨・alerty) — wyłączone
Poniższy opis dotyczy trybu po włączeniu (`HEADLINES_ENABLED=1`). Domyślnie strumień nie działa.
- Źródła RSS (domyślnie): CNBC (US Top News, World) + MarketWatch (Realtime Headlines, Top Stories).
- Filtr słów-kluczowych (opcja C), dopasowanie po tytule i opisie (wyrazy całe / frazy): `fed, fomc, powell, warsh, trump, white house, tariff, tariffs, cpi, pce, inflation, jobs, nfp, payrolls, unemployment, recession, gdp, retail sales, oil, yields, treasury, dollar, rate cut, rate hike, sanctions, shutdown, war`.
- Deduplikacja (guid/link/tytuł) + pamięć w `state.json`; brane pod uwagę tylko świeże wpisy (domyślnie 6 h) i limit na przebieg (anty-spam).
- Uwaga: posty z Truth Social nie mają stabilnego oficjalnego RSS — trafiają, gdy pojawią się jako nagłówek w źródłach RSS (zwykle z opóźnieniem). Zakładka „News” na Forex Factory nie jest automatyzowalna (Cloudflare).

## Pliki

| Plik | Rola |
|---|---|
| `news.js` | cały automat (kalendarz + nagłówki) |
| `config.json` | webhooki/konfiguracja — **lokalnie**, w `.gitignore` (sekrety) |
| `state.json` | stan: wysłany digest, alerty makro i wysłane nagłówki (deduplikacja) |
| `feed-cache.json` | cache scalonego kalendarza (TV+FF) |
| `ff-cache.json` | cache Forex Factory (best-effort, w `.gitignore`) |
| `.github/workflows/news.yml` | GitHub Actions (cron co 10 min) |

## Konfiguracja

`config.json` (lokalnie, nie commitować):
```json
{
  "webhookKalendarz": "https://discord.com/api/webhooks/... (📅・wydarzenia)",
  "webhookAlerty": "https://discord.com/api/webhooks/... (🚨・alerty, opcjonalny)",
  "headlinesEnabled": false
}
```

Na GitHub Actions ustaw sekrety repo: `WEBHOOK_KALENDARZ`, `WEBHOOK_ALERTY` (mają pierwszeństwo przed plikiem). Można nadpisać: `countries`, `headlineFeeds`, `headlinesEnabled`.

## Uruchamianie

```bash
node news.js auto                          # produkcja: digest + alerty makro (nagłówki wyłączone)
node news.js digest                        # wymuś digest teraz
node news.js digest --dry --date=2026-11-16
node news.js alerts                        # tylko alerty makro "30 min przed"
node news.js alerts --demo                 # przykładowy alert makro (na sucho/--dry)
node news.js headlines                     # nagłe newsy (wymaga HEADLINES_ENABLED=1)
node news.js headlines --dry               # podgląd wykrytych nagłówków (bez wysyłki)
```
**Weekendy:** w soboty i niedziele (czas PL) digest i alerty makro są pomijane (rynki zamknięte). Nagłówki RSS są wyłączone niezależnie od dnia. Aby wymusić wysyłkę w weekend, użyj `--force`.

Flagi: `--dry` (bez wysyłki), `--fresh` (pomiń cache kalendarza), `--force` (wymuś wysyłkę w weekend).

## GitHub Actions

Workflow `.github/workflows/news.yml` uruchamia `node news.js auto` i commituje `state.json`/`feed-cache.json` (deduplikacja i pamięć wysłanych pozycji). `ff-cache.json` nie jest commitowany.

> **Ważne (03.12–09.12.2026):** wbudowany `schedule` GitHuba jest zawodny — zamiast co 10 min odpalał się 3–4× dziennie, więc digest trafiał na kanał dopiero około 17:00. Rozwiązanie: zewnętrzny cron wywołujący `workflow_dispatch` (startuje od razu). `schedule` zostaje jako awaryjny fallback — deduplikacja w `state.json` i `concurrency` chronią przed duplikatami.

### cron-job.org → workflow_dispatch

1. GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens* → nowy token:
   - Repository access: **Only select repositories → `kajzer170/msnr-news`**
   - Permissions → Repository permissions → **Actions: Read and write** (reszta bez zmian)
   - Krótki termin ważności (np. 90 dni) i zapisz token.
2. cron-job.org → *Create cronjob*:
   - URL: `https://api.github.com/repos/kajzer170/msnr-news/actions/workflows/news.yml/dispatches`
   - Method: **POST**
   - Headers:
     - `Authorization: Bearer <TOKEN>`
     - `Accept: application/vnd.github+json`
     - `X-GitHub-Api-Version: 2022-11-28`
     - `Content-Type: application/json`
   - Body: `{"ref":"master"}`
   - Schedule: **every 10 minutes**, timezone `Europe/Warsaw`
   - Sukces = HTTP **204** (GitHub nie zwraca treści).
3. Sprawdzenie: w GitHub → Actions powinien pojawić się run ze źródłem `workflow_dispatch` w ciągu kilku sekund.

```bash
gh workflow run news.yml   # ręcznie
```

