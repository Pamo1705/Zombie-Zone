# 🧟 Zombie Zone

Ein schnelles, eigenständiges **Top-Down-Zombie-Survival-Spiel** für Desktop und Smartphone. Das Spiel läuft ohne Installation direkt im Browser und benötigt keine externen Bibliotheken.

## Spielen

[▶️ **PLAY NOW – Zombie Zone starten**](https://pamo1705.github.io/Zombie-Zone/)

Oder den Quellcode ansehen: [index.html](./index.html).

### Lokal starten
1. Repository herunterladen oder klonen.
2. Im Projektordner einen lokalen Webserver starten, z. B. mit `python -m http.server 8000`.
3. Im Browser `http://localhost:8000` öffnen.

Alternativ kannst du das Repository über GitHub Pages veröffentlichen: **Settings → Pages**, Branch `main` und Ordner `/ (root)` auswählen.

## Steuerung

Das Hauptmenü erklärt die Bedienung kurz in einem gemeinsamen Text für PC und Smartphone. Der Start wird über die Schaltfläche **ÜBERLEBEN** ausgelöst; eine doppelte Run-Start-Schaltfläche gibt es nicht mehr.


| Aktion | PC | Smartphone / Tablet |
|---|---|---|
| Bewegen | WASD oder Pfeiltasten | Virtueller Joystick links |
| Zielen | Maus bewegen; ohne Mausbewegung automatisches Ziel | Automatisches Zielen auf den nächsten Zombie |
| Schießen | Mausklick oder Leertaste (jeweils ein Schuss) | FEUER-Taste antippen (je Tipp ein Schuss) |
| Pause | Escape oder Pause-Schaltfläche | Pause-Schaltfläche |

## Spielmechaniken

- Zombies erscheinen außerhalb des Bildschirms, verfolgen dich und versuchen, sich gegenseitig nicht zu überlagern.
- Neue Stadtkarte mit mehreren Gebäudeblöcken, Innenhöfen und Straßenkreuzungen: Gebäude sind feste Hindernisse und können weder vom Spieler noch von Zombies betreten werden.
- XP-Kugeln werden ebenfalls an Gebäuden geblockt und bewegen sich nicht durch Häuser hindurch.
- Spieler und Zombies kollidieren mit Gebäuden; Bewegung gleitet an Hindernissen entlang.
- Projektile werden von Mauern gestoppt – nutze sie als Deckung.
- Normale Zombies und stärkere Brutes mit mehr Lebenspunkten. Die Zombies laufen etwas schneller als der Spieler und können ihn einholen.
- Treffer, Lebensanzeige, Gegner-Lebensbalken und Trefferpartikel.
- Jeder besiegte Zombie lässt XP-Kugeln fallen: einsammeln, Level aufsteigen und bei jedem Level-up eine von drei zufälligen Verbesserungen wählen.
- Defensive Upgrades: Energieschild, Schadensreduzierung durch Rüstung, Lebensregeneration und zusätzliche maximale Lebenspunkte.
- Kein automatisches Schießen: Du löst jeden Schuss einzeln per Mausklick, Leertaste oder FEUER-Taste aus; Gedrückthalten feuert nicht automatisch weiter. Das automatische Zielen auf den nächsten Zombie bleibt erhalten.
- Spieler-Skins verändern mehrere Farbbereiche des bestehenden Charakters (Jacke, Hose, Rucksack und Akzente).
- XP-Kugeln werden in einem großen Umkreis angezogen und fliegen magnetisch zum Spieler.
- Schaden, Feuerrate, Bewegung, Projektiltempo und Verteidigung verbessern.
- Münzen als Run-Belohnung: Für jeden Kill gibt es eine Münze, zusätzliche Münzen gibt es für erreichte Wellen. Die Belohnung wird am Ende eines Runs gutgeschrieben.
- Shop im Hauptmenü mit kaufbaren und dauerhaft gespeicherten Farb-Themes (z. B. Neon-Nacht, Staubstadt, Giftzone) und Spieler-Skins.
- Gekaufte Themes und Skins können im Shop jederzeit ausgerüstet werden. Münzstand und Käufe bleiben lokal im Browser gespeichert.
- Die Gegnerwellen werden mit der Zeit schwieriger.

## Technik & Performance

- HTML5 Canvas und Vanilla JavaScript – keine Frameworks oder externen Bibliotheken.
- Canvas-Auflösung wird an die Display-Pixeldichte angepasst (maximal 1,65×), um GPU- und Speicherlast zu begrenzen.
- Delta-Time-basierte Bewegung mit begrenztem Zeitschritt, Beschleunigung und Reibung für kontrollierteres Bewegungsverhalten.
- Kollisionsprüfung mit Gleiten entlang von Mauern sowie einfache Zombie-Abstandssteuerung gegen Gegner-Staus.
- Begrenzte Anzahl aktiver Gegner und Partikel; einfache Zeichenoperationen statt schwerer DOM-Animationen.
- Responsive Spielfläche mit optionalem Fullscreen-Button (sofern vom Browser unterstützt), Touch-Steuerung, Pointer Events und Safe-Area-Abstände für Geräte mit Notch.
- Mobile Auswahl-/Long-Press-Schutz: Textmarkierung, Ziehen und Browser-Kontextmenü werden auf dem Spielfeld unterbunden, damit beim Spielen nicht versehentlich der Bildschirm blau markiert wird.
- Bei Wechsel in einen Hintergrund-Tab wird automatisch pausiert.

## Münzen, Shop & gespeicherte Inhalte

Münzen, freigeschaltete Designs und die aktuell ausgerüsteten Cosmetics werden über `localStorage` auf dem jeweiligen Gerät gespeichert. Sie werden nicht automatisch zwischen Geräten oder Browsern synchronisiert. Wenn der Browser lokale Websitedaten löscht, kann dieser Spielstand verloren gehen.

## Browser-Kompatibilität

Empfohlen werden aktuelle Versionen von Chrome, Edge, Firefox und Safari mit HTML5 Canvas und Pointer Events. Auf Mobilgeräten bietet das Querformat mehr Sichtfläche.

## Projektstruktur

```
.
├── index.html   # Spiel, Darstellung, Eingabe und Spiel-Logik
└── README.md    # Dokumentation
```

## Hinweise

Das Projekt ist ein eigenständiges Spiel aus dem Arena-/Zombie-Survival-Genre und verwendet keine fremden Spiel-Assets. Die tatsächliche Bildrate hängt von Browser, Gerät und Energiesparmodus ab; die Qualitätsbegrenzungen sind bewusst konservativ gewählt.

## Lizenz

Es ist noch keine separate Lizenz festgelegt. Vor Weiterverwendung oder Veröffentlichung bitte eine passende Lizenz ergänzen.
