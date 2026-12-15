# Aufgabe 3 (32 Punkte)

## Club (5 Punkte)

```java
public class Club {
    private final String name;                                       // 0,25
    private final int foundingYear;                                  // 0,25
    private final Sport sport;                                       // 0,25
    private int memberCount;                                         // 0,25   → Attribute: 1

    public Club(String name, int foundingYear, Sport sport, int memberCount) {   // 0,5 (Signatur)
        this.name = name;                                            // 0,25
        this.foundingYear = foundingYear;                            // 0,25
        this.sport = sport;                                          // 0,25
        this.memberCount = memberCount;                              // 0,25   → Konstruktor: 1,5
    }

    public String getName() { return name; }                         // 0,375
    public int getFoundingYear() { return foundingYear; }            // 0,375
    public Sport getSport() { return sport; }                        // 0,375
    public int getMemberCount() { return memberCount; }              // 0,375   → Getter: 1,5

    public void setMemberCount(int memberCount) {                    // 0,5
        this.memberCount = memberCount;                              // 0,5     → Setter: 1
    }
}                                                                    // Club gesamt: 5
```

## ClubManager (18 Punkte)

```java
public class ClubManager {
    private final String name;                                       // 0,5
    private final List<Club> clubs;                                  // 0,5   → Attribute: 1

    public ClubManager(String name) {                                // 0,5
        this.name = name;                                            // 0,5
        clubs = new ArrayList<>();                                   // 0,5   → Konstruktor: 1,5
    }

    public String getName() { return name; }                         // 0,5

    public void addClub(Club club) {                                 // 0,5
        clubs.add(club);                                             // 0,5   → addClub: 1
    }

    public List<Club> getClubsBySport(Sport sport) {
        List<Club> result = new ArrayList<>();                       // 1
        for (Club club : clubs) {                                    // 0,5
            if (club.getSport() == sport) {                          // 1,5
                result.add(club);                                    // 0,5
            }
        }
        return result;                                               // 0,5   → getClubsBySport: 4
    }

    public Club getOldestClub() {
        Club oldest = null;                                          // 0,5
        for (Club club : clubs) {                                    // 0,5
            if (oldest == null                                       // 1,5
                    || club.getFoundingYear() < oldest.getFoundingYear()) {   // 1,5
                oldest = club;                                       // 0,5
            }
        }
        return oldest;                                               // 0,5   → getOldestClub: 5
    }

    public double getAverageMemberCount() {
        if (clubs.isEmpty()) {                                       // 0,5
            return 0;                                                // 0,5
        }
        int sum = 0;                                                 // 0,5
        for (Club club : clubs) {                                    // 1
            sum += club.getMemberCount();                            // 1
        }
        return (double) sum / clubs.size();                          // 1,5 (Division 0,5, Cast 1)
    }                                                                // → getAverageMemberCount: 5
}                                                                    // ClubManager gesamt: 18
```

## MainClass (9 Punkte)

```java
public class MainClass {
    public static void main(String[] args) {
        ClubManager manager = new ClubManager("Ravensburger Vereine");               // 1

        Club c1 = new Club("TSB Ravensburg", 1847, Sport.FOOTBALL, 3700);            // 1
        Club c2 = new Club("TC Ravensburg", 1892, Sport.TENNIS, 500);                // 1
        Club c3 = new Club("FC Lindau", 1901, Sport.FOOTBALL, 1200);                 // 1

        manager.addClub(c1);                                                         // 0,33
        manager.addClub(c2);                                                         // 0,33
        manager.addClub(c3);                                                         // 0,34   → Hinzufügen: 1

        for (Club club : manager.getClubsBySport(Sport.FOOTBALL)) {                  // 1 (Aufruf mit Sport.FOOTBALL + Schleife)
            System.out.println(club.getName());                                      // 1 (Ausgabe)
        }

        System.out.println(manager.getOldestClub().getName());                       // 1
        System.out.println(manager.getAverageMemberCount());                         // 1 (Ausgabe: 1800.0)
    }
}                                                                                    // MainClass gesamt: 9
```

**Summe:** 5 + 18 + 9 = 32 Punkte
