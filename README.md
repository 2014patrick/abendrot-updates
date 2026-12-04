# Abendrot – Downloads und Updates

**Abendrot** von Sphere Interactive passt Farbtemperatur und Helligkeit des Bildschirms an die Tageszeit an (Windows 10/11).

## Herunterladen

➜ **[Abendrot.exe – neueste Version](https://github.com/2014patrick/abendrot-updates/releases/latest/download/Abendrot.exe)**

Alle Versionen und Neuerungen: [Releases](https://github.com/2014patrick/abendrot-updates/releases)

Starten, Standort wählen, «Installieren». Keine Adminrechte nötig. Installierte Versionen aktualisieren sich automatisch.

Notfall: Startmenü → «Abendrot – Farben zurücksetzen» setzt die Bildschirmfarben sofort auf neutral.

## Für Administratoren (stille Installation)

| Befehl | Wirkung |
|---|---|
| `Abendrot.exe --installieren --still [--ort Bern] [--kein-autostart] [--keine-auto-updates] [--starten]` | Für das aktuelle Konto, ohne Fenster |
| `Abendrot.exe --installieren --still --alle-benutzer [--ort Bern]` | Mit Adminrechten für alle Benutzer: Jeder bekommt Abendrot bei der Anmeldung im eigenen Profil (aktualisiert sich selbst) |
| `Abendrot.exe --deinstallieren --still` | Für das aktuelle Konto entfernen |
| `"%ProgramFiles%\Sphere Interactive\Abendrot\Abendrot.exe" --bereitstellung-entfernen --still` | Bereitstellung für alle Benutzer entfernen |

Statt `--ort` gehen auch eigene Koordinaten: `--breite 47,29 --laenge 7,72`.
Exitcodes: 0 gut, 1 Fehler, 2 ungültige Angaben, 3 laufendes Abendrot liess sich nicht beenden, 5 Adminrechte nötig.

## Was in diesem Repo liegt

| Datei | Zweck |
|---|---|
| `Abendrot.exe` | aktuelle Version |
| `update.txt` | Version, Grösse und SHA-256 der EXE |
| `update.txt.sig` | RSA-4096-Signatur von `update.txt` |
| `NEUERUNGEN.md` | Änderungen pro Version |

Die App installiert ein Update nur, wenn die Signatur zum eingebauten Schlüssel passt und Grösse sowie Prüfsumme stimmen. Releases werden automatisch angelegt, aber nur, wenn genau diese Prüfung besteht.
