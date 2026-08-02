# Backups und Aufräumen

Der Skill sichert erst, dann löscht er. Diese Reihenfolge ist laut SKILL.md nicht verhandelbar.

## Lokales Backup erstellen

- Backup-Pfad aus Projektdokumentation ableiten oder beim Nutzer erfragen.
- Backup-Name mit Datum und Versionsnummer: `Projektname_v1.2.0_YYYY-MM-DD.zip` oder vergleichbares Schema.
- Datenbankdump einschließen, wenn eine Datenbank betroffen ist.
- Uploads, Medien oder andere nutzergenerierte Inhalte einschließen, wenn sie nicht reproduzierbar sind.
- Hashmanifest (SHA-256 oder gleichwertig) erstellen und prüfen.
- Backup-Pfad und Hash im Abschlussbericht nennen.

## Ältere Backups löschen

> [!WARNING]
> **⚠️ FALLSTRICK** — Der Skill löscht nur unter diesen Bedingungen:
>
> - Alle vorhandenen Backups der betroffenen Familie werden zuerst nach Datum
>   sortiert aufgelistet.
> - Es werden mindestens die letzten 3 vollständigen, geprüften Backups
>   behalten.
> - Gelöscht werden nur ältere Backups, die eindeutig von neueren vollständig
>   abgedeckt werden.
> - Nie gelöscht werden: Backups, die als Restore-Punkte in der Dokumentation
>   referenziert sind; unvollständige oder ungeprüfte Backups; Backups mit
>   rechtlich relevanten Inhalten ohne Freigabe.

Der Agent dokumentiert, welche Backups gelöscht wurden und warum.

## Ordner aufräumen und Speicherplatz sparen

Vor dem Löschen erstellt der Agent laut SKILL.md eine Inventarliste.

### Typische Kandidaten für sicheres Löschen

- `node_modules/`, `.venv/`, `.dart_tool/`, `vendor/` – reproduzierbar über Paketmanager
- Build-Artefakte: `dist/`, `build/`, `.build/`, `target/` – reproduzierbar über Build-Befehle
- Cache-Verzeichnisse: `.cache/`, `__pycache__/`, `.parcel-cache/`
- Temporäre Dateien: `*.log`, `*.tmp`, `.DS_Store`, `Thumbs.db`
- Alte Worktrees und zusammengeführte lokale Branches

### Niemals löschen

> [!WARNING]
> **⚠️ FALLSTRICK** — Diese Kategorien sind laut SKILL.md ausdrücklich vom
> automatischen Löschen ausgenommen:
>
> - Nutzeruploads, Medien oder Rechnungsdaten ohne klare Freigabe
> - Unbekannte Dateien, die Secrets oder persönliche Daten enthalten könnten
> - Dateien, die in der Dokumentation als Restore-Punkt referenziert sind
> - Dateien, deren Zweck unklar ist – hier fragt der Agent lieber kurz nach

Am Ende berichtet der Agent, wie viel Speicherplatz freigegeben wurde.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Das mitgelieferte `.gitignore` dieses Repositories
> schließt bereits typische Backup- und Cleanup-Kandidaten wie `BACKUPS/`,
> `*.backup`, `*.bak`, `coverage/`, `screenshots/` und `PlayTest*/` aus. Es
> ist ein Beispiel für ein Projekt, das mit diesem Skill gepflegt wird, nicht
> Teil des Skill-Verhaltens selbst.
