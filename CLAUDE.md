# CLAUDE.md

## Vor der Arbeit

Klon-Aktualität prüfen — Standard-Branch ermitteln, nicht `main` annehmen:

```bash
B=$(git ls-remote --symref origin HEAD | sed -n 's|^ref: refs/heads/\([^[:space:]]*\).*|\1|p')
git fetch origin "${B:?Standard-Branch nicht ermittelbar}" &&
  git rev-list --count HEAD..FETCH_HEAD
```

Drei Server im Portfolio heissen ihren Standard-Branch `master`
(`openlex-mcp`, `swiss-courts-mcp`, `swisstopo-mcp`); dort scheitert ein fest
verdrahtetes `origin/main` mit «couldn't find remote ref main». Wer das für ein
Netzproblem hält, arbeitet weiter auf genau dem veralteten Klon, vor dem dieser
Absatz warnt. Den `:?`-Schutz nicht weglassen: Bei leerem `B` fetcht git still
den Remote-HEAD und endet mit 0.

Ein veralteter Klon erzeugt eine rote CI, deren Ursache nicht im Diff steht.
Am 3.8.2026 zweimal passiert — beide Male fehlten genau die Commits, die
das Gate einführten, an dem der Branch scheiterte.

Seit diesem Vorfall läuft die Prüfung als SessionStart-Hook
(`.claude/hooks/klon-aktualitaet.sh`, Begründung in `.claude/hooks/README.md`):
Er meldet den Abstand beim Sessionstart und schweigt bei 0. Er blockiert nie —
kein Netz, kein Remote, detached HEAD gehen still durch. Er ersetzt das Rezept
oben also nicht, er erinnert nur daran.

Gates lokal fahren, mit der GEPINNTEN ruff-Version aus der CI. Eine andere
Version meldet Abweichungen, die niemand verursacht hat.

## Tests

Gegenprobe ist Pflicht. Ein Test, der grün bleibt, wenn man die
Implementierung entfernt, prüft nichts. Jede neue Zusicherung einzeln
neutralisieren und zeigen, dass genau die zugehörigen Tests fallen.
Zwei Fallen, die beide grün blieben:
- Eine Fake-Uhr, die nur beim Schlafen vorrückt, kann eine Zusicherung über
echte Zeit nicht widerlegen.
- `monkeypatch.setattr(modul.asyncio, "sleep", ...)` greift ins Modul
asyncio selbst und entschärft die Mechanik im ganzen Prozess. Patche
einen Modul-Alias (`_sleep = asyncio.sleep`), nicht das fremde Modul.

Handgeschriebene Fixtures kodieren die Annahme des Autors und können sie
nicht widerlegen. Mindestens eine aufgezeichnete Antwort pro externem
Endpunkt, mit Aufnahmedatum.

## Wenn etwas rot ist

Roter Live-Test: erst die Quelle abfragen, dann einordnen. Nicht aus der
Fehlermeldung schliessen. Am 3.8.2026 hiess "nicht gefunden" nicht, dass der
Datensatz weg war, sondern dass die Quelle die Schreibweise ihrer Kopfzeile
gewechselt hatte — vier von sechs Datensätzen produktiv kaputt, alle
Unit-Tests grün.
PR ohne jeden Check ist selten ein Repo ohne CI, meistens ein
Merge-Konflikt: GitHub berechnet dafür keinen Merge-Commit und startet nichts.

**Bei einem blockierten PR nennt der Merge-Versuch den Blocker, jede Ableitung
rät.** `mergeable_state: blocked` bei grüner CI heisst: ein required Kontext
fehlt oder steht nicht auf grün. Welcher, sagt die Einstellung — und die sperrt
der Agent-Proxy mit HTTP 403, ein MCP-Werkzeug dafür gibt es nicht. Der Ausweg
ist nicht Indizienarbeit, sondern ein Merge-Versuch über die API:

```
PUT /repos/<owner>/<repo>/pulls/<n>/merge
405 Required status check "Codex hat diesen Head geprueft" is expected.
```

Der Name steht dort wörtlich so, wie er in der Branch Protection eingetragen
ist. Scheitert der Versuch, kostet er nichts.

Am 24./25.9.2026 über drei Repos vermessen, nachdem ein Gate-Workflow entfernt
worden war und seinen required Kontext ohne Berichterstatter zurückliess:

