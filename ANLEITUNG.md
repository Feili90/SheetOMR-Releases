# SheetOMR 3.0 · Kurzanleitung

[Zurück zur Übersicht](README.md) · [Pakete herunterladen](https://github.com/Feili90/SheetOMR-Releases/releases/tag/v3.0.0)

## 1. Das Beispiel prüfen

Wähle **Beispiel öffnen**. Auf dem ersten Bogen siehst du bei Frage 3 zwei Kreuze. Wähle **Unleserlich**, wenn du keine eindeutige Korrektur erkennst. Klicke dann auf **Nächster Prüfpunkt**. Kontrolliere die zwei leeren Antworten und wähle jeweils **Leer bestätigen**. Mit **Zurücksetzen** kannst du eine manuelle Entscheidung zurücknehmen.

Um auch den Import zu testen, erstelle ein **neues Projekt** mit der Vorlage **Seminarfeedback**. Wähle unter **Bögen einlesen** beide Dateien aus dem mitgelieferten Ordner `Beispieldaten/Scans`. Du solltest drei Seiten mit insgesamt drei offenen Prüfpunkten sehen.

## 2. Einen eigenen Bogen vorbereiten

1. Lade unter **Vorlagen → Neue Vorlage** eine leere Formularseite. Wähle einen Bogen mit gleich großen, quadratischen Kästchen und genau einer erlaubten Antwort je Frage.
2. Stelle die Kästchengröße in Pixeln ein und wähle **Felder suchen**. Beim Beispiel sind es 33 Pixel. Klicke die Kästchen in Antwortreihenfolge an. Du kannst Mittelpunkte selbst setzen und verschieben.
3. Beschrifte Frage und Antwortmöglichkeiten. Wähle **Weitere Frage** und wiederhole den Vorgang. Falls eine frühere Antwort eine Folgefrage ausschließt, hinterlege eine Sprungregel.
4. Speichere die Vorlage und erstelle damit ein Projekt. Die Bearbeitung einer vorhandenen Vorlage erzeugt eine Kopie. Bestehende Projekte behalten den bisherigen Stand.

![Feldplan für den Seminarbogen](docs/media/vorlage.png)

Pro Seitenlayout brauchst du ein eigenes Projekt. Bei einem zweiseitigen Fragebogen mit unterschiedlichen Vorder- und Rückseiten trenne die Seiten vor dem Import. Halte die Zuordnung der Seiten unabhängig fest.

## 3. Stapel einlesen und kontrollieren

Verwende **Bögen einlesen** für PDF, TIFF, PNG, JPEG, BMP oder WebP. PDF und TIFF dürfen mehrere Seiten enthalten. Die Grenzen liegen bei 128 MiB je Datei und 65 Megapixeln pro Rasterseite. Gib verschiedenen Dateien eindeutige, pseudonymisierte Namen. Identische Dateien erkennt die App innerhalb eines Projekts wieder. Ein neuer Scan desselben Blattes kann dagegen doppelt gezählt werden.

Vergleiche Seitenzahl und Fehlerprotokoll mit den Originalen. Prüfe leere, mehrfach markierte und unsichere Antworten. Die Prozentangabe beschreibt den Anteil zusätzlicher dunkler Pixel im Kästchen. Sie gibt keine Erkennungswahrscheinlichkeit an. Vergleiche bei jedem neuen Layout auch eine Stichprobe automatisch übernommener Werte mit den Originalen.

Für optionale Textfelder benötigst du lokal Tesseract mit deutschem Sprachpaket. Kontrolliere Textwerte separat. Sie zählen nicht zu den offenen Ankreuzfeldern.

## 4. Die Ergebnisse weiterverwenden

Unter **Export** erzeugst du sechs CSV-Dateien oder eine Excel-Arbeitsmappe mit sechs Tabellen. Der Export ist auch mit offenen Prüfpunkten möglich. Prüfe vor der Auswertung die Spalte `offen` in *Fragen*.

| Tabelle | Inhalt |
| --- | --- |
| Antworten | Eine Zeile je Seite mit Antwortnummern und Status |
| Fragen | Eine Zeile je Frage und Seite, mit Erkennung, Entscheidung und Prüfstatus |
| Felder | Messwerte und Klassifikation jedes Kästchens |
| Fehler | Abgelehnte Seiten und Fehlergründe |
| Korrekturen | Änderungen mit Zeitstempel und vorherigem Wert |
| Textfelder | Optionale Texterkennung zur manuellen Kontrolle |

In `eingabe` bedeutet 0 „leer bestätigt“, −1 „unleserlich“ und eine positive Zahl die gewählte Antwortposition ab 1. Ein fehlender Wert steht für keine manuelle Eingabe. Antwortnummern sind keine validierten Skalenwerte. Die Datei `Lauf.json` dokumentiert unter anderem Feldplan und Programmversion.

## 5. Daten sichern

Schließe SheetOMR und sichere den gesamten Ordner `SheetOMR` im Benutzerprofil. Unter Windows findest du ihn über `%USERPROFILE%\SheetOMR`, auf dem Mac über **Gehe zu → Gehe zum Ordner** mit `~/SheetOMR`. Die Datenbank heißt `projekte.sqlite3`. Ergebnisse liegen unter `Exporte`. Bewahre Originalscans separat auf. Das Löschen eines Projekts entfernt weder die Vorlagen noch die Quelldateien oder Exporte.

Die Datenbank enthält unter anderem Dateinamen, Leervorlagen, Bildausschnitte und gegebenenfalls Textwerte. Die App hat keine eigene Anmeldung oder Datenverschlüsselung. Die lokale Oberfläche ist während der Laufzeit auf dem Rechner erreichbar. Verwende für Tests künstliche Daten. Verarbeite sensible Unterlagen nur in einer dafür freigegebenen Umgebung.

[Öffentliches Feedback](https://github.com/Feili90/SheetOMR-Releases/issues/new) bitte ausschließlich mit künstlichen Beispielen und ohne persönliche Informationen.
