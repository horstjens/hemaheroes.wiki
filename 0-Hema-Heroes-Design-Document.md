# HEMA Heroes Design Document
HEMA Heroes ist ein Rollenspiel mit roguelike Elementen, das die Karriere eines Fechters/einer Fechterin im späten Mittelalter nachzeichnet. Das Spiel kann in 1 – 2 Stunden durchgespielt werden, dank zufälliger Ereignisse und zahlreicher Entscheidungsmöglichkeiten ist die Spielerfahrung bei jeder Partie anders.

# [Spielwelt](https://github.com/horstjens/hemaheroes/wiki/3-Spielwelt)
HEMA Heroes spielt in Wien und Niederösterreich in der Zeit zwischen etwa 1350 und 1450. Die historischen Abläufe werden nicht 1:1 wiedergegeben, Geschehnisse und Handlungsabläufe basieren aber auf historischen Quellen und sind als solche plausibel. Die Spielfigur begegnet historischen Persönlichkeiten und wird in Ereignisse verwickelt, die in diesem Zeitrahmen stattgefunden haben. Die Abfolge ist jedoch in jedem Spiel anders – teils zufallsgeneriert, teils durch die Entscheidungen des Spielers/der Spielerin beeinflusst.
Auch Aberglaube und Zauberei kommen in realistischer Form im Spiel vor, da sie auch im Alltag der Menschen und damit in der Motivation ihres Handelns eine große Rolle gespielt haben. 

# Grafik
Die Grafik orientiert sich an mittelalterlichen Holzschnitten, ist spärlich gefärbt und in großen Teilen schwarzweiß bzw. Sepia. Der Grafikstil ist einzigartig und sofort wieder erkennbar. Zum Teil werden Original-Holzschnitte verwendet – es ist von einem Ablauf des Urheberrechtsschutzes auszugehen, das muss jedenfalls geprüft werden. Zusätzliche Bilder sind stilistisch den Originalen angepasst.
Animationen im Rahmen der Ereignisse sind einfach gehalten. Taktischer Kampf wird aus der Draufsicht gezeigt, Figuren und Umgebung sind klar und einfach gezeichnet; ebenfalls in schwarzweiß, nur Blut erscheint als roter, nachdunkelnder Fleck.

# Musik
Auch die Musik ist der Zeit entsprechend und wird an den Ort der Handlung angepasst (Höfisch, bäuerlich, martialisch …).

# Technik
Das Spiel wird auf Basis von Python programmiert, mit Einsatz von pygame und Einbindung von ren'py.

# Gameplay
## Karte
Die Spielfigur bewegt sich in der Spielwelt auf drei Detailebenen:
* **Weltkarte:** Diese Karte zeigt Wien und Niederösterreich (Österreich unter der Enns). Durch Mausklick kann auf der Karte gereist werden. Hier finden Entscheidungen statt, die entweder sofort aufgelöst werden oder zu verzweigten weiteren Ereignissen (Quests) führen. Die Karte ist in jedem neuen Spiel gleich, doch die Ereignisse treten zufällig auf.
* **Stadtkarte:** Betritt die Spielfigur eine größere Stadt, öffnet sich die Stadtkarte. Hier können verschiedene Orte aufgesucht werden. Navigiert wird auch hier mit der Maus.
* **Taktische Karte:** Kommt es zum Kampf, öffnet sich die taktische Karte. Hier wird die nächste Umgebung gezeigt, mit Gegnern und Hindernissen, zB ein Wirtshaus, eine Waldlichtung, die Schranken eines Kampfordals etc. Die taktische Karte ist in Felder(quadratisch oder sechseckig) eingeteilt, die 4 unterschiedliche Zustände aufweisen können:
    * **frei:** kann ohne Einschränkung betreten werden
    * **hinderlich:** kann betreten werden, bewirkt jedoch Bewegungseinschränkung. ZB Sumpf, Sand, Wasser
    * **gesperrt:** kann nicht betreten werden und blockt Angriffe. ZB Baum oder Mauer
    * **teilweise gesperrt:** kann nicht betreten werden, doch Angriffe über das Feld sind möglich. ZB Tisch, Felsbrocken, Busch

## Tutorial
Im Rahmen der ersten kurzen Questreihe, die in jedem Spiel gleich verläuft, erwirbt die Spielfigur ein Schwert und lernt die Spielsteuerung kennen. _Das Tutorial kann beim Wiederspielen übersprungen werden (?)._

## Speichern und Tod
Beim Verlassen des Spiels wird gespeichert.  Der Tod der Spielfigur beendet das Spiel (Permadeath)  und ein Grabstein erscheint auf dem Friedhof des Herkunftsortes der Spielfigur. _Es sei denn es gibt bereits Kinder, dann kann das Spiel mit einer neuen Spielfigur weitergeführt werden (?). _