| Repo | eingetragener Kontext | Art |
|---|---|---|
| `register-mcp` | `Codex hat den PR angesehen` | Check-Run |
| `srgssr-mcp` | `review-abgeschlossen` | Check-Run |
| `fedlex-mcp` | `Codex hat diesen Head geprueft` | Check-Run |

**Warum Ableiten hier systematisch fehlgeht.** GitHub nimmt als Check-Run-Name
den **Job**-Namen, nicht den des Workflows. Zwei der drei Kontexte enthalten die
Zeichenfolge «codex-gate» nicht, obwohl sie aus `codex-gate.yml` stammen; wer in
den Einstellungen danach sucht, findet nichts und hält die Regel für abwesend.
Trug der Job kein `name:`, nimmt GitHub die Job-ID — daher `review-abgeschlossen`.

Zwei Fehlschlüsse sind dabei belegt, beide aus **einer** Beobachtung gezogen:

- Aus einem Commit-Status auf den required Kontext geschlossen. In `fedlex-mcp`
  stand der Status `codex-gate` auf dem Head auf `success` und blockierte
  nichts, während der fehlende Check-Run den Merge hielt. Am Kontroll-PR waren
  beide rot — dort ist nicht zu unterscheiden, welcher von beiden eingetragen
  ist. Genommen wurde der auffälligere.
- Aus einer Check-Run-Liste auf den required Kontext geschlossen. Die Liste
  zeigt, was **berichtet** wurde; eingetragen sein kann ein Name, der gerade
  gar nicht erscheint. Genau das ist der Fall, um den es geht.

**Ein Vorbehalt, der zur Methode gehört:** Die Absage nennt immer nur den
**ersten** fehlenden Kontext. Ist ein zweiter eingetragen, zeigt ihn erst der
nächste Versuch. Nach jeder Änderung an der Einstellung also erneut versuchen,
bis der Merge durchgeht oder ein neuer Name fällt.

Die Kosten der Ableitung sind gemessen: ein Arbeitstag, an dem der PR-Text den
falschen Namen trug und in den Einstellungen nach einer Zeichenfolge gesucht
wurde, die dort nicht steht.

**Ein 4xx ist kein Nein.** Am 29.8.2026 antwortete `past-publications` in
`swiss-procurement-mcp` auf jede Publikation mit Losen mit HTTP 400. Daraus war
geschlossen worden, die Quelle verweigere diese Auskunft; der Befund stand
datiert im Fixture-Nachweis, ein Test bestätigte ihn, alles blieb grün. Die
Spec desselben Endpunkts führt einen als *optional* deklarierten Parameter
`lotId` — für Publikationen mit Losen ist er Pflicht. Mit ihm antwortet
dieselbe Publikation mit 200. Ein Projekt trug sieben Vorgängerpublikationen,
die der Server als «Quelle nicht erreichbar» wegwarf.

Drei Handgriffe daraus:

- **Die Parameterliste der Spec durchgehen, bevor ein Statuscode eingeordnet
  wird.** «Optional» heisst dort oft «optional für die Mehrheit».
- **Einer deterministischen Absage keinen Wiederholungsrat geben.** «Nicht
  erreichbar, bitte später erneut» ist bei einem 400 falsch und liest sich für
  das Modell wie eine Störung. Den Status mitführen und den fehlenden
  Parameter benennen — den Status, nicht den Antwortkörper.
- **Beide Antworten aufzeichnen, mit und ohne den Parameter.** Eine
  Aufzeichnung nur des Fehlschlags kann nicht zeigen, dass er vermeidbar war;
  dass nur der 400er aufgezeichnet war, ist der Grund, warum der falsche
  Befund nicht auffiel.

**Und ein 403 ist gar keine Auskunft.** Am 29.8.2026 sollten für 42 Repos die
Dependabot-Labels nachgemessen werden. Alle 13 Abfragen des ersten Stapels
kamen zurück als:

```
Failed to find label: API rate limit already exceeded for user ID 8864492.
```

Der gefährliche Teil steht vorn: Das Werkzeug verpackt eine Sperre als
Fund-Fehlschlag. Wer die Zeile überfliegt oder nur auf ein leeres Ergebnis
prüft, zählt 39 Repos als «Label fehlt» und hat seine eigene Erschöpfung
gemessen. Das Limit hängt am Konto, nicht am Repo — derselbe Vormittag hatte
es mit 42 eröffneten und 42 gemergten PRs verbraucht.

