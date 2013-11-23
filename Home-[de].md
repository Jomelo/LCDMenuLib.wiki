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

![LCD Menu Lib](http://jomelo.de/r/arduino/images/bild1.jpg)

![LCD Menu Lib](http://jomelo.de/r/arduino/images/bild2.jpg)

![LCD Menu Lib](http://jomelo.de/r/arduino/images/bild3.jpg)

![LCD Menu Lib](http://jomelo.de/r/arduino/images/bild4.jpg)

![LCD Menu Lib](http://jomelo.de/r/arduino/images/bild5.jpg)

**3. Einbindung der Lib in die Arduino Umgebung:**
Die Lib befindet sich am Ende des ersten Beitrages und muss heruntergeladen werden. Anschließend wird das Archiv entpackt und in das Verzeichnis arduino/libraries/ kopiert. Hierbei muss darauf geachtet werden, dass der Ordner LCDMenuLib direkt die *.h und *.cpp Dateien enthält und kein weiterer Unterordner mit der Bezeichnung "LCDMenuLib" existiert. Nach dem Einbinden der Lib muss, falls die Software gestartet war, die Software neugestartet werden. Der Beispiel Code kann über  Datei->Beispiele->LCDMenuLib->lcdml oder lcdml_i2c aufgerufen werden.

**4. Schnittstellen:**
Seit der letzten Version wird außer der LiquidCrystal Lib noch die LiqudiCrystal_New Lib 1.2.1 unterstützt. Diese verbessert die Ausführungsgeschwindigkeit der alten Lib und bringt neue Schnittstellen mit sich. Alle Funktionen sind zur "alten" Lib compatibel zudem werden I2C und ShiftRegister unterstützt. Um die neuen Schnittstellen nutzen zu können muss die LCDMenuLib___config.h im Lib Verzeichnis geöffnet werden. In dieser befindet sich ein #define welches verschiedene Zahlenwerte annehmen kann. Mit den Werten wird die Schnittstelle festgelegt.
Je Nach Schnittstellenkonfiguration müssen eventuell die folgenden Konstanten definiert werden





 