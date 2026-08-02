# Schnellstart

Der Skill ist ein normales Markdown-Skill-Repository für Claude Code und ChatGPT Codex.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Die Installation ist ein einmaliger, manueller
> Schritt: Repository in den Skill-Ordner deiner Umgebung klonen. Ein
> Paketmanager oder Installer existiert laut Repository nicht.

## Installation

```bash
# Claude Code
git clone https://github.com/MichaelGahnDESIGN/ProjectClean-Skill.git ~/.claude/skills/projectclean

# ChatGPT Codex
git clone https://github.com/MichaelGahnDESIGN/ProjectClean-Skill.git ~/.codex/skills/projectclean
```

> [!WARNING]
> **⚠️ FALLSTRICK** — Die Klon-Befehle in der README verweisen auf
> `github.com/MichaelGahnDESIGN/ProjectClean-Skill`. Der tatsächliche
> Git-Remote dieses Repositories lautet jedoch
> `github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL` (mit `MGD_`-Präfix
> und Unterstrich statt Bindestrich vor „SKILL"). Prüfe vor dem Klonen, welche
> der beiden Adressen tatsächlich erreichbar ist.

## Erster Einsatz

Danach in einem beliebigen Projekt:

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Kopierfertiger Prompt für den vollständigen Ablauf:
>
> ```text
> /projectclean
> ```

Oder gezielt einzelne Schritte:

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Kopierfertiger Prompt für Teilschritte:
>
> ```text
> /projectclean
> Erhöhe nur die Version, teste und committe. Backup und Cleanup später.
> ```

## Slash-Command-Vorlagen

```text
.claude/commands/projectclean.md
.codex/commands/projectclean.md
```

Diese Dateien sorgen dafür, dass `/projectclean` in Claude Code und ChatGPT Codex als direkter Befehl erkannt wird.

## Repository-Struktur

```text
ProjectClean-Skill/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
├── .claude/
│   └── commands/
│       └── projectclean.md
└── .codex/
    └── commands/
        └── projectclean.md
```

## Updates

```bash
# Claude Code
cd ~/.claude/skills/projectclean && git pull

# ChatGPT Codex
cd ~/.codex/skills/projectclean && git pull
```