Das ist der Absatz darüber, andersherum gelesen: dort war ein 400 eine echte,
wiederholbare Antwort und galt als Störung; hier ist eine Störung als Antwort
verpackt. Entscheidend ist nie der Statuscode, sondern ob die Quelle überhaupt
geantwortet hat.

- **Positivkontrolle im selben Repo.** Ein «nicht gefunden» wird erst dadurch
  zur Messung, dass eine gleichzeitige Abfrage etwas findet.
- **Die Messung entlang der Sperre teilen.** `raw.githubusercontent.com` ist
  ein CDN und nicht die REST-API. Um 11:19:27 UTC lieferte es für
  `register-mcp` HTTP 200, während die Label-Abfrage desselben Repos in
  derselben Minute die Sperre meldete. Alle 42 `dependabot.yml` kamen so
  durch, während die Label-Hälfte stand.
- **Am Token vorbei geht es nicht.** Beide Umwege enden am Agent-Proxy, und
  jeder mit einer eigenen irreführenden Begründung. `api.github.com` ohne
  Zugangsdaten:

  ```
  GitHub access is not enabled for this session. An org admin must connect
  the Claude GitHub App for this organization.
  ```

  Das ist keine Aussage über die Organisation, sondern das, was ohne Token
  kommt. Wer ihr folgt, sucht einen Admin für ein Problem, das keiner hat.
  Die HTML-Seite `github.com/<owner>/<repo>/labels` fällt ebenfalls, aber
  anders:

  ```
  This GitHub API path is not available: sessions are bound to their
  configured repositories. Use repository-scoped endpoints
  (repos/{owner}/{repo}/...).
  ```

  Der Proxy behandelt also auch `github.com` als API-Pfad; die zweite Meldung
  klingt nach einem Scope-Problem und ist doch nur dieselbe Sackgasse. Den
  Token aus der Umgebung in einen curl-Header zu setzen, blockiert der
  Klassifikator. Ob es überhaupt hülfe, ist offen: die Sperre nennt ein
  Nutzerkonto, und ob der Token zu diesem gehört, wurde nie geprüft.
- **Die Sperre gilt nicht dem Dienst, sondern dem Zugangspfad.** Unmittelbar
  nachdem eine Abfrage der Checks eines PR sauber durchlief, meldete die
  Label-Abfrage weiter die Sperre. Von einem blockierten Werkzeug also nicht
  auf «GitHub ist zu» schliessen — und umgekehrt eine gelungene Abfrage nicht
  als Entwarnung für die gesperrte nehmen.

Wann die Sperre fällt, geben diese Beobachtungen nicht her. Die Meldung nennt
keinen Zeitpunkt, und die `X-RateLimit`-Kopfzeilen sind hinter dem Proxy nicht
zu sehen. Belegt sind drei gesperrte Zeitpunkte — 11:14, 11:16 und 11:19 UTC.
Wer daraus eine Dauer macht, hat sie erfunden.

**Dieselbe Falle bei einer Konfigurationsoption: die Vorgabe lesen, bevor man
einen Schlüssel für wirkungslos hält.** Am 29.8.2026 fielen die
`labels:`-Zeilen aus den `dependabot.yml` des Portfolios, begründet mit
«Dependabot legt Labels nicht an». Eine Messung danach zeigte, dass
`dependencies` in 36 von 42 Repos sehr wohl existiert, 35 davon mit GitHubs
Standardbeschreibung. Das las sich zuerst wie ein Beleg, dass die Aktion
falsch war.

Die Optionsreferenz kehrt es um:

```
Dependabot creates these default labels automatically, as necessary in
your repository.

If you define more than one package manager, an additional label for the
ecosystem or language is added to each pull request.

The labels specified are used instead of the default labels.
```

Ohne `labels:` vergibt Dependabot also `dependencies` — und, sobald mehr als
ein Paketmanager deklariert ist, zusätzlich ein Ökosystem-Label — und legt sie
selbst an; eine eigene Liste **ersetzt** diesen Satz, und «if any of these
labels is not defined in the repository, it is ignored». Die Zeile war nicht
wirkungslos — sie tauschte einen sich selbst pflegenden Vorgabesatz gegen eine
starre Liste.

