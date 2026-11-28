# Abendrot – Downloads und Updates

**Abendrot** von Sphere Interactive passt Farbtemperatur und Helligkeit des Bildschirms an die Tageszeit an (Windows 10/11).

## Herunterladen

➜ **[Abendrot.exe – neueste Version](https://github.com/2014patrick/abendrot-updates/releases/latest/download/Abendrot.exe)**

Alle Versionen und Neuerungen: [Releases](https://github.com/2014patrick/abendrot-updates/releases)

Starten, Standort wählen, «Installieren». Keine Adminrechte nötig. Installierte Versionen aktualisieren sich automatisch.

## Was in diesem Repo liegt

| Datei | Zweck |
|---|---|
| `Abendrot.exe` | aktuelle Version |
| `update.txt` | Version, Grösse und SHA-256 der EXE |
| `update.txt.sig` | RSA-4096-Signatur von `update.txt` |
| `NEUERUNGEN.md` | Änderungen pro Version |

Die App installiert ein Update nur, wenn die Signatur zum eingebauten Schlüssel passt und Grösse sowie Prüfsumme stimmen. Releases werden automatisch angelegt, aber nur, wenn genau diese Prüfung besteht.
