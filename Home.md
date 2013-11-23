**1. Beschreibung:**

Mit der LCDMenuLib kann ein Menü mit mehreren Ebenen erstellt werden. Es werden maximal 254 Menu-Elemente unterstützt. Durch die Anwendung des Nested-Set-Models wird eine Baumstruktur erzeugt, wobei der Stamm an sich selbst nicht angezeigt wird. Der Stamm hat die Bezeichnung "Item". Jeder Zweig der von diesem ab geht, hat die Bezeichnung Item_xx für Ebene 0 und Item_xx_xx für Ebene 1. Hinter den Items befinden sich Zahlen die jeweils auf das vorherige Element verweisen. Mehr Informationen zum Nested-Set-Model können dem Link entnommen werden [Nested-Sets](http://de.wikipedia.org/wiki/Nested_Sets). Die Verwendung der Items ersetzt das einsetzen der Zahlen.


**2. Eigenschaften / Anforderungen / Grenzen / Bilder:**

* 254 Menüpunkte maximal
* 254 Menüpunkte pro Ebene möglich / keine Begrenzungen bei der Ebenen Anzahl
* automatischer Funktionsaufruf / Callback Funktionen
* Trennung von Struktur- und Funktionsebene durch mehrere Tabs
* Leitfaden für den sauberen Programmaufbau / saubere Strukturierung
* Ansteuerung über mindestens 3 Taster / Funktionen (up, down, enter)
* maximal 6 Taster werden unterstützt (up, down, enter, quit/back, left, right)
* Ansteuerung z.B. auch über Drehgeber oder andere Möglichkeiten möglich
* InitScreen aktivierbar, dieser wird nach X Sekunden und/oder zu Beginn angezeigt
* Scrollbalken aktivierbar
* Scrollbalken wird nur angezeigt, wenn mehr Menuelemente wie Zeilen im Display vorhanden sind
* Cursor Position wird gespeichert, nachdem eine Ebene zurück gegangen wird
* Möglichkeit direkt zwischen Menüelementen hin und her zu springen
* Möglichkeit die Menüelement ID abzufragen
* normale LiquidCrystal Lib wird unterstützt
* mit einer neueren LiquidCrystal Lib wird auch I2C und andere Schnittstellen unterstützt. Die folgende Lib wird benötigt: [LiquidCrystal New 1.2.1](url=https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads)
* Menupunktbezeichnungen werden im Flash Speicher abgelegt
* die letzte Position beim zurückgehen durch die Ebenen wird gespeichert
* Funktionsnamen von vorgegebenen Funktionen werden graphisch hervorgehoben
* es werden keine graphischen Displays unterstützt
 