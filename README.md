# SVG-Animator

Ein Werkzeug für den Unterricht: SVG-Grafiken mit Schlüsselbildern animieren und als animierte Grafik oder Video speichern, ohne Konto und ohne Wasserzeichen.

**Online ausprobieren:** [physikalis.de/werkzeuge/svg-animator](https://physikalis.de/werkzeuge/svg-animator/)

![SVG-Animator: schiefer Wurf mit Stroboskop, der Ball als Bildfolge entlang der Wurfparabel](vorschau.png)

## Was es kann

- Schlüsselbilder auf einer Zeitleiste für Position, Drehung, Skalierung, Scherung, Deckkraft, Füllung und Kontur (auch Farbverläufe), Strichlänge, Form (Morphen) und Bewegung entlang eines Pfads
- Übergänge von linear bis Bézier, dazu Bewegungsgesetze für die Physik: gleichförmig, gleichmäßig beschleunigt oder abgebremst, Aufprall, gedämpfte Schwingung, Pendel, Stufen
- Für die Physik außerdem: Linie zeichnen, wachsender Vektorpfeil, Zeitmarken und Stroboskop (Kopien in festen Zeitabständen)
- Öffnet eigene SVG-Grafiken und animierte SVG mit CSS-Animation (z. B. aus SVGator) und übernimmt deren Schlüsselbilder zum Weiterbearbeiten
- Export als animierte SVG (SMIL, auf Wunsch mit eingebettetem Projekt zum Wiederöffnen), Lottie (JSON), MP4-Video, GIF, APNG, WebP, PNG-Einzelbilder (ZIP) und Standbild
- Oberfläche auf Deutsch, Englisch und Spanisch

Alles läuft im Browser. Grafiken und Projekte verlassen das Gerät nicht.

## Selbst starten

`index.html` im Browser öffnen, am besten über einen kleinen Webserver, zum Beispiel:

```
python -m http.server
```

und dann <http://localhost:8000/> aufrufen. Die Sprache wählt `?sprache=de`, `?sprache=en` oder `?sprache=es`, sonst gilt die des Browsers. Für den MP4-Export braucht der Browser die WebCodecs-Schnittstelle; fehlt sie, entsteht ein WebM-Video.

Auf physikalis.de läuft das Werkzeug als Block im WordPress-Plugin „Physikalis – Werkzeuge“. Dieses Repository enthält nur das Werkzeug selbst.

## Dateien

| Datei | Inhalt |
|---|---|
| `svg-animator.js` | Oberfläche: Bühne, Ebenen, Eigenschaften, Zeitleiste, Übergangs-Editor, Exportdialog |
| `svg-animator.css` | Gestaltung |
| `animator-kern.js` | Szene, Spuren, Übergänge, Farbverläufe, Einlesen von CSS-Animationen |
| `animator-export.js` | SVG mit SMIL, Standbild, Bildfolgen |
| `schrift.js` | Liest Buchstabenumrisse aus TrueType-Schriftdateien (für Texte in Lottie) |
| `lottie.js` | Lottie-Ausgabe; Texte werden zu Formen |
| `kodierer.js` | GIF, APNG, WebP, MP4 und ZIP |
| `pfade.js` | Pfadrechnung und Morphen |
| `animator-texte.js` | englische und spanische Texte der Oberfläche |

## Lizenz

© 2026 Physikalis ([physikalis.de](https://physikalis.de)), GNU General Public License, Version 3 oder später (GPL-3.0-or-later), siehe [LICENSE](LICENSE). Die erzeugten Animationen gehören dir und sind frei verwendbar.

Es werden keine Fremdbibliotheken verwendet; alle Formate sind nach ihren offenen Beschreibungen selbst umgesetzt. Einzelheiten in [LIZENZEN.md](LIZENZEN.md).
