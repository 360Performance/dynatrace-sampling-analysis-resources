# sampling — ATM Trace-Sampling Produkt

Budget-Blick + Nachschärf-Empfehlungen für Adaptive Traffic Management
(Doku: https://docs.dynatrace.com/go/405014). Tenant-neutral; pro Tenant sind
nur die Ziel-CRs/Prio-Units als Parameter zu setzen.

## Kategorien

| Ordner | Ressourcen |
|---|---|
| `dashboards/` | `sampling-diagnosis.json` (Kunde: Budget/Verbrauch/Anteile/Historie + Fair-Share-Empfehlungstabelle inkl. `required_factor`). Parameterlos; das fruehere private Advisory-Dashboard ist (04.12.2026) mit dem Diagnose-Dashboard verschmolzen und wurde je Tenant per monaco-delete entfernt (alle drei Tenants per GET 404 verifiziert) |
| `workflows/` | `sampling-settings-snapshot.json` — täglich 06:15 Snapshot der Settings `builtin:trace.ingest.control` als BizEvents `de.360performance.settings.sampling`. Liest via `settingsObjectsClient.listSettingsObjects` (`@dynatrace-sdk/client-settings`), Scope-Namen via `monitoredEntitiesClient.getEntity`; alle Imports sind über `sdk-playground/` verifiziert (Issue #4) · `sampling-statistics-snapshot.json` — täglich 00:15: zieht per DQL (`queryExecutionClient`, client-query) den Verbrauch **aller** Host-Gruppen + Namespaces für den gestrigen Kalendertag in ZWEI Fenstern (@d-Anker via ExecuteRequest-`timezone` auf Europe/Berlin — Live-Befund 03.12.: analysisTimeframe = Berliner Kalendertag) analog zur Kachel „Verbrauch je Einheit", aber ohne Top-25-Limit: `sample_window=full_day` (`from:-1d@d, to:@d`) und `sample_window=core_6_19` (`from:-1d@d+6h, to:-1d@d+19h` — ohne dieses Fenster wäre die Kernzeit-Statistik nach 10 Tagen Spans-Retention unwiederbringlich); Gesamtsummen/Anteile je Fenster im Skript statt zweitem Spans-Scan (halbe Scan-Kosten, identische Rechenkette). Je Einheit und Fenster ein BizEvent `de.360performance.settings.sampling.statistics` inkl. `sampling_ratio` als Coverage-KPI; `sample_date` trägt das Datum der GESAMPTELTEN Daten (Berliner Kalendertag — der Lauf selbst ist erst 00:15 am Folgetag). Zusätzlich je Fenster ein Request-Top-50 als BizEvent `de.360performance.settings.sampling.requests` (URL-Ebene analog Kachel „Top 20 Requests", Rangliste eingefroren — nach 10 Tagen Spans-Retention sonst unwiederbringlich; kein Buchführungs-Ereignis, Tagessummen bleiben bei den Statistik-Events). Seit 10.12. zusätzlich je Lauf: `de.360performance.settings.sampling.statistics.host` (VM-Hosts je Host-Gruppe, Kachel t3), `…statistics.service` (Services je ns × Service, Top 200 je Fenster, Kachel t4) und `…statistics.hourly` (Capture-Rate-Trend je ns × Stunde, nur Volltag, CloudEvent-time = Bucket-Stunde, Kachel t6) — damit liest **jede** Dashboard-Kachel aus dem Bucket, die Spans werden nur noch im Nachtscan angefasst (Reload-Kosten ~90 GB → <20 MB). DQL-Spiegel + Live-Lauf: `sdk-playground/06-sampling-statistics-dql.mjs` · `sampling-monthly-report.json` — monatlich am 1. um 07:00: aggregiert den **Vormonat** aus den Tages-Snapshots (Volltag-Fenster, Bucket-Scan < 1 MB/Monat), liest die Faktoren live aus `builtin:trace.ingest.control` und stellt sie einer Fair-Share-Empfehlung **mit Umverteilung** gegenüber: Einheiten, deren Traffic auch bei 100 % Erfassung kleiner ist als ihre gleiche Budget-Scheibe, geben den Überschuss an die übrigen ab (Water-Filling, Ziel-CR der größeren = Restbudget / Resttraffic — die Dashboard-Kachel „Fair-Share" rechnet bewusst die einfache Variante ohne Umverteilung, der Bericht ist die genauere Referenz). Mail ans `reportRecipients`-Parameter (Default im Release-Artefakt leer, pro Tenant zu setzen) via Email-Connector `dynatrace.email:send-email` — Markdown-Tabelle (Connector kann **kein HTML**), Absender `Dynatrace-AppEngine-Absenderadresse`. DQL-Spiegel: `sdk-playground/07-sampling-monthly-report-dql.mjs` |
| `openpipeline/` | Custom-Pipeline `p360_sampling_settings` (`builtin:openpipeline.bizevents.pipelines`, storage→bucketAssignment → Bucket; Prefix-Wildcard-Matcher `de.360performance.settings.sampling*` deckt alle Event-Typen ab: Settings-Snapshot, Tages-Statistik, Request-Top sowie `statistics.host`/`.service`/`.hourly` — neue Event-Typen im Namensraum brauchen keine Matcher-Änderung, weder hier noch im Routing). **Kein Classic-Setting** — die alte `builtin:bizevents-processing-buckets.rule` ist ersetzt (Thomas 12/2026: keine Classic-Settings mehr). Nötiger Routing-Eintrag liegt im Tenant-Projekt (`<tenant>/openpipeline/`), nicht hier — die Routing-Tabelle enthält tenant-spezifische Fremdeinträge |
| `logs/` | Bucket `p360_sampling_config` (**table `bizevents`** — der bucketAssignment-Processor akzeptiert nur bizevents-Buckets; table+Name ab Anlegen unveränderlich; Retention 1830d, Grail-Pattern verlangt Buchstaben am Anfang, daher p360-Präfix; Name wird via `originObjectId` erzwungen, sonst generiert Monaco `projekt_configid` und ignoriert `bucketName` im JSON) |

Queries mit Kommentaren: `docs/sampling-queries.dql` (Tile-Nummern = Kacheln).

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
   (Erwartung: zwei Zeilen je Host-Gruppe/Namespace des gestrigen Tages —
   `sample_window` full_day und core_6_19 — plus je 50 Request-Top-Events
   (matchesValue(`event.type, "de.360performance.settings.sampling.requests")`), je Fenster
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
