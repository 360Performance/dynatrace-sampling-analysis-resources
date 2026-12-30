# sampling — ATM Trace-Sampling Produkt

Budget-Blick + Nachschärf-Empfehlungen für Adaptive Traffic Management
(Doku: https://docs.dynatrace.com/go/405014). Tenant-neutral; pro Tenant sind
nur die Ziel-CRs/Prio-Units als Parameter zu setzen.

## Kategorien

| Ordner | Ressourcen |
|---|---|
| `dashboards/` | `sampling-diagnosis.json` (Kunde: Budget/Verbrauch/Anteile/Historie + Fair-Share-Empfehlungstabelle inkl. `required_factor`). Parameterlos; das fruehere private Advisory-Dashboard ist (04.12.2026) mit dem Diagnose-Dashboard verschmolzen und wurde je Tenant per monaco-delete entfernt (alle drei Tenants per GET 404 verifiziert) |
| `workflows/` | `sampling-settings-snapshot.json` — täglich 06:15 Snapshot der Settings `builtin:trace.ingest.control` als BizEvents `de.360performance.settings.sampling`. Liest via `settingsObjectsClient.listSettingsObjects` (`@dynatrace-sdk/client-settings`), Scope-Namen via `monitoredEntitiesClient.getEntity`; alle Imports sind über `sdk-playground/` verifiziert (Issue #4) · `sampling-statistics-snapshot.json` — täglich 00:15: zieht per DQL (`queryExecutionClient`, client-query) den Verbrauch **aller** Host-Gruppen + Namespaces für den gestrigen Kalendertag im Volltag-Fenster (@d-Anker via ExecuteRequest-`timezone` auf Europe/Berlin — Live-Befund 03.12.: analysisTimeframe = Berliner Kalendertag) analog zur Kachel „Verbrauch je Einheit", aber ohne Top-25-Limit: `sample_window=full_day` (`from:-1d@d, to:@d`); Gesamtsummen/Anteile im Skript statt zweitem Spans-Scan (halbe Scan-Kosten, identische Rechenkette). Das Kernzeit-Fenster `core_6_19` (`from:-1d@d+6h, to:-1d@d+19h`) wird seit dem Rückbau am 27.12.2026 nicht mehr erzeugt: Der stündliche Snapshot ersetzt es (Thomas-Anweisung), die Historie bleibt im Bucket lesbar (Retention 1830 Tage). Je Einheit ein BizEvent `de.360performance.settings.sampling.statistics` inkl. `sampling_ratio` als Coverage-KPI; `sample_date` trägt das Datum der GESAMPTELTEN Daten (Berliner Kalendertag — der Lauf selbst ist erst 00:15 am Folgetag). Zusätzlich ein Request-Top-50 (Volltag) als BizEvent `de.360performance.settings.sampling.requests` (URL-Ebene analog Kachel „Top 20 Requests", Rangliste eingefroren — nach 10 Tagen Spans-Retention sonst unwiederbringlich; kein Buchführungs-Ereignis, Tagessummen bleiben bei den Statistik-Events). Seit 10.12. zusätzlich je Lauf: `de.360performance.settings.sampling.statistics.host` (VM-Hosts je Host-Gruppe, Kachel t3), `…statistics.service` (Services je ns × Service, Top 200, Kachel t4) und `…statistics.hourly` (Capture-Rate-Trend je ns × Stunde, nur Volltag, CloudEvent-time = Bucket-Stunde, Kachel t6) — damit liest **jede** Dashboard-Kachel aus dem Bucket, die Spans werden nur noch im Nachtscan angefasst (Reload-Kosten ~90 GB → <20 MB). DQL-Spiegel + Live-Lauf: `sdk-playground/06-sampling-statistics-dql.mjs` · `sampling-monthly-report.json` — monatlich am 1. um 07:00: aggregiert den **Vormonat** aus den Tages-Snapshots (Volltag-Fenster, Bucket-Scan < 1 MB/Monat), liest die Faktoren live aus `builtin:trace.ingest.control` und stellt sie einer Fair-Share-Empfehlung **mit Umverteilung** gegenüber: Einheiten, deren Traffic auch bei 100 % Erfassung kleiner ist als ihre gleiche Budget-Scheibe, geben den Überschuss an die übrigen ab (Water-Filling, Ziel-CR der größeren = Restbudget / Resttraffic — die Dashboard-Kachel „Fair-Share" rechnet bewusst die einfache Variante ohne Umverteilung, der Bericht ist die genauere Referenz). Mail ans `reportRecipients`-Parameter (Default im Release-Artefakt leer, pro Tenant zu setzen) via Email-Connector `dynatrace.email:send-email` — Markdown-Tabelle (Connector kann **kein HTML**), Absender `Dynatrace-AppEngine-Absenderadresse`. DQL-Spiegel: `sdk-playground/07-sampling-monthly-report-dql.mjs` · `sampling-statistics-hourly.json` — stündlich um :05 (cron `5 * * * *`, Europe/Berlin): scannt die letzte VOLLE Stunde (volle UTC-Stunde = volle Berliner Stunde, da der Offset stundenganz ist — DST-sicher; beim Fallback bleiben beide lokalen Stunden getrennte UTC-Buckets) und schreibt je Einheit ein BizEvent `de.360performance.settings.sampling.statistics` mit `sample_window=hourly`, `sample_bucket` (Stunde als ISO-UTC-Zeit) und `sample_date` (Berliner Tag des Buckets) — gleiches Feldset und derselbe Join-Key (`hg:`/`ns:`) wie die Tages-Events; Datenbasis für beliebige Zeitfenster (flexible Kernzeit der App). Der 5-Minuten-Versatz ist Data-Arrival-Puffer; Später-Ingest fehlt im Stunden-Event, maßgeblicher Tagessummen-Beleg bleibt darum das full_day-Event des Nacht-Workflows. Die core_6_19-Generierung ist seit 27.12.2026 eingestellt; der stündliche Snapshot ersetzt sie (Thomas-Anweisung), full_day bleibt Tagessummen-Beleg. Die core_6_19-Historie bleibt im Bucket liegen (Retention 1830 Tage); das Diagnose-Dashboard rechnet seine Kernzeit-Kacheln seit dem Umbau am 27.12.2026 aus den stündlichen Events (Base Query `kernzeit` plus zwei Abdeckungs-Kacheln, die Fehlstunden sichtbar machen — Coverage-Doktrin), die App-Seite folgt über ihre eigene Karte. Alle Kacheln und der Monatsbericht filtern positiv auf `sample_window`: Volltag-Kacheln und Monatsbericht auf full_day (damit unsichtbar für Hourly-Events), die Kernzeit-Kacheln auf hourly; core_6_19-Historie liest keine Kachel mehr. CloudEvent-time = Bucket-Anfang (Lauf ≤ ~65 min nach Bucket-Beginn, sicher im 24h-Ingestfenster). |
| `openpipeline/` | Custom-Pipeline `p360_sampling_settings` (`builtin:openpipeline.bizevents.pipelines`, storage→bucketAssignment → Bucket; Prefix-Wildcard-Matcher `de.360performance.settings.sampling*` deckt alle Event-Typen ab: Settings-Snapshot, Tages-Statistik, Request-Top sowie `statistics.host`/`.service`/`.hourly` — neue Event-Typen im Namensraum brauchen keine Matcher-Änderung, weder hier noch im Routing). **Kein Classic-Setting** — die alte `builtin:bizevents-processing-buckets.rule` ist ersetzt (Thomas 12/2026: keine Classic-Settings mehr). Nötiger Routing-Eintrag liegt im Tenant-Projekt (`<tenant>/openpipeline/`), nicht hier — die Routing-Tabelle enthält tenant-spezifische Fremdeinträge |
| `logs/` | Bucket `p360_sampling_config` (**table `bizevents`** — der bucketAssignment-Processor akzeptiert nur bizevents-Buckets; table+Name ab Anlegen unveränderlich; Retention 1830d, Grail-Pattern verlangt Buchstaben am Anfang, daher p360-Präfix; Name wird via `originObjectId` erzwungen, sonst generiert Monaco `projekt_configid` und ignoriert `bucketName` im JSON) |

Queries mit Kommentaren: `docs/sampling-queries.dql` (Tile-Nummern = Kacheln).

## Stündliche Snapshots: Abdeckungs-Prüfung (Soll/Ist)

Der stündliche Workflow schreibt je Einheit und erfasster Stunde ein Event
`sample_window=hourly` mit `sample_bucket`. Verkehrslose Stunden erzeugen
legitimerweise keine Events; ein ausgefallener Workflow (Cron aus, Ingest
abgelehnt) erzeugt dieselbe Lücke. Das Snippet zählt je Einheit und Tag Soll
(24 Stunden-Buckets) gegen Ist (mit Events belegte Buckets) und macht
Fehlstunden sichtbar — Coverage-Doktrin: „exakt" heißt Lücken sichtbar, nicht
geglättet. Das Diagnose-Dashboard zeigt dieselbe Rechnung für die Kernzeit
(06–19 Uhr, 13 Buckets/Tag) als Kacheln: „Kernzeit-Abdeckung (gestern)" zählt
die Kernzeit-Stunden des letzten abgeschlossenen Berliner Tages gegen 13,
„Kernzeit-Abdeckung (Zeitraum)" die Kernzeit-Buckets gegen 13 je Tag der
Event-Spanne (ohne laufenden Tag; Tage ganz ohne Events innerhalb der Spanne
zählen als Fehlstunden).

```dql
// Stunden-Bucket-Abdeckung je Einheit/Tag (letzte 7 Tage). Kein
// samplingRatio auf dem dünnen Snapshot-Bucket (frisst Snapshot-Tage);
// Scan über dt.system.bucket scopen.
fetch bizevents, from:-7d, to:now()
| filter matchesValue(dt.system.bucket, "p360_sampling_config")
| filter matchesValue(event.type, "de.360performance.settings.sampling.statistics")
| filter matchesValue(sample_window, "hourly")
| summarize ist_stunden = countDistinct(sample_bucket), by:{ unit, sample_date }
| fieldsAdd soll_stunden = 24, fehl_stunden = 24 - ist_stunden
| sort fehl_stunden desc, sample_date desc
```

Tagesaggregate Sicht (fehlte die Stunde tenant-wide?): `unit` aus dem `by`
entfernen. Eine Fehlstunde ohne tenant-weite Events in derselben
`sample_bucket` ist verkehrsarm oder ein Workflow-Ausfall — dann die
Workflow-Runs prüfen. Eine Fehlstunde bei Einheiten mit Traffic ist echter
Datenverlust: Der Workflow scannt stets nur die letzte volle Stunde, ein
Manuellauf backfilled keine ältere Stunde. Die Spans der Fehlzeit liegen 10
Tage in `default_spans` und sind per manueller DQL rekonstruierbar; danach
ist die Stunden-Bucket für flexible Fenster endgültig weg — die
Abdeckungs-Query weist sie dauerhaft als Lücke aus.

## Warum zwei Statistik-Workflows (bewusstes Scan-Doppel)

Der stündliche und der nächtliche Statistik-Workflow sind zwei **unabhängige
Schreiber auf dieselbe Spans-Quelle**; keiner konsumiert die Events des anderen.
Ein Kalendertag wird damit zweimal pro Tag aus den Spans gelesen (24 Stunden-
Läufe + 1 Volltag-Lauf). Dieses Doppel ist Absicht und bleibt; der Volltag-Scan
kostet mit `samplingRatio:100` in Produktivgröße rund 3,5 GB Scan pro Tag. Diese
Prämie kauft drei Eigenschaften, die der Stundenstrom strukturell nicht liefern kann:

1. **Verspätungs-Ingest.** Ein Span ist nicht zum Zeitpunkt seines Entstehens in
   Grail, sondern zum Zeitpunkt seiner Ankunft (OneAgent-Pufferung, Netzwerk-
   verzug). Ein Span mit Zeitstempel aus der Stunde 14:00, der erst 16:20
   eintrifft, fehlt im Lauf von 15:05 und damit dauerhaft im Stundenstrom. Der
   00:15-Lauf liest das Kalenderfenster des Tages, *nachdem* der gesamte Verzug
   eingetroffen ist. Das ist zugleich der Grund für den Anker 00:15 statt 00:00.
2. **Selbstheilung bei Ausfällen.** Der Stundenstrom braucht 24 grüne Läufe für
   einen vollständigen Tag; ein stiller Ausfall bleibt ein dauerhaftes
   Ein-Stunden-Loch (siehe Abdeckungs-Prüfung oben). Der Nachtlauf ist einer pro
   Tag, sein Ausfall ein einzelner sichtbarer Vorfall, und er ist innerhalb der
   Spans-Retention nachlaufenbar.
3. **Unabhängiger Tages-Beleg.** Wäre `full_day` nur die Summe der 24
   Stunden-Events, wäre die Querschnittsprüfung „Stundenkurve gegen Tageswert“
   strukturell tot: eine abgeleitete Summe kann nie gegen ihre eigene Quelle
   verstoßen. Zwei unabhängige Messungen derselben Größe können schon; ihre
   Abweichung ist exakt das Maß aus Verspätungs-Ingest und ausgefallenen Läufen
   (Snippet unten). Zusätzlich ist der Tages-Top-N-Schnitt (Requests Top 50,
   Services Top 200) im Volltag-Scan exakt und beim Merge stündlicher Top-N
   nur eine Näherung.

Eine Halbierung des Scan-Volumens (nur noch stündlich, der Nachtlauf aggregiert
nur Bizevents) ist technisch möglich; der Preis wäre dann:
Verspätungs-Ingest-Lücke, verlorene Selbstheilung, Top-N auf Stundenkorn und
rund 24-faches Event-Volumen der Archiv-Zweige.

**Extrapolationsgüte `samplingRatio:100`, gemessen gegen Vollast** (1-h-Fenster,
R=100/10/1 gegeneinander): Gesamtsumme ±0,1 %, Top-Einheiten ±0,2…2 %, Einheiten
unter 100k Spans/h ±3…5 %, Kleinst-Einheiten (~700 Spans/h) bis ±57 %. Auf
Tagesbasis schrumpft der Fehler um Faktor ~5, der Monatsbericht mittelt über 30
Tage. Beobachten muss man die Größenabweichung nicht; die reale Gefahr sind
Einheiten mit wenigen hundert Spans pro Tag, die bei 1 % Read komplett
unsampled bleiben und dann im Snapshot fehlen (fängt die Abdeckungs-Prüfung).

```dql
// Tages-Beleg gegen Stunden-Summe (last 7 Tage). full_day per max() deduped
// gegen Manuelläufe. Beide Ströme lesen dieselbe deterministische 1%-Teilmenge
// der Spans und teilen jeden Span auf genau eine Stunde auf: ohne Verzug und
// ohne ausgefallene Läufe stimmen beide Zahlen BITGENAU überein — jede
// Abweichung ist Verspätungs-Ingest oder ein aus dem Raster gelaufener
// Stunden-Lauf (negative Werte = Stundenstrom fehlt etwas, positive =
// Volltag-Lauf hat weniger gesehen als die Stunden summierten, z. B. nach
// Rollout-Mitten am Tag). Kein samplingRatio auf dem dünnen Snapshot-Bucket.
fetch bizevents, from:-7d, to:now()
| filter matchesValue(dt.system.bucket, "p360_sampling_config")
| filter matchesValue(event.type, "de.360performance.settings.sampling.statistics")
| summarize day_volltag = max(if(matchesValue(sample_window, "full_day"), captured_bytes, else: null)), std_summe = sum(if(matchesValue(sample_window, "hourly"), captured_bytes, else: null)), by:{ unit, sample_date }
| filter isNotNull(day_volltag) AND day_volltag > 0
| fieldsAdd abweichung_pct = (std_summe - day_volltag) / day_volltag * 100
| sort abs(abweichung_pct) desc
| limit 15
```

Vor Rollout des stündlichen Workflows zeigt die Query je Einheit und Tag
`abweichung_pct = -100` (Stundenstrom noch leer) — erst ab dem Erstlauf
interpretierbar.

## Pro Tenant nach dem ersten Deploy

**Pflicht vor Aktivierung des Monatsberichts:** `reportRecipients` in
`workflows/config.yaml` (empfohlen: per `environmentOverrides` je Tenant) auf
den Empfänger des Kunden setzen — das Release-Artefakt liefert den Wert leer
aus, und eine leere Empfängerliste lässt die Berichtsmail ins Leere laufen,
ohne dass der Workflow rot wird.

1. `environmentOverrides` in `dashboards/config.yaml` mit Kunden-Ziel-CRs pflegen
   (Defaults = neutrale 46,5 % uniform ohne Prio)
2. Routing-Eintrag in `<tenant>/openpipeline/bizevents-routing.json` ergänzen
   (Vorlage: `int/openpipeline/`). **Deklarativ:** die Datei enthält die
   *komplette* Routing-Tabelle — bestehende Einträge (z.B. andere Projekte) müssen
   drinstehen bleiben, sonst ersetzt der Deploy die Tabelle ohne sie
3. Runtime-Scopes des Workflows (Credential des Workflow-Runs, nicht Deploy):
   `settings:objects:read` (listSettingsObjects) + `entities.read`
   (getEntity; platform-Token: `environment-api:entities:read`) + BizEvent-
   Ingest (`DataEntity.Ingest`; platform-Token: `storage:events:write`).
   Zusätzlich für den Statistics-Workflow: Grail-Leserechte auf `default_spans`
   (platform: `storage:spans:read`; classic-Token: `DataEntity.Read`).
   Zusätzlich für den Monatsbericht: Grail-Leserechte auf den Snapshot-Bucket
   und die Budget-Metrik (`storage:bizevents:read` + `storage:metrics:read`),
   Basis-Read auf zwei Settings-Schemas (`builtin:trace.ingest.control` und
   `builtin:url-based-sampling` — Letzteres für den URL-Regel-Check im Bericht)
   sowie die Email-Berechtigung — **Workflows → Einstellungen →
   Autorisierungseinstellungen**: `email:emails:send` für die Workflow-Rolle
   (UI-Schritt, ohne ihn scheitert die Mail-Task mit 403), und die
   Mail-Domain des Empfängers ggf. auf die Whitelist für
   `Dynatrace-AppEngine-Absenderadresse` (Junk-Ordner-Vorbeug).
   Pipeline/Routing sind Settings-2.0-Objekte — der Settings-Read-Scope des
   Deploy-Users reicht; `openpipeline:*`-Scopes nur für die
   API-Validierungs-Endpunkte
4. Workflow „Sampling Settings Snapshot" einmal manuell starten, dann
   `fetch bizevents, from:-1h | filter matchesValue(event.type, "de.360performance.settings.sampling") | count()`
   Ebenso „Sampling Statistics Snapshot" einmal manuell starten, dann
   `fetch bizevents, from:-1h | filter matchesValue(event.type, "de.360performance.settings.sampling.statistics") | count()`
   (Erwartung: eine Zeile je Host-Gruppe/Namespace des gestrigen Tages
   (`sample_window` full_day) plus 50 Request-Top-Events
   (matchesValue(`event.type, "de.360performance.settings.sampling.requests")`),
   die VM-Host-Events (`…statistics.host`) und bis zu 200 Service-Events
   (`…statistics.service`) sowie 24 Stunden-Events je Namespace
   (`…statistics.hourly`, nur Volltag);
   Hinweis Ingest-Fenster: die BizEvent-API verwirft `time` > 24 h in der
   Vergangenheit — alle Events tragen daher SnapshotTime (Tag 21:30Z), die
   echte Stunde nur im Attribut `bucket_time` (Kachel liest sie via
   toTimestamp). Manueller Nachlauf ist bis ~21:00 Berlin sinnvoll, spaeter
   lehnt die API den gesamten Lauf ab — der Workflow wirft dann sichtbar
   (Task rot) statt still gruen zu sein. Nachlauf am selben Tag doppelt die
   Tages-Events (Kacheln summieren); besser den 00:15-Cron abwarten.
   Ebenso „Sampling Statistics Hourly Snapshot" einmal manuell starten, dann
   `fetch bizevents, from:-2h | filter matchesValue(event.type, "de.360performance.settings.sampling.statistics") AND matchesValue(sample_window, "hourly") | count()`
   (Erwartung: je Einheit mit Traffic in der letzten vollen Stunde ein Event;
   `time` = `sample_bucket` = Bucket-Stunde — anders als die Tages-Events
   tragen die Hourly-Events ihre eigene Datenstunde als Zeit und laufen nie
   ins 24h-Ingestfenster. Doppelter Manuellauf derselben Stunde verdoppelt
   die Stunden-Events; fur Summenrechnungen den :05-Cron abwarten.)
   Read-Beispiel-Auswertung: `docs/sampling-queries.dql`, Abschnitte 10, 12,
   13, 14 und 15)
5. „Sampling Monatsbericht" einmal manuell ausführen (Run) — die Mail muss im
   Postfach von `reportRecipients` landen (Absender
   `Dynatrace-AppEngine-Absenderadresse`). Läuft der Tenant erst kurz, meldet der
   Bericht „Keine Statistik-Snapshots im Berichtsmonat" — das ist die
   saubere Leer-Branch-Antwort, kein Fehler. Cron: 1. im Monat 07:00,
   analysiert jeweils den abgeschlossenen Vormonat (die 00:15-Snapshots des
   1. sind dann komplett)

(Erledigte Schritte frueherer Wellen: Advisory-Rest je Tenant per monaco delete
entfernt, Classic-Bucket-Rules auf int geloescht - beide Loeaufe ausgefuehrt
und live verifiziert, die pending-delete-Definitionen sind aus dem Repo raus.)

## Änderungen am Workflow-Skript

Vor jedem Edit: `sdk-playground/` (Repo-Root) — jede SDK-Methode wird dort
zuerst gegen einen echten Tenant getestet, APIs werden recherchiert statt
erraten (Anlass: Issue #4, `@dynatrace-sdk/http`/`@dynatrace-sdk/environment`
existieren nicht). Befunde: `sdk-playground/FINDINGS.md`.
