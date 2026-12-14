# Aufgabe 3 (32 Punkte)

1. Erstelle die Klassen **Club** (5 Punkte) und **ClubManager** (18 Punkte) anhand des abgebildeten Klassendiagramms. Die Enumeration **Sport** ist bereits vollständig implementiert und muss nicht erstellt werden.

2. Erstelle die ausführbare Klasse **MainClass** (9 Punkte) wie folgt: Erstelle den Vereinsmanager **Ravensburger Vereine** sowie die drei Vereine **TSB Ravensburg** (gegründet 1847, Fußball, 3700 Mitglieder), **TC Ravensburg** (1892, Tennis, 500 Mitglieder) und **FC Lindau** (1901, Fußball, 1200 Mitglieder), füge dem Manager die 3 Vereine hinzu und lasse Dir dynamisch alle Fußballvereine, den ältesten Verein sowie die durchschnittliche Mitgliederanzahl aller Vereine auf der Konsole ausgeben.

## Hinweise zur Klasse _ClubManager_

- Die Methode **void addClub(club: Club)** soll der Vereinsliste den eingehenden Verein hinzufügen (1 Punkt)
- Die Methode **List&lt;Club&gt; getClubsBySport(sport: Sport)** soll alle Vereine mit der eingehenden Sportart zurückgeben (4 Punkte)
- Die Methode **Club getOldestClub()** soll den Verein mit dem frühesten Gründungsjahr zurückgeben; hat der Manager keine Vereine, soll **null** zurückgegeben werden; bei gleichem Gründungsjahr gewinnt der Verein, der in der Liste zuerst kommt (5 Punkte)
- Die Methode **double getAverageMemberCount()** soll die durchschnittliche Mitgliederanzahl aller Vereine zurückgeben; hat der Manager keine Vereine, soll **0** zurückgegeben werden (5 Punkte)

## Klassendiagramm

```mermaid
classDiagram
    ClubManager o-- Club
    Club o-- Sport

    class ClubManager {
        -name: String #123;final#125;
        -clubs: List~Club~ #123;final#125;
        +ClubManager(name: String)
        +getName() String
        +addClub(club: Club) void
        +getClubsBySport(sport: Sport) List~Club~
        +getOldestClub() Club
        +getAverageMemberCount() double
    }

    class Club {
        -name: String #123;final#125;
        -foundingYear: int #123;final#125;
        -sport: Sport #123;final#125;
        -memberCount: int
        +Club(name: String, foundingYear: int, sport: Sport, memberCount: int)
        +getName() String
        +getFoundingYear() int
        +getSport() Sport
        +getMemberCount() int
        +setMemberCount(memberCount: int) void
    }

    class Sport {
        <<enumeration>>
        FOOTBALL
        TENNIS
        CHESS
        BEACH_VOLLEYBALL
        -description: String #123;final#125;
    }

    style ClubManager fill:#fff,stroke:#000
    style Club fill:#fff,stroke:#000
```

## Wörterbuch

| Englisch     | Deutsch            |
| ------------ | ------------------ |
| club         | Verein             |
| founding year | Gründungsjahr     |
| manager      | Verwaltung         |
| member count | Mitgliederanzahl   |
| oldest       | ältester           |
| sport        | Sportart           |
