# Lizenzen und Herkunft

## SVG-Animator

© 2026 Physikalis ([physikalis.de](https://physikalis.de)), GNU General Public License, Version 3 oder später (GPL-3.0-or-later), siehe [LICENSE](LICENSE).

Vollständig eigener Code, keine Fremdbibliotheken: Pfadrechnung und Morphen, Animationskern, SMIL-Ausgabe, Lottie-Ausgabe sowie die Kodierer für GIF, APNG, WebP, MP4 und ZIP. Eigene Umsetzung nach den Formatbeschreibungen, kein Code übernommen:

- SVG 1.1/2 und SMIL Animation: W3C, https://www.w3.org/TR/SVG11/animate.html
- GIF89a: CompuServe, https://www.w3.org/Graphics/GIF/spec-gif89a.txt (LZW-Verfahren; das Patent ist seit 2004 abgelaufen)
- APNG: https://wiki.mozilla.org/APNG_Specification; PNG: W3C, https://www.w3.org/TR/png/
- WebP-Container (RIFF, ANIM/ANMF): https://developers.google.com/speed/webp/docs/riff_container; die Einzelbilder kodiert der Browser selbst (canvas.toBlob)
- MP4/ISO-BMFF (ISO/IEC 14496-12/-15); das Video (H.264) kodiert der Browser über die WebCodecs-Schnittstelle, ersatzweise WebM über MediaRecorder
- Lottie (Bodymovin-JSON): Lottie Animation Community, https://lottie.github.io/lottie-spec/
- Bewegungskurven nach CSS Easing Functions (W3C) und den bekannten Penner-Gleichungen (als Bézier-Näherung, eigene Werte)
- Einlesen von CSS-animierten SVG (z. B. aus SVGator): eigene Auswertung von CSS-Keyframes; Markennamen dienen nur der Beschreibung der Kompatibilität

Die Übersetzungen ins Englische und Spanische (`animator-texte.js`) sind eigene Übersetzungen.

Ausgenommen ist der Name „Physikalis“: alle Rechte vorbehalten.
