# Sampling Monaco Release — ATM Trace-Sampling (360performance)

Oeffentliches Artefakt-Repo: dieses Repo traegt das Monaco-Projekt
`sampling` der ATM-Trace-Sampling-Analyse. Release-Asset ist das
Quellcode-Archiv, das **GitHub selbst aus dem Versionstag baut** — es wird
kein lokal gepacktes ZIP hochgeladen. Dazu kommen auf `main` der gepflegte
Artefakt-Baum unter `sampling/` und `manifest.json`. Das Repo ist die
Download-Quelle, auf die die Dynatrace-App „Sampling Analysis“ (Reiter
Hilfe) verlinkt. Der pflegebeduerftige Quellcode liegt im Monaco-Repo von
360performance (siehe `sourceRepo`/`sourceCommit` im Manifest).

Versionierung: **0.x, bis der Stack rund ist.**

## Was das Projekt liefert

| Ordner | Inhalt |
|---|---|
| `dashboards/` | Diagnose-Dashboard „ATM Trace-Sampling - Diagnose“: Budget/Verbrauch/Anteile/Historie je Einheit plus Fair-Share-Empfehlungstabelle |
| `workflows/` | Vier Dynatrace-Workflows: taeglicher Settings-Snapshot, taeglicher Statistik-Snapshot, stuendlicher Statistik-Snapshot (Bizevents in den Bucket `p360_sampling_config`) und der Monatsbericht mit Fair-Share-Empfehlung **inkl. Umverteilung** (Water-Filling) und URL-Regel-Check, verschickt als Markdown-Mail |
| `openpipeline/` | Bizevents-Pipeline `p360_sampling_settings` (Bucket-Routing der Event-Familie `de.360performance.settings.sampling*`) |
| `logs/` | Grail-Bucket `p360_sampling_config` (table `bizevents`, Retention 1830 d) |

Datenbasis: zwei Schreiber auf dieselbe Spans-Quelle mit Absicht. Der
stuendliche und der taegliche Statistik-Snapshot lesen unabhaengig voneinander
aus den Spans; ein Kalendertag wird damit zweimal gelesen. Dieses Scan-Doppel
ist die Praemie fuer Verspaetungs-Ingest-Korrektur (der 00:15-Lauf sieht Spaets-
eingetroffenes, das die stuendlichen Laeufe verpasst haben), Selbstheilung bei
ausgefallenen Stunden-Laeufen und einen unabhaengigen Tages-Beleg, der per
Reconciliation-Query gegen die Stunden-Summe pruefbar ist. Details,
Messwerte und Query im `sampling/`-README.

Das Archiv enthaelt den Wrapper-Ordner `dynatrace-sampling-analysis-resources-<version>/`
mit diesem README und dem Ordner `sampling/` — exakt den 12 Projektdateien.
Der `sampling/`-README beschreibt jeden Baustein im Detail. Das Manifest
steht per `export-ignore` bewusst nicht im Archiv.

## Download und Integritaet

- Neuestes Release (Archiv-Link): <https://github.com/360Performance/dynatrace-sampling-analysis-resources/releases/latest>
- Archiv direkt: `https://github.com/360Performance/dynatrace-sampling-analysis-resources/archive/refs/tags/v<X.Y.Z>.zip`
- Manifest-Rohling: <https://raw.githubusercontent.com/360Performance/dynatrace-sampling-analysis-resources/main/manifest.json>
  mit den Feldern `version`, `asset` (Archiv-URL), `sha256`, `sourceRepo`,
  `sourceCommit`, `date`, `notes`. Nach dem Download gilt:
  `shasum -a 256 dynatrace-sampling-analysis-resources-<version>.zip` muss die sha256 aus
  `manifest.json` liefern.

## Einbinden

Kurzpfad (aus dem entpackten Wrapper-Ordner `dynatrace-sampling-analysis-resources-<version>/`):

    monaco deploy sampling

Vollstaendiger Einbinden in ein eigenes Monaco-Repo:

1. Ordner `sampling/` aus dem Archiv als Projektordner einchecken (z. B.
   `meinprojekt/sampling`).
2. In der `manifest.yaml` des eigenen Monaco-Repos als Projekt eintragen.
3. `monaco deploy <umgebung> --project=sampling` (erst gegen einen
   Test-/Dev-Tenant).

## Deployment-Showstopper (vor dem ersten Produktivlauf)

Diese Punkte ueberspringen Deployments gaengig — bitte zuerst lesen:

1. **Routing-Eintrag je Tenant (Pflicht, sonst keine Daten).** Die Pipeline
   `openpipeline/` schreibt nur Events in den Bucket, die per
   `builtin:openpipeline.bizevents.routing` an sie geroutet werden. Diese
   Routing-Tabelle ist ein EINZIGES tenant-weites Settings-Objekt und liegt
   darum im Tenant-Projekt, nicht in diesem Artefakt. Vorlage und den
   zwingend deklarativen Charakter (die Datei enthaelt die KOMPLETTE Tabelle;
   ein Deploy ersetzt die Tabelle — bestehende Eintraege anderer Integrationen
   muessen dort weiter drinstehen) beschreibt der Abschnitt
   „Pro Tenant nach dem ersten Deploy“ im `sampling/`-README.
2. **`reportRecipients` ist im Artefakt leer (Absicht).**
   `workflows/config.yaml` liefert den Empfaenger-Parameter des Monatsberichts
   mit leerem String aus. Vor der Aktivierung des Monatsberichts den
   Empfaenger des Kunden eintragen — per `environmentOverrides` je Tenant
   (Monaco-Konzept: dieselbe Datei, je Zielumgebung andere Werte) oder direkt.
   Eine leere Empfaengerliste laesst die Berichtsmail ins Leere laufen, ohne
   dass der Workflow rot wird.
3. **Workflow-Runtime-Scopes sind kein Deploy-Inhalt.** Jedes Deployment
   braucht die Laufzeitberechtigungen der drei Workflows (Settings-/Entities-
   Read, Grail-Leserechte, BizEvent-Ingest) und zusaetzlich den UI-Schritt
   „Workflows → Einstellungen → Autorisierungseinstellungen:
   `email:emails:send` fuer die Workflow-Rolle“ — ohne ihn scheitert die
   Mail-Task des Monatsberichts mit 403. Details im `sampling/`-README.
4. **Bucket-Name und -Tabelle sind unveraenderlich.** `p360_sampling_config`
   existiert bereits? Dann nicht doppelt anlegen; Name und `table=bizevents`
   stehen ab dem Anlegen fest (delete + recreate waere noetig).

## Hinweis zum Bereinigungszustand

Der Artefakt-Baum wird aus dem internen Quellrepo erzeugt und durchlaeuft
dabei einen harten Scan (kein Kundenname, keine Mailadressen, keine
Tenant-IDs, keine internen Hostnamen; ein Fund bricht den Publish).
Namespace-Tokens `de.360performance.*`, der Bucketname
`p360_sampling_config` und der Firmenname 360performance sind
Produktbestand und bleiben sichtbar.

Issues und Wiki sind in diesem Repo bewusst deaktiviert; Feedback bitte an
360performance.
