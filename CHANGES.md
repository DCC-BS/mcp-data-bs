# Änderungsübersicht — mcp-data-bs

## Branch `main` (30.12.2026)

Anlass: Das Modell liess `limit` weg, und das Explore-API liefert dann eigenmächtig nur die ersten 10 Zeilen eines Datensatzes. Auf die Rückfrage «Gibt es mehr Resultate?» antwortete es «Nein», obwohl `total_count` und `next_offset` im Ergebnis standen.

| Änderung | Warum |
|---|---|
| `get_records`: Default-`limit` 10 → 100 (API-Maximum pro Seite; mit `group_by` bis 20000) | Ohne explizites `limit` kam nur die erste 10er-Seite; Datensätze unter 100 Zeilen kommen jetzt in einem Aufruf komplett |
| `get_records` und `get_datasets`: `hint`, sobald `next_offset` gesetzt ist («mehr vorhanden … weiterblättern, bis null») | `total_count`/`next_offset` wurden ignoriert; ein Hinweis im Ergebnis selbst verhindert das «Nein, keine weiteren» |
| Tool-Beschreibung `get_records` und Server-`instructions`: `limit` immer angeben, weiterblättern, bis `next_offset` null ist | Die Anweisung liegt dem Modell bei jedem Aufruf vor, auch wenn es die Parameter selbst wählt |