## Spielfigur
_Die Spielfigur kann entweder männlich oder weiblich sein (?)._ Der Herkunftsort und Name wird am Beginn gewählt. Sie beginnt ohne jede Ausrüstung, nur mit den Kleidern am Leibe, einem Brotmesser, einem Stock und einem Beutel. Alles andere wird im Lauf des Spiels erworben. Es gibt mehrere Parameter:
* **Grundfähigkeiten:** _Stärke, Ausdauer, Geschicklichkeit, Intelligenz, Attraktivität (?)_ Können am Anfang angepasst und mit der Zeit verbessert werden
* **Erfahrung:** Techniken und Fähigkeiten, die durch Praxis oder mit Lehrern erlernt und im Kampf oder bei Entscheidungen eingesetzt werden
* **Ansehen, Ehre:** Variablen, die Einfluss auf verschiedene Entscheidungen und das Auftreten zufälliger Ereignisse haben
* **Verletzungen, Hunger, Erschöpfung:** Variablen, die die Kampffähigkeiten und Bewegung beeinflussen, evtl. auch Wirkung auf andere (Charisma)
* **Geld:** Klar. 
* **Waffen und Ausrüstung:** da das Spiel einen sehr abgespeckten Rollenspielcharakter haben soll, enthält der Ausrüstungsbereich nur das Nötigste, also Waffen, Rüstungen, evtl. höfische Kleidung.
* **Quest Items:** Gegenstände, die Teil einer Quest sind, also etwa Briefe, Schmuckstücke etc
* **Haus und Grundbesitz:** bei entsprechendem Erfolg kann sich die Spielfigur ein Haus kaufen
* **Handel? Kräutersammeln?** _Inwieweit soll es eine Möglichkeit geben, Handel zu treiben oder nicht-kämpferische Fähigkeiten wie etwa Kräuterkunde zu verfolgen?_

## Steuerung
Das Spiel wird mit der Maus gesteuert. Auf der Landkarte reist die Spielfigur an den angeklickten Ort, wobei Spielzeit vergeht. Manche Quests müssen bis zu einem bestimmten Enddatum erledigt werden. Auf der taktischen Karte läuft die Bewegung in Runden ab. In jeder Runde kann die Spielfigur sich eine bestimmte Zahl von Feldern bewegen. Dies ist abhängig von
* **Körperlicher Zustand** (verletzt, erschöpft, betrunken, schwer beladen …)
* **Erlernte Fähigkeiten** (Schnellkraft …)
* **Untergrund** (Schnee, Stein, Sumpf …)
* **Gegner auf Nachbarfeld** – vom Gegner weg (disengage) kommt man langsamer als zum Gegner hin
* …

## [Ereignisse](https://github.com/horstjens/hemaheroes/wiki/3.3.1-Arten-von-Ereignissen)
Ereignisse treten auf der Karte zufällig oder als Konsequenz von Spielerentscheidungen auf. Es gibt vier Arten von Ereignissen:
* **Mitteilung:** etwas passiert und hat Einfluss auf die Spielfigur oder auch nicht. Es ist keine Entscheidung nötig oder möglich. Danach kann es auch zu einem Kampf kommen
* **Textereignis:** eine Entscheidung ist gefragt, das Ereignis wird durch diese Entscheidung oder jedenfalls innerhalb einer verzweigten Textkette abgeschlossen. Auch hier kann ein Kampf folgen.
* **Questereignis:** das Ereignis bzw. die getroffene Entscheidung führt zu einer Quest, die an einem anderen Ort weitergeht.
* **Kampfereignis:** das Ereignis ist die Folge eines Kampfes.

## Kampf
Es gibt verschiedene Kampfsituationen, die unterschiedliche Taktiken verlangen und in unterschiedlichem Maße lebensgefährlich sind. Eine Wirtshausschlägerei oder Fechtschule wird höchstens mit leichten Verletzungen enden, ein Überfall oder gerichtlicher Zweikampf ist potenziell tödlich. Wenn Zuschauer anwesend sind (oder Überlebende), kann in einem Kampf auch Ehre und ansehen gewonnen oder verloren werden. Durch besonders attraktive Techniken lässt sich dieser Ruhm steigern, allerdings muss zwischen Attaktivität und Effektivität der Technik abgewogen werden (was nützt mir der Applaus nach dem gefinkelten Hieb,wenn ich nachher tot bin?).
Kampfsystem: …

## Gegner
Gegner sind im allgemeinen Menschen, gelegentlich wilde Tiere oder auch übernatürliche Wesen (?).


# Links
## Landkarten:
http://mapy.mzk.cz/de/mzk03/001/045/272/2619265527/
http://mapy.mzk.cz/de/mzk03/001/045/260/2619265526/
