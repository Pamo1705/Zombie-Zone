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

| Aktion | PC | Smartphone / Tablet |
|---|---|---|
| Bewegen | WASD oder Pfeiltasten | Virtueller Joystick links |
| Zielen | Maus bewegen | Automatisches Zielen auf den nächsten Zombie |
| Schießen | Mausklick halten oder Leertaste | FEUER-Taste gedrückt halten |
| Pause | Escape oder Pause-Schaltfläche | Pause-Schaltfläche |

## Spielmechaniken

- Zombies erscheinen außerhalb des Bildschirms, verfolgen dich und versuchen, sich gegenseitig nicht zu überlagern.
- Spieler und Zombies kollidieren mit Mauern; Bewegung gleitet an Hindernissen entlang.
- Projektile werden von Mauern gestoppt – nutze sie als Deckung.
- Normale Zombies und stärkere Brutes mit mehr Lebenspunkten.
- Treffer, Lebensanzeige, Gegner-Lebensbalken und Trefferpartikel.
- Jeder besiegte Zombie lässt XP-Kugeln fallen: einsammeln, Level aufsteigen und bei jedem Level-up eine von drei zufälligen Verbesserungen wählen.
- Automatischer Raketenwerfer mit zielsuchenden Raketen und Flächenschaden.
- Rotierende Sägeblätter, die Zombies in deiner Nähe automatisch verletzen.
- Defensive Upgrades: Energieschild, Schadensreduzierung durch Rüstung, Lebensregeneration und zusätzliche maximale Lebenspunkte.
- Schaden, Feuerrate, Bewegung, Projektiltempo, Raketen, Sägeblätter und Verteidigung verbessern.
- Die Gegnerwellen werden mit der Zeit schwieriger.

## Technik & Performance

- HTML5 Canvas und Vanilla JavaScript – keine Frameworks oder externen Bibliotheken.
- Canvas-Auflösung wird an die Display-Pixeldichte angepasst (maximal 1,65×), um GPU- und Speicherlast zu begrenzen.
- Delta-Time-basierte Bewegung mit begrenztem Zeitschritt, Beschleunigung und Reibung für kontrollierteres Bewegungsverhalten.
- Kollisionsprüfung mit Gleiten entlang von Mauern sowie einfache Zombie-Abstandssteuerung gegen Gegner-Staus.
- Begrenzte Anzahl aktiver Gegner und Partikel; einfache Zeichenoperationen statt schwerer DOM-Animationen.
- Responsive Vollbildfläche, Touch-Steuerung, Pointer Events und Safe-Area-Abstände für Geräte mit Notch.
- Bei Wechsel in einen Hintergrund-Tab wird automatisch pausiert.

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