Nicht abwärtskompatibel ist nichts: Seiten werden grösser (100 statt 10 Zeilen, weiter durch das 12'000-Zeichen-Budget begrenzt), die Struktur bleibt gleich. Tests: 5 neue.

---

## Branch `feat/citable-facets-and-labels` (21.10.2026)

Anlass: Citation-Badges in Bebbi Bot (Open WebUI). Der Client macht jedes Ergebnis-Item mit `url` zur Quelle `[n]` und braucht dafür einen kurzen Namen. Facetten-Werte hatten keine URL, also bekamen Antworten wie «Das Statistische Amt publiziert 94 Datensätze» keine Quelle, und das Modell setzte trotzdem Quellennummern ohne Badge. Der Client baute die Facetten-URLs und die Labels bisher selbst.

| Änderung | Warum |
|---|---|
| `citation_label` (`<Domain> · <Titel>`) in `get_datasets`, `get_dataset`, `get_records`, `export_dataset_url` | Kurzer, eindeutiger Name in der Quellenliste des Clients |
| `get_facets`: pro Wert `url` (Katalog gefiltert auf den Wert, `?refine.<facet>=<wert>`) und `citation_label`; ohne `facet` zusätzlich `url` und `citation_label` pro Facette | Eine Zahl aus den Facetten wird zitierbar und führt auf die passende Datensatzliste |
| `get_facets`: Werte nach `count` absteigend sortiert, bevor gekappt wird | Das Portal liefert alphabetisch; ohne `facet` (30 Werte) fiel z. B. das Statistische Amt (94 Datensätze) weg |
| Kurze `instructions` (566 Zeichen) an den Client: welches Werkzeug wofür, Jahresfelder als Text, `get_dataset` vor `get_records`; kein Zitierformat | Open WebUI hängt sie an jede Systemnachricht; bisher sendete der Server keine |

Nicht abwärtskompatibel ist nichts: neue Felder, gleiche Struktur. Clients, die die Werte von `get_facets` in Originalreihenfolge erwarten, sehen sie jetzt nach Anzahl sortiert. Tests: 5 neue, ein bestehender Facetten-Test um die neuen Felder ergänzt.

---

## Branch `feat/agent-citable-results` (09.10.2026)

Anlass: Der Deep-Research-Agent macht jedes Ergebnis mit URL-Feld zur zitierbaren Quelle (Titel aus `title`, Datum aus `modified`). Ergebnisse von `get_records` hatten keinen Titel und kein Datum, grosse Antworten sprengten das Kontextfenster von Gemma-4-31B.

| Änderung | Warum |
|---|---|
| `get_records` liefert `dataset_id`, `url`, `title`, `modified` auf oberster Ebene; Titel/Stand aus dem Katalog (ein zusätzlicher, schlanker Request, 1 h In-Memory-Cache); Fehler beim Lookup lassen den Aufruf nicht scheitern (dann fehlen `title`/`modified`) | Jedes Ergebnis ist allein zitierbar |
| `export_dataset_url` gibt jetzt ein Objekt zurück: `download_url`, `format`, `dataset_id`, `url`, `title`, `modified` (**nicht abwärtskompatibel**: vorher reiner String) | Export-Link mit Datensatzseite zum Zitieren |
| `get_dataset`: Felder mit `label`, `description` (max. 200 Zeichen) und `unit` (falls das Portal eine Einheit liefert, z. B. `μg/m3`) | Das Modell wählt Felder und Aggregationen korrekt |
| `next_offset` in `get_datasets` und `get_records` (null = letzte Seite) | Modell kann sauber blättern |
| `get_records`: Zeilen auf ca. 12'000 Zeichen begrenzt, `truncated: true` plus `hint` (select/group_by/limit) | Kontext des Modells schonen |
| `get_facets` ohne Namen: max. 30 Werte pro Facet, `total_values` angegeben; mit Namen max. 100 | Kein Dump aller Facetten |
| Tool-Beschreibungen neu: 1–3 Sätze, Hinweise: erst `get_dataset`, Jahresfelder oft Text (`group_by`/`order_by`/`in (...)` statt `>=`), semantisch für Themen, lexikalisch für exakte Namen; Parameter-Doku gekürzt | Weniger Tokens pro Aufruf, weniger Fehlbedienung |

`/mcp`, `/healthz` und die OpenAPI-/Docs-Seite sind unverändert. Tests: 14 neue, bestehende Export-Tests an das neue Rückgabeformat angepasst.

---

## Branch `feat/agent-friendly-results` (09.10.2026, unkommittiert)

Anlass: Auswertung des Deep-Research-Agenten (deep-research-evaluation, Focus-Engine). Gemma-4-31B
scheiterte an `get_records`, weil der Server nur „Error executing tool get_records“ meldete.

| Änderung | Warum |
|---|---|
| API-Fehler als `ToolError` mit der Meldung des Portals (z. B. `IncompatibleTypesInComparisonFilter: …`), Timeouts und Netzfehler ebenso | Das Modell sieht den Grund und korrigiert die Abfrage selbst. Andere Exceptions erreichen den Client nur als „Error executing tool …“. |
| `url` (Datensatzseite `https://data.bs.ch/explore/dataset/<id>/`) in `get_datasets`, `get_dataset`, `get_records`; `dataset_id` in `get_records` | Zitierbare, öffentliche Quelle pro Ergebnis statt MCP-Endpunkt |
| Beschreibung in Trefferlisten auf 400 Zeichen gekürzt (`get_dataset` liefert sie ganz) | 8 Treffer brauchten 7'500 Zeichen, meist Beschreibung |
| Docstring `get_records`: Jahresfelder sind oft Text, `jahr >= '2016'` schlägt fehl | Häufigster Fehler des Agenten |

Tests: 2 neue (`test_results_carry_dataset_url`, `test_api_error_message_reaches_the_model`).

---

Stand: 08.10.2026 · Basis: `c465b1f` (Merge branch `feat/hostable-mcp-and-skills`)
Alle Änderungen liegen **unkommitted** im Working Directory.

## Geänderte Dateien

| Datei | Änderung |
|---|---|
| `main.py` | MCP 2.x-Migration, Middleware, Status-Seite, Docstring-Verbesserungen |
| `api_docs.py` | **neu** — OpenAPI-3.1-Generator + Swagger-UI-Seite |
| `tests/test_http.py` | 6 neue Tests (HTTP-Endpunkte, Accept-Fallback, Spec) |
| `tests/test_tools.py` | Test an Feld-Capability-Flags angepasst |
| `uv.lock` | Upgrade aller Dependencies (2 Majors) |
| `README.md` | Copy-Paste-Client-Snippets, API-Reference-, Hosting-Doku |

---

## 1. MCP-Endpunkt auf `/mcp` verschoben

- `main.py`: `streamable_http_path` von `/` → `/mcp`.
- Begründung: Ein bloßes `GET /` mit `text/event-stream` (idle SSE-Stream) lies
  Clients wie `agy` ("serverUrl") auf einen traditionellen SSE-Handshake
  warten und blockieren.

## 2. Abhängigkeiten aktualisiert (`uv lock --upgrade`)

Kein Age-Gate konfiguriert → neueste Versionen genommen.

| Paket | Vorher | Nachher |
|---|---|---|
| **mcp** (Major!) | 1.26.0 | **2.3.0** |
| **starlette** (Major!) | 0.52.1 | **1.7.0** |
| uvicorn | 0.53.0 | 0.54.0 |
| ruff (dev) | 0.16.8 | 0.16.10 |

Dazu transitive Updates (rich 15, sse-starlette 3.5, typer 0.27, rpds-py,
truststore, …).

**Migration wegen mcp 2.x (brechende Änderungen):**

- `from mcp.server.fastmcp import FastMCP` →
  `from mcp.server.mcpserver import MCPServer` (FastMCP wirft in 2.x explizit
  einen `ModuleNotFoundError` mit Migrationshinweis).
- Transport-Einstellungen (`stateless_http`, `streamable_http_path`,
  `transport_security`) stehen nicht mehr im Konstruktor, sondern werden an
  `streamable_http_app(**MCP_HTTP_SETTINGS)` übergeben (zentral in
  `MCP_HTTP_SETTINGS` in `main.py`).
- Session-Manager liegt nun am Lowlevel-Server
  (`mcp._lowlevel_server._session_manager`) — Test-Reset in
  `tests/test_http.py::_app` entsprechend angepasst.

## 3. Accept-Header-Falle (HTTP 400/406) entschärft

`RelaxedAcceptHeaderMiddleware` (`main.py`) — registriert via
`app.add_middleware(...)` in `create_http_app()`:

- Rewritten bei **POST**: `Accept: application/json`, `*/*` oder fehlender
  `application/json`-Anteil → `application/json, text/event-stream`,
  bevor der Transport validiert (der warf sonst 406).
- Gegenüber der Vorlage (User-Snippet) gehärtet: deckt auch `*/*`-only und
  fehlendes `application/json` ab.
- Livetest: `Accept: application/json` → **200**, `Accept: */*` → **200**
  (vorher 406), strikter Header unverändert funktionsfähig.

Damit sind einfache JSON-RPC-POST-Clients ohne Anpassung kompatibel.

## 4. `GET /` statt idle SSE-Stream

- Neue Route `GET /` (`main.py::_index`) liefert eine JSON-Status-Seite:
  `{"server": ..., "status": "ok", "transport": "mcp-streamable-http",
  "endpoints": {mcp, health, openapi, docs}}`.
- Verhindert, dass SSE-erwartende Clients beim Root-GET auf einen
  Handshake blockieren, der nie kommt (`event: endpoint` wurde nie gesendet).
- Kein separater Legacy-`/sse`-Endpunkt; falls ein Client (z. B. `agy`)
  weiterhin Probleme macht, ist das der nächste Schritt.

## 5. OpenAPI-Dokumentation mit gerendertem Swagger-UI

Neu: `api_docs.py`, verdrahtet in `create_http_app()`:

- `GET /docs` — Swagger UI (Assets vom unpkg-CDN im HTML); jede Ansicht ist
  per *Try it out* gegen den laufenden Server ausführbar.
- `GET /openapi.json` — rohe **OpenAPI 3.1**-Spec.
- Spec wird **zur Laufzeit aus der live MCP-Tool-Registry generiert**
  (`mcp._tool_manager.list_tools()`): Schemas, Beschreibungen und Beispiele
  leiten sich aus den `@mcp.tool`-Definitionen ab — neue Tools erscheinen
  automatisch, kein Drift.
- Da MCP ein einzelner JSON-RPC-Endpunkt ist, ist jedes Tool als
  Request-Schema modelliert (`GetDatasetsRequest`, `ToolsListRequest`, …),
  aufgelistet im `oneOf` des Request-Bodies → Swagger zeigt pro Tool ein
  fertiges Beispiel.
- Dokumentiert sind alle Pfade: `POST /mcp` (JSON-RPC, SSE-Antworten,
  `Accept`/`mcp-protocol-version`-Header, stateless — kein
  `initialize`-Handshake nötig), `GET /healthz` (Liveness), `GET /` (Service-Info).
- Validiert mit `openapi-spec-validator` gegen den OpenAPI-3.1-Schema-Metastandard.
- Beispiel-Executions getestet: `get_dataset(100113)` lieferte
  „Feinstaubmessungen auf BVB-Trams“ live.

## 6. Tool-Design & LLM-Prompting

### 6a. ODSQL-Suchhinweise in Docstrings (`get_records`, `get_datasets`)

Vorher gegen die Live-API verifiziert (`100311`, `100113`):

- `search()` tokenisiert und matcht **Teilwörter**: `search("Geschä")` → 519
  Treffer (inkl. „Geschäft“) → Teilwort-Treffer wie „Hitzkirch“ bei
  `search("Hitze")` sind systemisch.
- **Phrasensuche**: `search("öffentliche Frage")` → 1 Treffer (exakt).
- **Boolesche Operatoren**: `search("Verkehr") AND NOT search("Tram")` → 503,
  mit OR → 812.
- **`LIKE` mit `%`-Wildcards** als präzise Alternative (case-insensitive):
  `titel_ges LIKE "verkehr%"` → 34 statt Volltext-528.
- Randfall: `100113` hat keine Textfelder → `search()` liefert dort immer 0;
  numerische Vergleiche (`pm25 > 10`) oder `refine` sind der richtige Weg.

Umgesetzt:

- `get_records`-Docstring: neuer Abschnitt „ODSQL search notes for `where`“
  (Teilwort-Falle, Phrasensuche, AND/OR/NOT, `=`/`LIKE`-Vergleiche, Verweis
  auf `refine` + `get_facets` für exakte Werte).
- `get_datasets`-Docstring: gleiche Hinweise auf Catalog-Ebene inkl. des
  `Hitze`→`Hitzkirch`-Beispiels; Empfehlung „prefer refine over search, wenn
  der exakte Begriff bekannt ist“.

### 6b. Kompaktes Schema mit Capability-Flags in `get_dataset`

- API liefert pro Feld `annotations` mit `facet`, `sortable`, `disjunctive`,
  `timerangeFilter`.
- `get_dataset` gibt jetzt pro Feld `{name, type}` plus **nur gesetzte** Flags
  zurück: `sortable` (für `order_by`), `facet` (für `refine`/`exclude`),
  `disjunctive`, `timerange_filter`. Fehlendes Flag = nicht unterstützt
  (dokumentiert im Docstring).
- Beispiel `100311` (30 Spalten): 16× `facet: true`, 28× `sortable`.
- Kosten: ca. +1 KB pro Call — bewusst schlank (keine Labels/Beschreibungen);
  verhindert Halluzinationen bei `where`/`order_by`-Parametern.
- Docstring beschreibt die Semantik und mahnt, Flags statt Feldnamen zu raten.

## 7. README: Copy-Paste-Snippets für gängige Clients

Abschnitt „Connecting clients“ neu gegliedert, führt jetzt mit Schnellstart:

- **Antigravity CLI (`agy`)**:
  `agy mcp add --env DATA_PORTAL_DOMAIN=data.bs.ch databs -- uvx --from git+https://github.com/DCC-BS/mcp-data-bs data-bs-mcp`
- **Claude Desktop / Cursor**: gemeinsames `mcpServers`-JSON (`uvx` + `env`
  mit `DATA_PORTAL_DOMAIN`), inkl. Config-Pfaden.
- **OpenWebUI / ChatGPT**: konkrete Schritte (Settings → Tools bzw.
  Connectors) mit `https://mcp.data.bs.ch/mcp` und Verweis auf `/docs`.
- **Weitere Clients** (opencode, uvx) in Unterabschnitt verschoben; uvx-Snippet
  korrigiert — setzt jetzt `DATA_PORTAL_DOMAIN` (fehlte zuvor).
- `uvx`-Auflösung vom GitHub-Repo live getestet (`Installed 40 packages`).
  ⚠ Hostname `mcp.data.bs.ch` ist angenommen — vor Merge verifizieren.

## Verifikation (alles grün)

- `mise run test:unit` → **13 Tests bestanden** (6 neue in `test_http.py`,
  1 erweitert in `test_tools.py`).
- `mise run check` → ruff format + ruff check sauber.
- OpenAPI-3.1-Validierung bestanden.
- Live-Smoke gegen `data.bs.ch`: Status-Seite `/`, `/healthz`, relaxter
  Accept-Header (200), strikter Header + `tools/call` (echte Daten),
  `get_dataset("100311")` mit Flags.
- `import main` ohne HTTP: ok.

## Offene Punkte / Hinweise

- Alle Änderungen **nicht committed** (8 Dateien, siehe Tabelle oben).
- Hostname `mcp.data.bs.ch` in README-Client-Snippets angenommen; ggf.
  an den realen Produktions-Hostnamen anpassen.
- `agy`-Syntax nicht lokal prüfbar (CLI nicht installiert) — Muster folgt der
  User-Vorlage.
- Legacy-`/sse`-Endpunkt bewusst nicht implementiert; nur nachziehen, wenn
  konkrete Clients damit Probleme haben.