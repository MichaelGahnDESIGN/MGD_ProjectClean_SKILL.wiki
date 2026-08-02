# ProjectClean-Skill Wiki

Willkommen im Wiki zum **ProjectClean-Skill**.

Der Skill ist ein allgemeiner Abschluss- und Aufräum-Skill für KI-Agenten. Er führt ein Projekt durch einen kontrollierten Abschluss-Workflow: Versionsnummer erhöhen, testen, committen, pushen, Dokumentation aktualisieren, lokales Backup erstellen, alte Backups löschen und den Projektordner aufräumen.

Er ist bewusst projektneutral gehalten und funktioniert mit beliebigen Stacks, Versionsdateien, Testbefehlen und Dokumentationsstrukturen.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Der Skill ist ein normales Markdown-Repository. Er
> muss einmalig in den Skill-Ordner deiner Agentenumgebung geklont werden,
> bevor `/projectclean` funktioniert. Details in [[Schnellstart]].

## Für wen ist das gedacht?

Für Menschen, die mit KI-Agenten entwickeln und am Ende eines Arbeitsstands einen sauberen, dokumentierten und gesicherten Zustand herstellen wollen – ohne jeden Schritt manuell aufzählen zu müssen.

Der Skill ist besonders hilfreich, wenn:

- eine neue Version veröffentlicht werden soll,
- ein Projekt übergeben oder pausiert wird,
- Speicherplatz gespart werden soll,
- das lokale Backup-Archiv bereinigt werden soll,
- die Projektdokumentation nach einer Änderungsrunde aktualisiert werden soll.

## Der Ablauf in Kürze

Der Skill führt den Agenten durch neun Bereiche, in dieser Reihenfolge:

1. Projektkontext laden
2. Versionsnummer erhöhen
3. Tests ausführen
4. Committen
5. Pushen
6. Dokumentation aktualisieren
7. Lokales Backup erstellen
8. Ältere Backups löschen
9. Ordner aufräumen und Speicherplatz sparen

Details zu jedem Schritt stehen im [[Workflow]].

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Die Reihenfolge ist bindend: Backup vor Cleanup,
> Tests vor Commit. Diese Reihenfolge darf nicht vertauscht werden, auch wenn
> ein Nutzer nur „schnell aufräumen“ verlangt.

## Sicherheit

Play-Test-Daten, Backups und sensible Dateien dürfen nie das lokale System verlassen. Diese Regel ist bindend für den Agenten. Details und der vollständige Wortlaut stehen auf der Seite [[Sicherheit und Datenschutz]].

> [!WARNING]
> **⚠️ FALLSTRICK** — README-Verweise auf verwandte Projekte (z. B. der
> Pre-Push-Hook-Hinweis) nutzen uneinheitliche Repository-Namen. Details in
> [[Sicherheit und Datenschutz]].

## Schnellnavigation

- [[Schnellstart]]
- [[Workflow]]
- [[Versionsdateien]]
- [[Backups und Aufraeumen]]
- [[Sicherheit und Datenschutz]]

## Minimaler Start

```text
/projectclean
```

Oder gezielt einzelne Schritte:

```text
/projectclean
Erhöhe nur die Version, teste und committe. Backup und Cleanup später.
```