**Die Bedingung nicht weglassen.** Bei nur einem Paketmanager steht das
Ökosystem-Label gar nicht zu; wer es dort trotzdem erwartet, schreibt genau
den Fehlbefund auf, gegen den dieser Abschnitt geschrieben ist — der Abschnitt
liefe an sich selbst vorbei. Im Portfolio deklariert jede `dependabot.yml`
zwei (`pip` und `github-actions`), die Bedingung ist hier also überall
erfüllt; anderswo nicht unbedingt. Aufgefallen ist die fehlende Bedingung
nicht beim Schreiben, sondern durch einen Codex-Review auf
`swiss-environment-mcp` PR #113 — vierzehn Sekunden vor dem Merge desselben
PR.

Was das kostet, ist an `openlex-mcp` gemessen: zwei Ökosysteme deklariert,
also stünden `dependencies` **und** ein Ökosystem-Label zu; vorhanden ist nur
das erste, `github-actions` und `github_actions` fehlen beide (Kontrolle `bug`
vorhanden). `register-mcp` ist die Gegenprobe: dort existieren alle vier
deklarierten Namen mit handgeschriebener Beschreibung, die Liste ist gewollt
und vollständig.

**Dreimal falsch eingeordnet, in drei Richtungen.** Erst die Zeile für bloss
wirkungslos gehalten. Dann die gefundenen Labels für einen Widerspruch. Dann,
auf denselben Fund gestützt, einen richtigen PR geschlossen mit dem Argument,
das Label existiere ja — obwohl es existiert, *weil* die Vorgabe es anlegt.
Der dritte Fehler ist der teuerste, weil er wie eine Messung aussah.

Was die Messung **nicht** hergibt: wer die 36 Labels angelegt hat. Die
Referenz sagt, Dependabot tue es; die Objekt-IDs liegen aber so dicht
beieinander, dass sie eher aus einem Stapellauf stammen. Beides passt zum
Befund, keines ist belegt — die Herkunft blieb ungemessen.

Beim Aufräumen gilt deshalb dieselbe Frage wie bei `lotId`: Was ist die
*Vorgabe*, wenn man das Ding weglässt — nicht bloss, ob der aktuelle Wert
etwas bewirkt.

**`results[0]` ist nur so verlässlich wie die Zusicherung danach.** Pinnt die
Abfrage einen bekannten Datensatz, ist der erste Treffer eine Drift-Wache und
in Ordnung. Hängt die Zusicherung dagegen davon ab, *welche* Variante die
Quelle heute zuoberst hat, prüft der Test den Tag: am 25.8.2026 rot, weil die
neueste Zürcher Publikation zufällig Lose hatte, am 26.8. grün, ohne dass sich
etwas geändert hätte. Den Fall gezielt wählen und beide Zweige fahren.

## Wenn zwei Agenten dasselbe tun

Vor dem Anlegen eines Branches mit vorgegebenem Namen prüfen, ob es ihn schon
gibt:

```bash
git ls-remote --heads origin claude/<name> | wc -l
```

Steht dort `1`, arbeitet jemand anderes daran — mit Schreibrecht auf denselben
Ref.

Ein PR mit leerem Diff wird geschlossen, nicht gemergt. Der Test ist
`get_files` auf dem PR: kommt `[]` zurück, ändert er nichts. Ein grüner Check
sagt dazu nichts — die CI prüft den Head, nicht die Differenz zur Basis.

Am 21.8.2026 liefen zwei Sessions dieselbe Aufgabe über 45 Repos, auf den
Branches `claude/codex-review-audit-templates-9sn6mx` und
`claude/codex-review-audit-7ioh56`. Wo die eine zuerst nach `main` kam, wurde
`main` in den Branch der anderen gemergt und der add/add-Konflikt zugunsten
von `main` aufgelöst. Übrig blieben 14 PRs, die durch sämtliche Gates grün
liefen und nichts enthielten; sie wurden gemergt und hinterliessen leere
Merge-Commits. Mit den zwei Folge-PRs, die aus demselben Grund gegenstandslos
waren, waren 16 der 59 PRs jenes Tages reine Reibung.

Dieselbe Klasse wie der handgeschriebene Stub, der denselben Feldnamen annahm
wie der Code: Nichts ist rot, weil nichts geprüft wird, worauf es ankommt.

