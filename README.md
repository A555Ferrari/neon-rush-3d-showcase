# Neon Rush 3D

**Deutsch** | [English](README.en.md)

![Rennen auf der Küstenstrasse, im Hintergrund verschneite Berge](bilder/rennen.jpg)

Ein Open-World-Rennspiel auf einer eigenen Insel. Angefangen hat es als kleines Browserspiel in einer einzigen HTML-Datei. Dann wollte ich echtes 3D und habe im November 2026 in Godot von vorne begonnen. Alle Bilder und Videos hier sind direkt aus dem Spiel.

## In Bewegung

Ein Klick auf das Bild startet das ganze Video mit Ton.

| | |
|---|---|
| [![Rennen auf der Küstenstrasse](bilder/rennen.webp)](https://a555ferrari.github.io/neon-rush-3d-showcase/videos/rennen.mp4) | [![Verfolgung in der Nacht mit Strassensperre](bilder/verfolgung.webp)](https://a555ferrari.github.io/neon-rush-3d-showcase/videos/verfolgung.mp4) |
| **Küstenrennen:** vom fünften auf den dritten Platz | **Verfolgung:** mitten durch die Strassensperre |
| [![Drift auf der Passstrasse](bilder/drift.webp)](https://a555ferrari.github.io/neon-rush-3d-showcase/videos/drift.mp4) | [![Fahrt durch Regen und Schnee](bilder/wetter.webp)](https://a555ferrari.github.io/neon-rush-3d-showcase/videos/wetter.mp4) |
| **Drift** auf der Passstrasse | **Wetter:** unten Regen, in den Bergen Schnee |

## Die Insel

![Karte der Insel mit Strassen, Städten, Rennen und Tankstellen](bilder/karte.jpg)

Rund 11 × 8 km mit etwa 180 km Strasse: zwei Städte, drei Dörfer, Küstenstrasse, Autobahn ohne Limit, Berge mit Schnee, Seen, Wald und Dünen. Quer durch den Gletscher führt ein 2,2 km langer Tunnel.

Gezeichnet habe ich davon nichts. Python-Skripte berechnen Küste, Berge und Flüsse und legen danach das ganze Strassennetz hinein, mit Brücken und Einmündungen.

## Was man machen kann

| | |
|---|---|
| ![Garage mit Farben und Lackarten](bilder/garage.jpg) | ![Übersicht der Rennen](bilder/rennliste.jpg) |
| **16 Autos**, jedes mit eigenem Motorsound. Lack, Felgen, Fahrwerk und Leistung lassen sich ändern. | **Rennen, Rallye, Drift und Drag**, gegen Computergegner oder gegen die eigene Bestzeit als Geisterauto. |
| ![Verfolgung in der Nacht mit Helikopter](bilder/polizei.jpg) | ![Blitzer in der Stadt: 191 statt 80 km/h](bilder/stadt.jpg) |
| **Polizei** in vier Stufen, mit Strassensperren und Helikopter. Im Tunnel sieht er dich nicht. | **Blitzer** gibt es auch. Hier waren es 191 statt 80. |
| ![Kreuzung mit Ampeln und gelben Fussgängerstreifen](bilder/kreuzung.jpg) | ![Fahrt am Strand](bilder/strand.jpg) |
| **Verkehr mit Regeln:** Er blinkt, wartet an Ampeln und hupt, wenn man im Weg steht. Rund 900 Schilder nach Schweizer Vorbild. | **Neben der Strasse** geht es weiter: Strandpiste rund um die Insel, Schotterwege und Dünen. |

Dazu Tag und Nacht, Regen und Gewitter (in den Bergen schneit es dann), Tankstellen mit Werkstatt und Kühe, die ausweichen. Beim Fahren kann man zwischen Arcade und Simulation umschalten.

## Was neu ist

- **Controller:** Das ganze Menü geht jetzt ohne Tastatur. Vorher sprang es bei einer kurzen Stickbewegung im Test 79 Schritte weiter, jetzt genau einen.
- **Updates von selbst:** Das Spiel holt sich neue Versionen beim Start. Das erste Update war 0,4 MB gross statt fast 2 GB.
- **Zehn Easter Eggs** sind auf der Insel versteckt. Wer alle findet, bekommt einen Abspann. Wo sie sind, verrate ich hier nicht.

Am schwierigsten war das Update, weil es auch bei Abbruch, falscher Datei oder Absturz nichts kaputt machen darf. Im Test blieb ein Download mittendrin stehen und hängte das ganze Spiel auf. Jetzt bricht es nach 15 Sekunden ab und startet normal.

## Was technisch dahintersteckt

**Die Motoren sind keine Aufnahmen.** Ein kleines C-Programm berechnet den Klang jedes Autos.

**Das Spiel prüft sich selbst.** Ein Testlauf fährt alle Strassenenden und Rampen ab, misst alle 25 cm die Höhe und meldet jede Stufe. Ein anderer kontrolliert jedes Verkehrsschild: Steht es richtig, sieht man es? Ein dritter wechselt im Spiel Autos, Wetter und Orte und sucht Abstürze.

**Es passt sich an.** Schafft die Grafikkarte die Bildrate nicht, rechnet das Spiel das Bild kleiner, bis es wieder flüssig läuft.

Technik: Godot 4.7, GDScript, Blender, Python und C. Läuft auf Mac und Windows, mit Tastatur oder Controller.

## Vom ersten Start bis heute

In knapp fünf Wochen gab es 25 Versionen.

| Version | Datum | Was dazukam |
|---|---|---|
| **1.0** | 23. Nov. 2026 | Erste fahrbare Version |
| 1.1 | 23. Nov. | Polizei, Wetter, Schaden und Tuning |
| 1.2 | 23. Nov. | Grosse Karte, Meer, realistischere Stadt |
| 1.4 | 23. Nov. | Rennstrecke und Rallye |
| 1.5, 1.6 | 23. Nov. | Drift-Strecke, fünf neue Autos, Rundenzeiten |
| 1.7 | 23. Dez. | Strecken und Kreuzungen repariert, startet doppelt so schnell |
| 1.8 | 23. Dez. | Driften, Arcade und Simulation fahren sich verschieden |
| 1.9, 1.9.1 | 23. Dez. | Computergegner, Drift-Wertung, deutlich flüssiger |
| **2.0** | 23. Dez. | 30 neue Strassen, der Verkehr biegt ab |
| 2.1, 2.1.1 | 23. Dez. | Komplett neue Insel mit Autobahn und zwei Städten |
| 2.2 | 23. Dez. | Strandpiste rund um die Insel, neue Motorsounds |
| 2.3 | 24. Dez. | 28 Kreuzungen neu gebaut, alle Autos geprüft |
| 2.4 | 24. Dez. | Breitere Strassen, Autobahn-Einfahrten, Wegweiser |
| 2.5 | 24. Dez. | Navi, Geisterauto, Drag-Rennen, Gewitter und Schnee |
| 2.6 | 24. Dez. | 900 Schweizer Verkehrsschilder und Tempolimits |
| 2.7 | 24. Dez. | Tankstellen, Gletschertunnel, Fussgänger, Baustellen |
| 2.8, 2.8.1 | 24. Dez. | Ampeln, neue Tiere, Statistik, Flussmündungen |
| 2.8.2 | 24. Dez. | Absturz nach Autowechsel behoben |
| **2.9** | 25. Dez. | Ruckler behoben, Karte und Menü neu |
| 2.9.1 | 27. Dez. | Menü mit Controller, Vollbild, Updates von selbst |
| 2.9.2 | 27. Dez. | Zehn Easter Eggs mit Abspann |

## Gebaut mit Claude

Den grössten Teil des Codes hat Claude (Anthropic) geschrieben. Von mir kam überraschend wenig davon. Mühe und Zeit hat es mich trotzdem gleich viel gekostet.

## Warum gibt es hier keinen Code?

Die Automodelle habe ich aus dem Internet, und ihre Lizenz ist unklar. Privat fahren ist das eine, verteilen das andere. Darum bleibt das Spiel vorerst bei mir. Beim nächsten Projekt schaue ich die Lizenz **vorher** an.

Texturen und Himmel stammen von [Poly Haven](https://polyhaven.com) (CC0). Die Automarken gehören ihren Herstellern, das hier ist ein privates Fanprojekt.

Fragen dazu? Gerne als [Issue](../../issues).
