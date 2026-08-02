# Workflow

Der Skill ist projektneutral. Stack, Testbefehle, Backup-Pfade, Dokumentationsstruktur und Versionsdateien werden immer aus dem jeweiligen Projekt abgeleitet.

## Trigger

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — `/projectclean` führt den vollständigen Ablauf aus.
> Normaler Text zählt ebenfalls: „Räum das Projekt auf“, „Erhöhe die Version
> und deploy“, „Backup erstellen und alte löschen“, „Speicherplatz sparen“.
> Einzelne Schritte können gezielt aufgerufen werden: „Nur testen und
> committen“, „Nur Backup und Cleanup“.

## Harte Sicherheitsregeln

> [!WARNING]
> **⚠️ FALLSTRICK** — Diese Regeln gelten laut SKILL.md ausnahmslos:
>
> - Keine Secrets, Tokens, Passwörter, `.env`-Dateien oder personenbezogenen Daten in Git, Backups, Logs oder Dokumentation schreiben.
> - Keine Dateien löschen, die nicht eindeutig als temporär oder reproduzierbar identifiziert sind.
> - Backups erst löschen, nachdem ein neues vollständiges Backup erfolgreich angelegt und geprüft wurde.
> - Mindestens die letzten 3 vollständigen Backups je Backup-Familie erhalten.
> - Keine Live-Deployments, Datenbankoperationen oder externen Nebenwirkungen ohne ausdrückliche Freigabe.
> - Bei Widersprüchen zwischen lokalem Stand und Remote zuerst dokumentieren, nicht überschreiben.

## Startabfrage

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Der Agent fragt nur, was nicht aus dem Kontext
> hervorgeht:
>
> 1. Welcher Teil des Workflows soll ausgeführt werden – alles oder einzelne Schritte?
> 2. Welche Versionsdatei gilt: `package.json`, `VERSION`, `pubspec.yaml`, `pyproject.toml`, `Cargo.toml`, andere?
> 3. Welche Testbefehle soll der Agent nutzen?
> 4. Wo liegt der Dokumentationsordner: `DOKUMENTATION/`, `docs/`, Wiki, andere?
> 5. Wo sollen Backups abgelegt werden und wie heißt die Backup-Familie?
> 6. Welche Ordner oder Dateitypen dürfen beim Cleanup gelöscht werden?

Wenn der Nutzer bereits genug geliefert hat, startet der Agent direkt.

## 1. Projektkontext laden

Der Agent liest vor Änderungen:

- `AGENTS.md`, `CLAUDE.md`, `README.md`, Projektregeln und vorhandene Dokumentation;
- Paket- und Stack-Hinweise wie `package.json`, `pubspec.yaml`, `pyproject.toml`, `Cargo.toml`, `go.mod`;
- vorhandene Backup-, Deploy- und Testdokumentation;
- `git status --short --branch` und aktuelle Tags.

## 2. Versionsnummer erhöhen

Details zu den erkannten Versionsdateien und dem Vorgehen bei mehreren Dateien: [[Versionsdateien]].

## 3. Tests ausführen

Typische Befehle je Stack:

- Node.js / TypeScript: `npm test`, `npm run check`, `npm run lint`
- Python: `pytest`, `python -m pytest`, `ruff check`
- Flutter: `flutter test`, `flutter analyze`
- Rust: `cargo test`
- PHP: `php -l`, `./vendor/bin/phpunit`
- Allgemein: vorhandene CI-Skripte oder dokumentierte Testbefehle

Wenn Tests fehlschlagen: Befund dokumentieren und fragen, ob fortgefahren oder abgebrochen werden soll. Nie über Fehler hinweggehen.

## 4. Committen

Der Agent erstellt einen aussagekräftigen Commit:

- Staged nur relevante Dateien – keine `.env`, `node_modules`, Build-Artefakte oder Secrets.
- Commit-Nachricht nennt den Anlass: Version, Feature, Fix, Cleanup.
- Wenn Hooks fehlschlagen: Ursache klären, nicht mit `--no-verify` umgehen.

Beispiel-Commit-Nachricht laut SKILL.md:

```text
chore: release v1.2.0 – cleanup und Dokumentation aktualisiert
```

## 5. Pushen

- Bevorzugt normalen Push ohne Force.
- Prüft vorher `git status` und `git log --oneline -3`.
- Wenn der Remote abweicht: erst dokumentieren, dann klären.
- Kein Force-Push auf geteilten Branches ohne ausdrückliche Freigabe.

## 6. Dokumentation aktualisieren

Typische Ziele laut SKILL.md:

- `DOKUMENTATION/Projektbetrieb/Versionen.md` – neue Version, Datum, Änderungen
- `DOKUMENTATION/Projektbetrieb/Backups.md` – Backup-Protokoll
- `DOKUMENTATION/Projektbetrieb/Deployment.md` – letzter Deploy-Stand
- `CHANGELOG.md` – neuer Eintrag mit Datum und Änderungsliste
- `README.md` – Versions-Badge oder Changelog-Abschnitt, falls vorhanden

Der Agent schreibt detailliert: was wurde geändert, welche Version ist jetzt aktiv, welche Tests wurden ausgeführt und was war das Ergebnis, was ist offen geblieben.

Keine Secrets, internen Serverpfade, Zugangsdaten oder personenbezogenen Daten in die Dokumentation schreiben.

## 7. Lokales Backup erstellen und 8. Ältere Backups löschen

Details zu Backup-Namensschema, Retention und sicherem Löschen: [[Backups und Aufraeumen]].

## 9. Ordner aufräumen und Speicherplatz sparen

Details zu sicheren und tabu Löschkandidaten: [[Backups und Aufraeumen]].

## Abschlussbericht

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Der Abschlussbericht enthält laut SKILL.md knapp:
>
> - Projektname und neuer Versionsstand
> - Ausgeführte Tests und Ergebnis
> - Commit-Hash und Push-Status
> - Aktualisierte Dokumentationsdateien
> - Backup-Pfad, Umfang, Hash und Retention-Entscheidung
> - Freigegebener Speicherplatz
> - Bekannte Restrisiken oder bewusst offene Punkte
