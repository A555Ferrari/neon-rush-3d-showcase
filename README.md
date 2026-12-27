# Neon Rush 3D

![Nachtfahrt auf der Küstenstrasse](bilder/nacht.jpg)

Mein eigenes Open-World-Rennspiel. Angefangen hat es als kleines Browserspiel in einer einzigen HTML-Datei. Dann wollte ich echtes 3D und habe in Godot von vorne begonnen.

## Hier gibt es keinen Code. Warum?

Die Automodelle habe ich aus dem Internet und ihre Lizenz ist unklar. Zum Spielen für mich ist das okay, zum Verteilen nicht. Also bleibt das Spiel privat, und hier steht wenigstens, was drinsteckt.

## Was es kann

- **Eine Insel, rund 11 × 8 km:** Küstenstrasse, Autobahn ohne Limit, zwei Städte, Berge mit Schnee und etwa 180 km Strasse
- **16 Autos**, jedes mit eigenem Motorsound
- **Arcade oder Simulation**, umschaltbar während der Fahrt
- **Verkehr, der sich an Regeln hält:** Er blinkt, wartet an Ampeln und hupt, wenn man im Weg steht
- **Polizei** mit Strassensperren und Helikopter. Im Tunnel sieht er einen nicht.
- **Wetter und Tageszeit:** Regnet es unten, schneit es oben
- **Geisterauto:** Man fährt gegen die eigene Bestzeit
- Rund 900 Verkehrsschilder nach Schweizer Vorbild und Kühe, die ausweichen

![Tagfahrt durch die Dünen](bilder/wueste.jpg)

*Beide Bilder zeigen einen frühen Stand.*

## Worauf ich stolz bin

**Die Insel ist berechnet.** Python-Skripte erzeugen Küste, Berge, Flüsse und das ganze Strassennetz mit Brücken und Einmündungen.

**Die Motoren sind keine Aufnahmen.** Ein kleines C-Programm berechnet den Klang jedes Autos.

**Das Spiel prüft sich selbst.** Ein Testlauf misst an allen Strassenenden und Rampen die Höhe im Abstand von 25 cm und meldet jede Stufe. Ein anderer kontrolliert jedes Verkehrsschild. Von Hand wäre das unmöglich.

## Was ich gelernt habe

Fahrphysik ist Geduldsarbeit. Ein Auto, das sich echt anfühlt, entsteht aus vielen kleinen Zahlen. Dazu Godot, Blender, Bildraten auf Mac und Windows, und dass man die Lizenz von Modellen **vorher** anschauen sollte.

Technik: Godot 4.7, GDScript, Blender, Python, C. Gebaut zusammen mit Claude. Texturen und Himmel stammen von [Poly Haven](https://polyhaven.com) (CC0).

Fragen dazu? Gerne als [Issue](../../issues).
