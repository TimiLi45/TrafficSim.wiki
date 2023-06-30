# Projekt Beschreibung Verkehrssimulation

## Inhalt
> 1. Ziel des Projekts
> 2. Allgemeine Übersicht
>>1. Erklärung zu MonoBehavior und GameObjects:
>>2. Klasse Street
>>3. Klasse Node
>>4. Klasse CarSpawner
>>5. Klasse Car
>>6. Klasse TrafficSign
>>7. Klasse TrafficManager
>>8. Klasse PartBuilder
>>9. Klasse Selection
>>10. Klasse CameraController
> 3. Übersicht der einzelnen Klassen
> 4. Wegfindungsalgorithmus
> 5. Probleme während der Entwicklung
> 7. Weiteres

***

## 1. Ziel des Projekts
Das Ziel des Projekts war eine Verkehrssimulation zu entwickeln mit folgenden Features:
* Die Möglichkeit ein Netz aus Straßen anzulegen
* Autos die auf die Umgebung reagieren
* Ein Wegfindungsalgorithmus für die Autos

Diese Ziele wurden erreicht. In den folgenden Seiten wird erklärt wie die einzelnen Komponenten der Simulation funktionieren und auf welche Probleme wir dabei gestoßen sind.

## 2. Allgemeine Übersicht
Im Kern der Verkehrs Simulation in der Unity-Engine stehen 2 Klassen. Die Klasse Street und die Klasse Node, die eine Verbindung zwischen mehreren Streets darstellt. Der Benutzer hat die Möglichkeit Straßen zu platzieren oder Straßen an bereits vorhandene Straßen anzuschließen. Jede Straße hat eine StartNode und eine EndNode, die als Anfang und Ende der Straße fungieren. An den StartNodes der Straßen lassen sich CarSpawner platzieren, die ebenfalls aus eine eigene Klasse CarSpawner haben. Dieser platziert selbständig Autos auf der angeschlossenen Straße, die sich selbständig und zufällig einen Weg durch das Straßennetz suchen. Der so entstehende Verkehr lässt sich mit Schildern der Klasse TrafficSign steuern. Zudem gibt es einen Klasse TrafficManager und eine Klasse PartBuilder durch diese sich Objekte Platzieren lassen. Die Klasse Car simuliert die Autos und deren Verhalten.

## 3. Übersicht der einzelnen Klassen
### 3.1 Erklärung zu MonoBehaviour und Game Objects
Bevor wir die einzelnen Klassen erklären ist es wichtig MonoBehavior und GameObjects anzusprechen.

Beides sind von der Unity-Engine eigene Klassen. MonoBehavior vererben von der Engine bereits eigene Funktionen wie z.B. Update und Start, die das Arbeiten mit diesen Klassen erleichtern.  GameObjects sind alle Objekte die in der Engine während der Runtime dargestellt werden. Dies trifft auf die meisten der folgenden Klassen zu. 

### 3.2 Klasse Street
Mit dieser Klasse wird eine Straße simuliert, die aus 2 Punkten besteht. Der Startpunkt und der Endpunkt. Diese beiden Punkte bestehen aus Nodes. Die Straße wird durch eine Linie von Quadern dargestellt.  Mit Hilfe des PartBuilder werden 2 Punkte ausgewählt an denen die Straße platziert wird wenn sie innerhalb der erlaubten Parameter liegen. Diese sind die mindest Entfernung von Start und Endpunkt, den Abstand zu anderen Straßen und die Länge der Straße.  Entlang der Straße werden viele kleine Punkte generiert um zu überprüfen ob sie durch eine andere Straße schneidet.  Sollte dies der Fall sein werden die Straßen in kleinere Straßen aufgeteilt und eine Kreuzung entsteht. 

### 3.3 Klasse Node
Nodes sind Schnittpunkte zwischen Straßen. Sie können für die Straße ein Endpunkt sein und gleichzeitig für die andere Straße ein Startpunkt. Während der Generation der Straße wird überprüft ob in der nähe der beiden Punkte bereits eine Node vorhanden ist, ist dies der Fall, wird die Straße an diese Node angeschlossen, ist das nicht der Fall wird eine Node generiert. 

