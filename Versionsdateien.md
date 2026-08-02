# Versionsdateien

Der Skill erkennt und aktualisiert automatisch mehrere gängige Versionsdateien.

| Stack | Datei |
| --- | --- |
| Node.js / TypeScript | `package.json` |
| Python | `pyproject.toml`, `setup.py` |
| Flutter / Dart | `pubspec.yaml` |
| Rust | `Cargo.toml` |
| Allgemein | `VERSION` |

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Wenn mehrere Versionsdateien in einem Projekt
> vorhanden sind, werden laut README alle synchron aktualisiert.

## Erkannte Felder je Datei

- `package.json` → `"version": "x.y.z"`
- `VERSION` → einzeilige Versionsdatei
- `pubspec.yaml` → `version: x.y.z`
- `pyproject.toml` → `version = "x.y.z"`
- `Cargo.toml` → `version = "x.y.z"`

## Vorgehen bei mehreren Versionsdateien

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Wenn mehrere Versionsdateien existieren, prüfe
> zuerst, ob sie synchron sind, und aktualisiere sie dann gemeinsam. Wenn
> unklar ist, ob MAJOR, MINOR oder PATCH erhöht werden soll, frage kurz nach.

Semantic Versioning (`MAJOR.MINOR.PATCH`) wird laut SKILL.md empfohlen, ist aber nicht zwingend vorgeschrieben – die Versionsnummer wird nach dem jeweiligen Projekt-Schema erhöht.

## Beispiel aus diesem Repository

Dieses Repository selbst nutzt zwei Versionsdateien parallel, die synchron gepflegt werden:

```text
VERSION       → 1.0.1
package.json  → "version": "1.0.1"
```

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Änderungen an der Version werden laut `CHANGELOG.md`
> dieses Repositories zusätzlich als Changelog-Eintrag mit Datum und
> Kategorie (Added/Changed/Fixed/Security) dokumentiert – siehe
> `CHANGELOG.md` im Repository.
