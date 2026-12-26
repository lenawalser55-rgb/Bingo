# Bingo – gemeinsam lernen

Eine kostenlose, browserbasierte Bingo-App für den Unterricht auf allen Schulstufen. Kinder üben Wörter, Buchstaben und Bilder auf gedruckten oder digitalen Bingokarten.

## Funktionen

- Wörter und Buchstaben als Liste eingeben (ein Begriff pro Zeile)
- Bilder hochladen oder aus der Zwischenablage einfügen
- 1 bis 100 verschiedene Bingokarten erstellen
- Automatische Kartengrösse von 2 × 2 bis 5 × 5 Feldern
- Bingokarten als PDF herunterladen und ausdrucken (zwei Karten pro A4-Seite)
- Begriffe und Bilder zufällig und ohne Wiederholungen ziehen
- Bereits gezogene Inhalte anzeigen
- Digitale Karten per QR-Code oder HTML-Datei teilen
- Felder antippen, um sie anzukreuzen; Bingo wird automatisch erkannt
- Neue Spielrunden mit denselben Inhalten starten

## Einrichtung mit GitHub Pages

1. Die Datei `index.html` in das Hauptverzeichnis eines GitHub-Repositorys hochladen.
2. Im Repository **Settings → Pages** öffnen.
3. Als Quelle **Deploy from a branch** auswählen.
4. Den gewünschten Branch (z. B. `main`) und den Ordner `/ (root)` auswählen.
5. Auf **Save** klicken.
6. Die angezeigte GitHub-Pages-Adresse öffnen, sobald die Veröffentlichung abgeschlossen ist.

Die App kann auch lokal geöffnet werden. In diesem Fall ist keine Installation notwendig.

## Anleitung für Lehrpersonen

1. Die gewünschten Begriffe oder Buchstaben eingeben und optional Bilder hinzufügen.
2. Die Anzahl Kinder auswählen.
3. **Karten als PDF** für den Ausdruck oder **Digitale Karten teilen** für Tablets auswählen.
4. **Bingo starten** drücken und nacheinander die Begriffe oder Bilder ziehen.
5. Gewonnen hat, wer eine vollständige waagrechte, senkrechte oder diagonale Reihe angekreuzt hat.
6. Mit **Neustart** eine neue Runde beginnen. Die Inhalte und Kartenzuteilungen bleiben dabei erhalten.

Bei digitalen Karten wählen die Kinder jeweils eine unterschiedliche Kartennummer. Vor einer neuen Runde löschen sie ihre Kreuze mit **Kreuze löschen**.

## Digitale Karten und QR-Code

Für die Nutzung des QR-Codes muss die App über eine erreichbare Webadresse, beispielsweise GitHub Pages, geöffnet sein.

Die Spielinhalte sind im Freigabelink enthalten. Bei umfangreichen Bilder-Bingos kann der QR-Code deshalb zu gross werden. In diesem Fall können die digitalen Karten als eigenständige HTML-Datei heruntergeladen und an die Tablets weitergegeben werden.

Es gibt keine Live-Synchronisierung zwischen den Geräten. Die Lehrperson leitet die Spielrunde, und die Kinder markieren die Felder selbst.

## Datenschutz und Technik

- Kein Login, keine Namen und keine Datenbank.
- Keine Speicherung der Spieldaten durch die App. Die Inhalte gehen beim Neuladen der Vorbereitungsseite verloren.
- Inhalte werden lokal im Browser verarbeitet und nicht an einen zusätzlichen Dienst übertragen.
- Die komplette App besteht aus einer einzigen HTML-Datei mit eingebettetem CSS und JavaScript.
- Keine externen Bibliotheken, Schriftarten oder Laufzeitabhängigkeiten.
- Ausgelegt für Laptops und Tablets mit modernen Browsern.
- Sprache: Deutsch (Schweizer Rechtschreibung).

GitHub Pages stellt lediglich die App-Datei bereit. Freigabelinks und exportierte Dateien enthalten die jeweiligen Spielinhalte; deshalb sollten keine vertraulichen Informationen darin verwendet werden.

## Dateien

| Datei | Beschreibung |
| --- | --- |
| `index.html` | Vollständige Bingo-App |
| `README.md` | Anleitung und Dokumentation |

## Version

Version 1.0 – erste einfache Version. Die Spiellogik und PDF-Erstellung wurden funktional geprüft; ein vollständiger Browser- und Tablet-Praxistest steht noch aus.

Der eingebettete QR-Code-Encoder basiert auf QRCode for JavaScript von Kazuhiko Arase (MIT-Lizenz). Der Lizenzhinweis ist in der HTML-Datei enthalten.
