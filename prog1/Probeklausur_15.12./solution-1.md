# Aufgabe 1 (15,5 Punkte)

- Eine Klasse ist der Bauplan: Sie legt Attribute und Methoden fest (1). Ein Objekt (Instanz) ist ein konkretes Exemplar einer Klasse mit eigenen Attributwerten. Von einer Klasse können beliebig viele Objekte erzeugt werden (1).

- Ein Konstruktor ist eine spezielle Methode, die beim Erzeugen eines Objekts (mit **new**) aufgerufen wird und die Attribute initialisiert (1). Man erkennt ihn daran, dass er den Namen der Klasse trägt und keinen Rückgabetyp hat (1).

- Kapselung bedeutet, dass die Attribute einer Klasse als **private** vor direktem Zugriff von außen geschützt sind. Der Zugriff erfolgt nur über öffentliche Methoden (Getter und Setter) (1,5). Vorteil (einer davon genügt, 1):
  - Werte können beim Setzen geprüft werden (Gültigkeit der Daten bleibt gewährleistet).
  - Die interne Implementierung kann geändert werden, ohne dass der aufrufende Code angepasst werden muss.

- Zugriffsmodifikatoren (je 1):
  - **public**: Zugriff von überall.
  - **protected**: Zugriff innerhalb des eigenen Pakets und in Unterklassen.
  - **private**: Zugriff nur innerhalb der eigenen Klasse.

- Bei der Vererbung übernimmt eine Unterklasse (Subklasse) die Attribute und Methoden einer Oberklasse (Superklasse) (2). Sie kann diese um eigene Attribute und Methoden erweitern oder Methoden überschreiben (0,5). Schlüsselwort: **extends** (0,5).

- Polymorphie bedeutet Vielgestaltigkeit: Eine Variable vom Typ der Oberklasse kann auf Objekte verschiedener Unterklassen verweisen (1). Beim Aufruf einer überschriebenen Methode wird die Implementierung der tatsächlichen Klasse des Objekts ausgeführt (1). Annotation: **@Override** (1).