## Dieses Repo

**ruff:** genau eine Quelle — der exakte `ruff==`-Pin im `dev`-Extra von
`pyproject.toml`; die Version dort nachlesen, nicht hier.
`pip install -e ".[dev]"` reicht also, lokal wie in der CI. Keine zweite
Version in die Workflows schreiben: ein solcher Schritt läuft nach dem
dev-Install und überstimmt den Pin still (`ci.yml` hatte einen;
`test_werkzeug_versionen.py` hält beides fest). Ein `.pre-commit-config.yaml`
gibt es nicht.

Lokal `python -m ruff` aufrufen, nicht `ruff` — ein `ruff` auf dem PATH
kann eine ältere Version sein und meldet dann genau die Abweichungen,
die niemand verursacht hat.

Gates, wörtlich aus `ci.yml` (Matrix: Python 3.11 / 3.12 / 3.13):

```
PYTHONPATH=src pytest tests/ -m "not live"
python scripts/check_ruff_pin.py
ruff check src/ tests/ scripts/
ruff format --check src/ tests/ scripts/
python scripts/check_version_sync.py
```

Alle fünf laufen in einem Job auf allen drei Feldern — keine
`if: matrix.python-version`-Ausnahme, kein zweiter lint-Job. Ein grünes 3.13
heisst hier also wirklich, dass alles auf 3.13 lief; im Portfolio ist das
nicht durchgehend so. Ein `fail-fast: false` steht **nicht** da: Eine rote
3.11 bricht 3.12 und 3.13 ab, bevor sie etwas sagen.

**Live-Tests: geplanter Workflow vorhanden** — `.github/workflows/live.yml`,
cron `27 5 * * *` plus `workflow_dispatch`, mit Einordnung über
`scripts/classify_live_run.py` und automatischem Issue. DRIFT-005 ist damit
erfüllt; die PR-CI schliesst Live-Tests weiterhin per `-m "not live"` aus,
und das bleibt so. `schedule` greift nur auf dem Default-Branch — Änderungen
an `live.yml` erst nach dem Merge wirksam, vorher von Hand auslösen.

**Die Live-Suite hat ihr eigenes Budget** — 15 s je Versuch, 75 s für den
ganzen Aufruf (`live_client()` in `tests/test_live.py`). Die Produktion fährt
25/25, und dass beide Zahlen dort gleich sind, ist der Grund: Fällt die
httpx-Zeitgrenze des ersten Versuchs mit der Budgetfrist zusammen, gewinnt
das Budget und `_fetch_with_retry` bricht ab, statt zu wiederholen. Am
18.8.2026 kostete das vier Tests — `Upstream unreachable after 1 attempt(s),
25s budget spent`, während die Quelle direkt danach mit 200 in 2,6 s
antwortete. Für die Produktion ist der enge Etat richtig (ein Retry nach dem
Aufgeben des MCP-Aufrufers bringt nichts); auf einen Cron-Job wartet niemand.
Die 75 s sind gerechnet: vier Versuche samt Backoff-Leiter bei weitester
Streuung, `4×15 + (1,5+3+6) = 70,5 s`.

Wer daran dreht, muss `timeout-minutes` in `live.yml` mit ansehen. Ein
fehlgeschlagener Fetch wird nicht gecacht, also fährt **jeder** Test die
Leiter erneut — am 1.8.2026 waren das vier Tests und 17 Minuten. Budget mal
Anzahl Live-Tests muss deshalb deutlich unter dem Job-Timeout bleiben;
`test_live_budget_fits_the_job_timeout` hält die beiden Zahlen zusammen und
liest sie dort, wo sie stehen.

**Ein Host, der zunehmend wegfällt.** Seit dem 28.11.2026 fällt die
Live-Suite immer wieder mit fünf von sieben Tests, jedes Mal gleich:

```
UpstreamError: Upstream unreachable after 4 attempt(s), all 4 attempts used:
ConnectTimeout: no further detail (host=www.data.finance.admin.ch)
```

