# Sampling Monaco Release — ATM Trace-Sampling (360performance)

Oeffentliches Artefakt-Repo: dieses Repo traegt das Monaco-Projekt
`sampling` der ATM-Trace-Sampling-Analyse als ZIP-Asset eines GitHub-Releases
plus `manifest.json`. Es ist die Download-Quelle, auf die die Dynatrace-App
„Sampling Analysis“ (Reiter Hilfe) verlinkt. Der pflegebeduerftige Quellcode
liegt im Monaco-Repo von 360performance (siehe `sourceRepo`/`sourceCommit` im
Manifest); hier landen bewusst nur Manifest und README auf `main` — das ZIP
lebt ausschliesslich als Release-Asset.

## Was das Projekt liefert

| Ordner | Inhalt |
|---|---|
| `dashboards/` | Diagnose-Dashboard „ATM Trace-Sampling - Diagnose“: Budget/Verbrauch/Anteile/Historie je Einheit plus Fair-Share-Empfehlungstabelle |
| `workflows/` | Drei Dynatrace-Workflows: taeglicher Settings-Snapshot, taeglicher Statistik-Snapshot (Bizevents in den Bucket `p360_sampling_config`) und der Monatsbericht mit Fair-Share-Empfehlung **inkl. Umverteilung** (Water-Filling) und URL-Regel-Check, verschickt als Markdown-Mail |
| `openpipeline/` | Bizevents-Pipeline `p360_sampling_settings` (Bucket-Routing der Event-Familie `de.360performance.settings.sampling*`) |
| `logs/` | Grail-Bucket `p360_sampling_config` (table `bizevents`, Retention 1830 d) |

Das ZIP enthaelt den Ordner `sampling/` mit exakt diesen 11 Dateien. Der
ZIP-README (gleicher Ordner) beschreibt jeden Baustein im Detail.

## Download und Integritaet

- Neuestes ZIP: <https://github.com/360Performance/dynatrace-sampling-analysis-resources/releases/latest>
- Manifest-Rohling: <https://raw.githubusercontent.com/360Performance/dynatrace-sampling-analysis-resources/main/manifest.json>
  mit den Feldern `version`, `date`, `sha256`, `sourceRepo`, `sourceCommit`,
  `asset`. Nach dem Download gilt: `shasum -a 256 sampling-monaco-vX.Y.Z.zip`
  muss die sha256 aus `manifest.json` liefern.

## Einbinden in ein eigenes Monaco-Repo

1. Ordner `sampling/` aus dem ZIP als Projektordner einchecken (z. B.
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
   „Pro Tenant nach dem ersten Deploy“ im ZIP-README.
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
   Mail-Task des Monatsberichts mit 403. Details im ZIP-README.
4. **Bucket-Name und -Tabelle sind unveraenderlich.** `p360_sampling_config`
   existiert bereits? Dann nicht doppelt anlegen; Name und `table=bizevents`
   stehen ab dem Anlegen fest (delete + recreate waere noetig).

## Hinweis zum Bereinigungszustand

Das Artefakt wird aus dem internen Quellrepo erzeugt und durchlaeuft dabei
einen harten Scan (kein Kundenname, keine Mailadressen, keine Tenant-IDs,
keine internen Hostnamen im ZIP; ein Fund bricht den Publish). Namespace-
Tokens `de.360performance.*`, der Bucketname `p360_sampling_config` und der
Firmenname 360performance sind Produktbestand und bleiben sichtbar.

Issues und Wiki sind in diesem Repo bewusst deaktiviert; Feedback bitte an
360performance.

## Installation

Archiv entpacken (GitHub-Archiv legt alles in den Ordner `dynatrace-sampling-analysis-resources-0.1.0/`), dort `monaco deploy sampling` ausfuehren. Empfaenger-Email (`workflows/config.yaml`, `reportRecipients`) ist bewusst leer und wird beim Rollout gesetzt.
