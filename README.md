![SheetOMR 3.0 · Vom Kreuz zur Tabelle. Ankreuzbögen lokal auswerten und prüfen.](docs/media/titel.svg)

**SheetOMR** liest angekreuzte Antworten aus gescannten Papierfragebögen. Du prüfst unklare Stellen direkt am Bild und exportierst die Antworten für Excel oder R. Die Auswertung läuft auf deinem Rechner, auch ohne Internetverbindung.

## Download

| System | Download | Erste Schritte |
| --- | --- | --- |
| Windows 11 · x64 | **[Setup · 74 MiB](https://github.com/Feili90/SheetOMR-Releases/releases/download/v3.0.0/SheetOMR-3.0-Windows-x64-Setup.zip)** | ZIP entpacken, Setup ausführen und SheetOMR im Startmenü öffnen. |
| Windows 11 · x64 | **[Portable · 103 MiB](https://github.com/Feili90/SheetOMR-Releases/releases/download/v3.0.0/SheetOMR-3.0-Windows-x64-Portable.zip)** | ZIP vollständig entpacken. `SheetOMR.exe` und den Ordner `_internal` zusammenlassen. |
| macOS 15 oder neuer · Apple Silicon | **[Mac-App · 83 MiB](https://github.com/Feili90/SheetOMR-Releases/releases/download/v3.0.0/SheetOMR-3.0-Mac-arm64.zip)** | ZIP entpacken und `SheetOMR.app` öffnen. |

[Version 3.0.0](https://github.com/Feili90/SheetOMR-Releases/releases/tag/v3.0.0) · [SHA-256-Prüfsummen](https://github.com/Feili90/SheetOMR-Releases/releases/download/v3.0.0/SHA256SUMS.txt) · [Kurzanleitung](ANLEITUNG.md) · [Feedback geben](https://github.com/Feili90/SheetOMR-Releases/issues/new)

Python ist enthalten. Unter Windows wird die Microsoft Edge WebView2 Runtime benötigt. Die Windows-Pakete sind unsigniert. Die Mac-App ist lokal signiert und nicht von Apple notarisiert. Das Betriebssystem kann den Start blockieren. Lass die Schutzfunktionen aktiviert.

## Wenn zwei Kreuze in einer Zeile stehen

Auf dem ersten Beispielbogen sind bei „Tempo und Pausen“ die Antworten 2 und 4 markiert. SheetOMR zeigt beide Ausschnitte nebeneinander und hält die Frage offen. Vergleiche sie mit dem Original. Ist keine eindeutige Korrektur erkennbar, wähle **Unleserlich**. Die ursprüngliche Erkennung bleibt neben deiner Entscheidung erhalten.

[![Die Prüfansicht zeigt auf dem ersten Seminarbogen zwei Kreuze bei Frage 3 und eine leere Zeile bei Frage 6.](docs/media/pruefen.png)](docs/media/pruefen.png)

## In zwei Minuten ausprobieren

1. **Beispiel öffnen** lädt drei künstliche Seminarbögen mit je sieben Fragen.
2. Kläre das Doppelkreuz. Gehe mit **Nächster Prüfpunkt** zu den beiden leeren Antworten und wähle nach der Sichtprüfung jeweils **Leer bestätigen**.
3. Wähle **Export** und dann **CSV für R** oder **Excel-Arbeitsmappe**. In der Tabelle *Fragen* findest du 21 Zeilen mit den Antworten. Die Tabelle *Korrekturen* dokumentiert deine drei Entscheidungen.

<details>
<summary><strong>Eigene Vorlagen erstellen</strong></summary>

Lade eine leere Seite, markiere die Kästchen in Antwortreihenfolge und beschrifte die Fragen. Unter **Bögen einlesen** kannst du anschließend ausgefüllte Bilder, PDF- oder TIFF-Stapel mit demselben Layout laden.

![Vorlageneditor mit dem leeren Seminarbogen und 35 zugeordneten Kästchen](docs/media/vorlage.png)

</details>

<details>
<summary><strong>Ergebnisse exportieren</strong></summary>

Das Ergebnis enthält sechs Tabellen mit Antworten, Fragen, Feldmessungen, Fehlern, Korrekturen und optionalen Textfeldern. Offene Prüfpunkte bleiben gekennzeichnet.

![Im Exportdialog stehen CSV für R und eine Excel-Arbeitsmappe zur Auswahl.](docs/media/export.png)

</details>

## Für welche Bögen eignet sich SheetOMR?

Für gedruckte Formulare mit gleich großen quadratischen Kästchen und einer zulässigen Antwort pro Frage. Jedes Projekt verwendet ein Seitenlayout. Vergleiche auch eine Stichprobe der eindeutigen Antworten mit dem Original. SheetOMR berechnet keine Fragebogenscores und ist nicht klinisch validiert.

**Lokale Daten** liegen im Ordner `SheetOMR` deines Benutzerprofils. Auch die portable Version speichert dort. Die Anwendung hat keine eigene Datenverschlüsselung oder Benutzeranmeldung.

## Feedback

[Fehler melden oder eine Funktion vorschlagen](https://github.com/Feili90/SheetOMR-Releases/issues/new). Gib möglichst die Version, dein Betriebssystem und die Schritte zum Nachstellen an. Beiträge sind öffentlich. Verwende ausschließlich künstliche Beispiele und entferne persönliche Angaben aus Screenshots und Dateipfaden.
