# Life in silent areas

Ein kleines mathematisches Spiel für Papier und Stift. Du legst nur fest, wie breit das Spielfeld ist. Alles Weitere folgt aus wenigen festen Regeln. Dabei entsteht Zeile für Zeile ein Muster aus verbundenen Kreisen und leeren Flächen.

Inzwischen gibt es auch eine [Variante in drei Dimensionen](#der-turm-lisa-in-drei-dimensionen) und eine [App für den Browser](#app).

![Spielfeld mit 40 Spalten und 24 Zeilen: verbundene Kreise und leere Flächen](images/example.svg)

## Zum Namen

Der Titel war die Idee einer damaligen Studienfreundin. Die Kreise sind lebende Zellen, die sich mit anderen Zellen verbinden. Die »silent areas« sind das gesamte Spielfeld, auf dem dieses Leben entsteht. Und die Anfangsbuchstaben ergeben zusammen LISA. Lass uns also LISAs erstellen!

## Spielfeld

Du brauchst kariertes Papier. Lege vor Beginn die Anzahl der Spalten fest. Die Anzahl der Zeilen ist offen.

**Nachbarn** eines Kästchens sind alle Kästchen, die es an einer Seite oder an einer Ecke berühren. Das sind bis zu acht, denn die Diagonalen zählen mit. Kästchen am Rand haben entsprechend weniger Nachbarn.

Jedes Kästchen hat einen von drei Status:

- **leer**
- **offener Kreis:** Der Kreis hat höchstens 2 Verbindungen.
- **ausgefüllter Kreis:** Der Kreis hat 3 oder mehr Verbindungen.

![Die acht Nachbarn eines Kästchens und die drei Status](images/basics.svg)

## Ablauf

Zu Beginn sind alle Kästchen leer. Bearbeite sie nacheinander wie beim Lesen: jede Zeile von links nach rechts, die Zeilen von oben nach unten.

Prüfe bei jedem Kästchen, ob einer seiner Nachbarn ein ausgefüllter Kreis ist:

- **Ja:** Das Kästchen bleibt leer.
- **Nein:** Male einen Kreis hinein und verbinde ihn mit jedem Kreis in der Nachbarschaft. Fülle danach jeden Kreis aus, der jetzt 3 oder mehr Verbindungen hat. Das kann den neuen Kreis und seine Nachbarn betreffen.

Ein Kästchen, das einmal leer geblieben ist, bleibt leer.

### Beispiel mit 7 Spalten

Das gerade bearbeitete Kästchen ist gelb markiert.

![Vier Zwischenstände der ersten beiden Zeilen bei sieben Spalten](images/steps.svg)

1. In Zeile 1 gibt es noch keine ausgefüllten Kreise. Deshalb bekommt jedes Kästchen einen Kreis.
2. Das erste Kästchen in Zeile 2 hat zwei offene Kreise als Nachbarn. Es bekommt einen Kreis mit 2 Verbindungen. Der zweite Kreis in Zeile 1 hat jetzt 3 Verbindungen und wird ausgefüllt.
3. Die nächsten beiden Kästchen haben diesen ausgefüllten Kreis als Nachbarn und bleiben leer.
4. Das vierte Kästchen hat drei offene Kreise als Nachbarn. Es bekommt einen Kreis mit 3 Verbindungen. Dieser und seine drei Nachbarn werden ausgefüllt.

## Ende

Das Spiel endet, sobald einer dieser beiden Fälle eintritt.

**Eine Zeile bleibt vollständig leer.** In keiner Spalte konnte ein Kreis gemalt werden. Bei 7 Spalten passiert das in Zeile 10:

![Spielfeld mit sieben Spalten, Zeile 10 bleibt leer](images/end-empty-row.svg)

**Das Muster wiederholt sich.** Bei 5 Spalten kehren die Zeilen 6 bis 8 ab Zeile 9 immer wieder:

![Spielfeld mit fünf Spalten, die Zeilen 6 bis 8 wiederholen sich](images/end-repetition.svg)

Eine einzelne Zeile, die einer früheren gleicht, reicht dafür nicht immer aus. Sicher ist die Wiederholung, wenn eine Zeile direkt nach ihrem letzten Kästchen genauso aussieht wie eine frühere Zeile zum selben Zeitpunkt und auch die offenen Kreise gleich viele Verbindungen haben.

## Der Turm: LISA in drei Dimensionen

LISA lässt sich auch in den Raum erweitern. Dann liegt über jeder fertigen Schicht Karopapier die nächste, und nach und nach wächst ein Turm. Von Hand ist das kaum noch zu zeichnen, deshalb gibt es den Turm nur in der App.

![Turm aus acht Schichten mit je 6 × 6 Kästchen, die Kreise sind auch zwischen den Schichten verbunden](images/tower.svg)

Die Regeln bleiben fast gleich:

- **Spielfeld:** Vor Beginn stehen die Spalten und Reihen einer Schicht fest. Die Anzahl der Schichten ist offen.
- **Nachbarn** sind alle Kästchen, die sich an einer Fläche, einer Kante oder einer Ecke berühren. Das sind bis zu 26: 8 in derselben Schicht, 9 darunter und 9 darüber.
- **Ausgefüllt** wird ein Kreis erst ab 9 Verbindungen statt ab 3.
- **Ablauf:** Jede Schicht wird Reihe für Reihe von links nach rechts bearbeitet, die Schichten folgen von unten nach oben. Auch hier bleibt ein Kästchen leer, wenn einer seiner Nachbarn ein ausgefüllter Kreis ist.
- **Ende:** Das Spiel endet, sobald eine Schicht vollständig leer bleibt oder das Muster sich wiederholt.

Wie hoch der Turm wird, hängt stark von der Grundfläche ab. Bei 4 × 4 Kästchen bleibt schon Schicht 4 leer. Bei 6 × 6 wiederholen sich ab Schicht 137 die Schichten 38 bis 136. Bei 10 × 10 ist auch nach 100 000 Schichten noch kein Ende gefunden.

## App

Die App besteht aus einer einzigen Datei: [app/lisa.html](app/lisa.html). Lade sie herunter und öffne sie im Browser. Eine Installation ist nicht nötig.

Unter »Spielfeld« wählst du zwischen »Blatt« und »Turm (3D)«:

| Spielart | Blatt | Turm |
|---|---|---|
| **Zuschauen:** Die App malt nach den Regeln. | ja | ja |
| **Selbst malen:** Du entscheidest bei jedem Kästchen, und die App prüft auf Wunsch mit. | ja | nein |
| **Erforschen:** Du änderst, ab wie vielen Verbindungen ein Kreis ausgefüllt wird, und vergleichst die Ergebnisse. | ja | ja |
| **Eintauchen:** Du siehst das Muster ohne rechten Rand, ziehst eine Grenze ein und gehst den Weg zurück. | ja | nein |

Beim Erforschen auf dem Blatt lassen sich bis zu elf schmalere Spielfelder in 3D dazulegen. So siehst du, wie sich verschiedene Spaltenbreiten verhalten und wo sich die Blätter unterscheiden. Jedes Blatt bleibt dabei ein eigenes Spiel.

Mit »Eintauchen« dringst du zum Kern des Spiels vor. Dort wächst das Muster schräg und ohne rechten Rand, immer 1 Kästchen runter und 2 nach links. Genau so beginnt auch jedes breite Blatt oben links. Unruhig wird es erst, wenn du einen rechten Rand einziehst. Und auf dem Weg zurück zeigt sich, dass eine Zeile zwar ihre Nachfolgerin kennt, aber nicht sicher ihren Vorgänger.

Neben jeder Zeile steht auf dem Blatt eine Zahl. Die Zweierzahl unterscheidet nur Kreis und leer, die Dreierzahl auch offene und ausgefüllte Kreise.

Den Turm kannst du drehen, verschieben, zoomen und aufschneiden. Er lässt sich auf zwei Arten darstellen: als Stapel aus Karopapier oder aus Kugeln und Stäben wie ein Molekülmodell. Auf dem Blatt und beim Turm kannst du die offenen Kreise ausblenden, dann bleibt das Gerüst der ausgefüllten übrig. Die Oberfläche gibt es hell und dunkel. Blätter und Türme lassen sich als Datei speichern und wieder öffnen oder als Bild sichern. Alles Weitere steht in der Anleitung in der App.

## Lizenz

Copyright © 2026–2027 [Andreas Harder-Matern](https://andreas.apfelfreunde.de/). Bestimmte Rechte vorbehalten:

- **Programmcode:** [MIT-Lizenz](LICENSE)
- **Alles andere,** also Spielidee, Texte und Bilder: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de). Das gilt auch für die Texte und Bilder in der App.
