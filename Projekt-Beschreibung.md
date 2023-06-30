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

### 3.4 Klasse CarSpawwner
Um den Verkehr zu simulieren ist es nötig Autos auf die Straße zu bringen. Dies passiert durch den CarSpawner. Diese lassen sich an den Anfang von Straßen platzieren durch den PartBuilder indem sie überprüfen ob in der Umgebung eine StartNode ist. Wen dies der Fall ist wird der CarSpawner mit der Street verbunden und generiert innerhalb eines bestimmten Zeitintervall Autos die der Straße folgen. 

### 3.5 Klasse Car
Die Klasse Car ist fundamental für dieses Projekt. Jedes Auto ist einzeln simuliert. Es ist möglich das Verhalten von außen durch Verkehrsschilder zu beeinflussen. Wenn dies passiert passt sich das Auto, zum Beispiel Geschwindigkeitsbeschränkungen, an oder bremst an einem Stoppschild. Wenn kein Ziel bestimmt ist sucht es sich am Ende jeder Straße eine neue Straße die es noch nicht besucht hat. In dem Fall das keine neue Straße gefunden wird, löscht sich das Auto selber was mit einem Ziel erreicht vergleichbar ist. Es ist möglich dem Auto eine Node als Ziel zuweisen worauf das Auto mithilfe eines Wegfindungsalgorithmus versucht den besten Weg dorthin zu bestimmen. Das Auto ist ein physikalisches Objekt das mit anderen Autos zusammenstoßen kann. 

### 3.6 Klasse TrafficSign
Um den Autos Signale zu geben wie sie sich zu verhalten haben, wird ein Verkehrsschild benötigt. Dies passiert, wenn der physikalische Körper des Autos mit der Kollision Box des Verkehrsschildes zusammenstößt und innerhalb des Autos eine Funktion Triggert.  Verkehrsschilder lassen sich durch den PartBuilder platzieren. Die Signale die an ein Auto weitergeben werden können sind STOP, MaxSpeed, ForceStreet und FindPath.

### 3.7 Klasse TrafficManager
Der TrafficManager dient als zentrale Anlaufstelle und die meisten Klassen besitzen eine Referenz zu ihm. Er besitzt Funktionen die in mehreren anderen Klassen regelmäßig abgerufen werden.  Zudem sind in ihm die Einstellungen für die Simulation zu finden.  Er fundiert mehr als ein GameManager aber aufgrund von Zeitbeschränkunken war keine Umbenennung mehr möglich. 

### 3.8 Klasse PartBuilder
Zu dieser Klasse gehört eine Benutzeroberfläche indem der Benutzer die verschiedenen Funktionen der Simulation auswählen kann. Mithilfe der Mausposition, umgewandelt in einen Vector3, lassen sich dadurch zum Beispiel Straßen und Schilder Platzieren. 

### 3.9 Klasse Selection
Die Klasse Selection ist für das Auswählen von Nodes und und TrafficSigns zuständig wodurch sich Objekte Löschen lassen. Objekte die ausgewählt sind werden zudem gehighlightet indem ein custom Shader auf das GameObject gelegt wird. 

### 3.10 Klasse CameraController
Damit das Straßensystem sich über mehr als nur eine Bildschirmbreite erstrecken kann, muss es möglich sein die Camera zu bewegen. Hierzu wird sowohl die Mausposition im Verhältnis zum Bildschirmrand verwendet, als auch die bekannte und intuitive WASD Steuerung.  Weitere Möglichkeiten der Camera sind das hinein und heraus Zoomen sowie das Rotieren.  

## 4. Wegfindungsalgorithmus
Der Wegfindungsalgorithmus funktioniert, indem er das Straßennetz von der StartNode Straße für Straße abläuft und dabei von jeder Node aus an die er kommt, den Pfad mit der geringsten Cost wählt. Diese Pfade werden in einem Struct-Array gespeichert. Dieses Struct enthält die TargetNode, Cost zu der TargetNode und die StartNode. Wenn es eine Node erreicht speichert es nur den Pfad mit der geringsten Cost zu dieser Node in dem Array. Wenn die TargetNode erreicht ist wird der Algorithmus beendet und rückwärts ein Pfad aus allem indem Array gespeicherten Nodes erstellt.
Bildlich veranschaulichen kann man dies indem man sich die Wurzel eines Baums vorstellt. Man folgt quasi einem der unteren punkte der Wurzel nach oben bis man an den Baumstamm gelangt. 

## 5. Probleme während der Entwicklung
Als wir dieses Projekt starteten waren wir wenig bis gar nicht mit der Unity Game Einige vertraut. Dies führte am dazu das einige der Entscheidungen, die am Anfang getroffen wurden, sich hinterher als suboptimal herausgestellt haben. Ein Beispiel hierfür war die Verwendung von eigenen Klassen anstatt MonoBehavior. Um diese Probleme zu lösen war ein Mehrfaches umschreiben von Klassen am Ende der ersten Wochen notwendig. Aus diesen und weiteren Fehler haben viele Erkenntnisse gewonnen die wir in zukünftig Projekten anwenden können. 

## 6. Weiteres
Das Projekt kann unter dem folgenden link betrachtet sowie heruntergeladen werden. Zum ausführen wird Unity Version 2022.3.2.2f1 benötigt. Mitwirkende: 
Senior Development: Adrian König, 
Project Management: Tim Kränzlein
https://github.com/TimiLi45/TrafficSim
