# nvoicer

nvoicer ist ein Rechnungsprogramm für Selbstständige und kleine Firmen in Deutschland, als App für Mac und Windows. Hier liegen die fertigen Apps zum Herunterladen und die Listen, über die sich installierte Apps selbst aktualisieren. Der Quellcode ist nicht öffentlich.

> nvoicer ist in der Testphase. Für den Alltag funktioniert es, aber Abläufe und Oberfläche ändern sich noch. Lege regelmäßig Backups an (die App hilft dabei).

## Was nvoicer kann

- Rechnungen und Angebote als PDF, mit fortlaufenden Nummern und einem Register aller Rechnungen
- E-Rechnung nach EN 16931: ZUGFeRD im PDF, auf Wunsch zusätzlich XRechnung
- Kleinunternehmer (§ 19 UStG) und Regelbesteuerung, Rabatte, Skonto, QR-Code für die Überweisung
- Versand per E-Mail aus dem eigenen Postfach, über das Mailprogramm, per WhatsApp oder über das Teilen-Menü
- Zahlungseingänge, Teilzahlungen, Vorschläge für Zahlungserinnerung und Mahnung
- Angebote mit optionalen Positionen, die mit einem Klick zur Rechnung werden
- Startseite mit offenen, überfälligen und noch nicht versendeten Rechnungen, Liste mit Filtern und Export als Excel oder CSV

Rechnungen, Kunden und PDFs bleiben auf deinem Rechner. Ins Internet geht nvoicer nur für die Anmeldung, die Suche nach Updates und wenn du eine Mail versendest.

## Anmeldung und Testphase

Du meldest dich mit deiner E-Mail-Adresse und einem Code an, den nvoicer dir schickt. Ein Passwort gibt es nicht. Ab der ersten Anmeldung kannst du 30 Tage alles nutzen, auf bis zu drei Geräten. Danach kannst du deine Daten weiter ansehen, exportieren und sichern, aber nichts mehr anlegen oder ändern.

Für die Anmeldung speichern wir deine E-Mail-Adresse, das Ende der Testphase und deine Geräte (System, Version der App, zuletzt genutzt). Einmal angemeldet, arbeitest du bis zu 30 Tage ohne Internet weiter.

## Herunterladen

| | Download | Voraussetzung |
|---|---|---|
| Mac | [nvoicer.dmg](https://github.com/lukas-tr8/nvoicer-updates/releases/latest/download/nvoicer.dmg) | Mac mit Apple-Chip (M1 oder neuer), macOS 12 oder neuer |
| Windows | [nvoicer-setup.exe](https://github.com/lukas-tr8/nvoicer-updates/releases/latest/download/nvoicer-setup.exe) | Windows 10 oder 11, 64 Bit |

Ältere Versionen und die Änderungen jeder Version stehen unter [Releases](https://github.com/lukas-tr8/nvoicer-updates/releases). Einträge mit „Pre-release“ sind Testbauten und nicht für den Alltag gedacht.

## Installieren

**Mac:** Die DMG öffnen und nvoicer in den Ordner „Programme“ ziehen. Die App ist mit einer Developer ID signiert und von Apple geprüft, sie öffnet sich ohne Warnung. Updates funktionieren nur, wenn nvoicer in „Programme“ liegt.

**Windows:** Den Installer starten. Er ist noch nicht signiert, deshalb warnt Windows SmartScreen beim ersten Mal: „Weitere Informationen“ und dann „Trotzdem ausführen“ wählen. Administratorrechte braucht die Installation nicht.

## Updates

nvoicer sucht einmal am Tag nach einer neuen Version und fragt, bevor es sie installiert. Sofort prüfen lässt sich das im Menü („Nach Updates suchen …“). Vor dem ersten Start einer neuen Version sichert nvoicer alle Daten im Backup-Ordner.

Jedes Update ist zusätzlich digital signiert. Die App installiert nur Updates, deren Signatur zu dem Schlüssel passt, der in ihr eingebaut ist. Eine fremde Datei an dieser Stelle würde sie ablehnen.

## Was in diesem Repository liegt

- `appcast.xml` und `appcast-windows.xml`: die Update-Listen, die Mac- und Windows-App abfragen
- `appcast-test.xml` und `appcast-windows-test.xml`: dasselbe für Testbauten
- die Releases mit den Installationsdateien

Alles hier legt der Veröffentlichungsablauf automatisch an. Bitte keine Dateien umbenennen oder verschieben, sonst finden installierte Apps ihre Updates nicht mehr.

## Kontakt und Feedback

Fragen, Fehler und Wünsche am liebsten direkt aus der App: Menü „Hilfe“ → „Kontakt und Feedback …“. Die App trägt dabei Version und Bau-Kennung in die Mail ein.

Webseite: nvoicer.com (im Aufbau)
