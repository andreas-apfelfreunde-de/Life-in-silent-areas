# Life in silent areas

Ein kleines mathematisches Spiel für Papier und Stift. Du legst nur fest, wie breit das Spielfeld ist. Alles Weitere folgt aus wenigen festen Regeln. Dabei entsteht Zeile für Zeile ein Muster aus verbundenen Kreisen und leeren Flächen.

![Spielfeld mit 40 Spalten und 24 Zeilen: verbundene Kreise und leere Flächen](bilder/beispiel.svg)

## Zum Namen

Der Titel war die Idee einer damaligen Studienkollegin. Die Kreise sind lebende Zellen, die sich mit anderen Zellen verbinden. Die »silent areas« sind das gesamte Spielfeld, auf dem dieses Leben entsteht. Und die Anfangsbuchstaben ergeben zusammen LISA. Lass uns also LISAs erstellen!

## Spielfeld

Du brauchst kariertes Papier. Lege vor Beginn die Anzahl der Spalten fest. Die Anzahl der Zeilen ist offen.

**Nachbarn** eines Kästchens sind alle Kästchen, die es an einer Seite oder an einer Ecke berühren. Das sind bis zu acht, denn die Diagonalen zählen mit. Kästchen am Rand haben entsprechend weniger Nachbarn.

Jedes Kästchen hat einen von drei Status:

- **leer**
- **offener Kreis:** Der Kreis hat höchstens 2 Verbindungen.
- **ausgefüllter Kreis:** Der Kreis hat 3 oder mehr Verbindungen.

![Die acht Nachbarn eines Kästchens und die drei Status](bilder/grundlagen.svg)

## Ablauf

Zu Beginn sind alle Kästchen leer. Bearbeite sie nacheinander wie beim Lesen: jede Zeile von links nach rechts, die Zeilen von oben nach unten.

Prüfe bei jedem Kästchen, ob einer seiner Nachbarn ein ausgefüllter Kreis ist:

- **Ja:** Das Kästchen bleibt leer.
- **Nein:** Male einen Kreis hinein und verbinde ihn mit jedem Kreis in der Nachbarschaft. Fülle danach jeden Kreis aus, der jetzt 3 oder mehr Verbindungen hat. Das kann den neuen Kreis und seine Nachbarn betreffen.

Ein Kästchen, das einmal leer geblieben ist, bleibt leer.

### Beispiel mit 7 Spalten

Das gerade bearbeitete Kästchen ist gelb markiert.

![Vier Zwischenstände der ersten beiden Zeilen bei sieben Spalten](bilder/schritte.svg)

1. In Zeile 1 gibt es noch keine ausgefüllten Kreise. Deshalb bekommt jedes Kästchen einen Kreis.
2. Das erste Kästchen in Zeile 2 hat zwei offene Kreise als Nachbarn. Es bekommt einen Kreis mit 2 Verbindungen. Der zweite Kreis in Zeile 1 hat jetzt 3 Verbindungen und wird ausgefüllt.
3. Die nächsten beiden Kästchen haben diesen ausgefüllten Kreis als Nachbarn und bleiben leer.
4. Das vierte Kästchen hat drei offene Kreise als Nachbarn. Es bekommt einen Kreis mit 3 Verbindungen. Dieser und seine drei Nachbarn werden ausgefüllt.

## Ende

Das Spiel endet, sobald einer dieser beiden Fälle eintritt.

**Eine Zeile bleibt vollständig leer.** In keiner Spalte konnte ein Kreis gemalt werden. Bei 7 Spalten passiert das in Zeile 10:

![Spielfeld mit sieben Spalten, Zeile 10 bleibt leer](bilder/ende-leere-zeile.svg)

**Das Muster wiederholt sich.** Bei 5 Spalten kehren die Zeilen 6 bis 8 ab Zeile 9 immer wieder:

![Spielfeld mit fünf Spalten, die Zeilen 6 bis 8 wiederholen sich](bilder/ende-wiederholung.svg)

Eine einzelne Zeile, die einer früheren gleicht, reicht dafür nicht immer aus. Sicher ist die Wiederholung, wenn eine Zeile direkt nach ihrem letzten Kästchen genauso aussieht wie eine frühere Zeile zum selben Zeitpunkt und auch die offenen Kreise gleich viele Verbindungen haben.
