# Aufgabe 3 – Würfelspiel: Schatzsuche (22 Punkte)

Erstelle die Klasse `TerrainDice` **(4,5 Punkte)** sowie die ausführbare Klasse `MainClass` **(17,5 Punkte)** anhand des abgebildeten Klassendiagramms. Die Klassen `Terrain` und `Explorer` sind bereits vollständig implementiert und müssen nicht erstellt werden. Orientiere Dich bei der Konsolenausgabe am abgebildeten Beispiel.

---

## Hinweis zur Klasse `TerrainDice`

Die Methode `Terrain rollTheDice()` soll mit einem Zufallszahlenwürfel von 0 bis 5 würfeln und anhand der gewürfelten Zahl ein Terrain zurückgeben:
- bei einer **0** → `SUMPF`
- bei einer **1, 2 oder 3** → `EBENE`
- bei einer **4 oder 5** → `GEBIRGE`

---

## Spielablauf

- Zu Beginn soll die **Anzahl der Entdecker** eingegeben werden
- Anschließend sollen die **Namen aller Entdecker** eingegeben werden; die Entdecker sollen in einer **Liste** gespeichert werden
- Der Wettkampf besteht aus **3 Runden**; in jeder Runde bewegt sich jeder Entdecker einmal
- Bei jeder Bewegung soll zunächst das **Terrain gewürfelt** werden; die zurückgelegte Distanz ergibt sich aus einer zufälligen Strecke zwischen **10 und 50 km** (jeweils einschließlich) zuzüglich des **Distanzbonus** des gewürfelten Terrains und soll zur **Gesamtdistanz** des Entdeckers addiert werden
- Abschließend soll der Entdecker mit der **größten Gesamtdistanz als Gewinner** ausgegeben werden; bei Gleichstand gewinnt der Entdecker, der in der Eingabereihenfolge **zuerst** kam

---

## Klassendiagramm

```mermaid
classDiagram
    TerrainDice --> Terrain
    Explorer --> Terrain

    class TerrainDice {
        -random: Random
        +rollTheDice() Terrain
    }

    class Terrain {
        <<enumeration>>
        SUMPF
        EBENE
        GEBIRGE
        -bonus: int
        +getBonus() int
    }

    class Explorer {
        -name: String #123;final#125;
        -totalDistance: int
        +Explorer(name: String)
        +getName() String
        +addDistance(distance: int) void
        +getTotalDistance() int
    }

    style TerrainDice fill:#fff,stroke:#000
    style Explorer fill:#fff,stroke:#000
```

---

## Beispielausgabe

```
Anzahl der Entdecker: 2
Name von Entdecker 1: Anna
Name von Entdecker 2: Ben

--- Runde 1 ---
Anna: EBENE, 34km
Ben: GEBIRGE, 55km

--- Runde 2 ---
Anna: SUMPF, 22km
Ben: EBENE, 41km

--- Runde 3 ---
Anna: GEBIRGE, 47km
Ben: EBENE, 30km

Gesamtergebnis:
Anna: 103km
Ben: 126km

Gewinner: Ben
```