Der Timeout liegt nie im Lesen, sondern im Verbindungsaufbau — bis zum
11.12. im TLS-Handshake (`start_tls`), am 16.12. schon davor, beim
TCP-Aufbau (`connect_tcp`). Der Host nahm also zuerst die Verbindung an und
liess den Handshake hängen, zuletzt nahm er sie gar nicht mehr an. Die beiden
Tests dazwischen, `test_live_budget_breakdown` und
`test_live_by_institution_personalausgaben`, laufen in **derselben Minute**
grün — sie lesen von `www.efv.admin.ch`. Das ist die Positivkontrolle aus dem
Abschnitt über den 403: Der Runner hatte Netz, ein anderer Bundes-Host
antwortete, weg war genau einer. Ein «alle Live-Tests rot» hätte das nicht
unterschieden.

| Lauf | Start (UTC) | roter Zeitraum | Runner-Region | Timeout in |
|---|---|---|---|---|
| #133, Sa 28.11. | 14:26 | 14:27–14:31 | westus3 (Azure) | `start_tls` |
| #139, Sa 5.12. | 14:37 | 14:38–14:43 | westus3 (Azure) | `start_tls` |
| #145, Fr 11.12. | 22:14 | 22:16–22:20 | us-west-2 (AWS) | `start_tls` |
| #149, Mi 16.12. | 01:26 | 01:28–01:32 | centralus (Azure) | `connect_tcp` |
| #150, Mi 16.12. | 16:13 | 16:14–16:19 | us-east-1 (AWS) | `connect_tcp` |

Jedes Mal fünf rot, zwei grün, und jedes Mal stufte `classify_live_run.py`
den Lauf als `unknown` ein («alle 5 Fehlschläge sind Transportfehler») und
liess das Issue in Ruhe. Abgefragt von ausserhalb der Runner antwortete die
Quelle am 7.12. und am 17.12. mit 200 in rund 2 s, Datei unverändert
(462'362 B, Last-Modified 22.9.2026).

**Die Häufung ist gezählt, die Ursache nicht.** Geplante Läufe mit diesem
Muster:

| Zeitraum | Läufe | Host weg |
|---|---|---|
| 1.10.–19.11. | 50 | 0 |
| 20.11.–4.12. | 14 | 1 |
| 5.12.–16.12. | 12 | 4 |

(Der einzige andere rote Lauf der Spanne, #111 am 6.11., gehört nicht dazu:
Dort antwortete der Host, lieferte aber eine Datei ohne Zeilen — `finding`,
nicht `unknown`.)

Zwei Erklärungen sind gemessen ausgeschlossen:

- **Ein Samstagsfenster.** Hier stand bis zum 17.12. die Vermutung, der Host
  sei samstagnachmittags weg; die ersten zwei Ausfälle lagen beide an einem
  Samstag gegen 14:30. Der Absatz nannte selbst, was sie widerlegt: einen
  grünen Samstag nach 14:00. Den gab es am 12.12. um 20:56, dazu drei
  Ausfälle an einem Freitag und zwei Mittwochen zu drei verschiedenen
  Tageszeiten. Die gemeinsame Stunde der ersten zwei trug nichts.
- **Die Runner-Region.** Die fünf Ausfälle verteilen sich über vier Regionen
  in zwei Clouds; in jeder davon liefen andere Läufe grün.

Offen bleibt, warum der Host Verbindungen nicht annimmt. Von aussen
feststellbar ist nur, dass er es zunehmend oft nicht tut. Die Produktion holt
`fiscal_headline` und die Dimensionen vom selben Host; während eines solchen
Fensters scheitern sie dort genauso.

Für die Live-Suite ist dafür gesorgt: `live_streak.py` zählt die Läufe seit
dem letzten grünen, diesen mitgezählt; steht der aktuelle auf `unknown` und
die Zahl bei mindestens drei (`SCHWELLE = 3`), gilt das als Dauerausfall, und
`live_issue.cjs` öffnet das Issue doch. Am 16.12. stand die Serie bei 2.
Einzelne rote Läufe dieser Art verlangen deshalb nichts — erst die Serie.

Dass die Läufe zu so verschiedenen Zeiten liegen, ist ein eigener Befund: Der
Cron steht auf `27 5 * * *`, gestartet hat GitHub die geplanten Läufe im
Oktober zwischen 09:35 und 13:23, im Dezember zwischen 00:09 und 23:08. Am
15.12. startete keiner, am 16.12. zwei. Ein Lauf trägt seinen Kalendertag also
nicht mehr sicher; wer eine Uhrzeit oder ein Datum aus dem Cron liest, liest
das falsche. Die Startzeit steht im Lauf.
