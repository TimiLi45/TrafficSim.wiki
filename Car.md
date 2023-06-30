The class Car contains all logic for the cars, like driving or selecting the route to their target.

***

## **Pre class things**
### public struct Path

This struct is used to store paths and their target node (GameObject), cost (float) and previous node (GameObject).

### public enum CarBehaviour

This enum is used to select the current behaviour of a car.
Possible values include none, drive and stop.

***

## **The class Car**

### public void SetData

SetData is used to set all initial variable values of an instance, by being called right after creation of the GameObject to which this script is attached to. Values given are trafficManager (GameObject), startNode (Node) and color (Color). It also setes the currentStreet (GameObject) and ensures that if there is no start node or no currentStreet the car will delete itself. It also generates the model of the car via the GenerateModel function and sets the currentBehaviour to drive.

### void OnCollisionEnter

This is a unity given function, inherited from MonoBehaviour. It triggers when this object is touched by something else. The code in this function only executes if the other object also is a car. If this is the case, the cars both get their currentBehaviour set to none and after being thrown in a random direction will be deleted.


### void Update

This is a unity given function, inherited from MonoBehaviour. It triggers every tick. This is where the main logic is, it executes appropiate functions for the currentBehaviour, ensures that the model of the car is always at the right position and executes other code for finding the next targetLocation (Vector3).


### void FixedUpdate

This is a unity given function, inherited from MonoBehaviour. It triggers every tick and is framerate independent. Here a countdown is triggered if another car got hit and if this countdown hits 0 the car will get deleted.


### private void GenerateModel

This generates a PrimitveType.Cube that is slightly car shaped and colored the same as the carSpawner that spawned this car. Here the gameObject car also gets its boxCollider and Rigidbody.


### private void SetTargetToNextWaypointOrStreet

This sets the targetLocation to the next WayPoint on the currentStreet, or the if there is no WayPoint left on this street, it sets currentWayPointListPosition to 0.


### private bool FindNextStreet

This finds the next Street and adds every street the car has been to to the visitedStreets list. This returns true if it finds a street and false if it doesn't, in turn deleting the car.


### private GameObject FindNextConnectedStreet

This finds the next street connected to the current street, if there is a forcedStreetID it will try to find that one and return it, otherwise it returns a random street that is connected to the current one, that the car has not been to. If it has been to every connected street the car will turn around and delete itself. This returns the found street (GameObject) or null if no street is found.


### private void Accelerate

Increases speed as long as it is less than maxSpeed.


### private void Decelerate

Decreases speed as long as it is more than 0.


### public void Dijkstra

This is supposed to execute the Dijkstra algorithm, a variation is in fact implemented. Requires the nodeID of the goal.


### private void FindPath

This is part of the Dijkstra algorithm, it finds the best path between two nodes, identified bei their ids. Requires the nodeIDs of targetNode and startNode.


### private GaneObject FindNodeByID

This finds a node by its ID. Requires the nodeID of the targetNode. Returns the found Node if one is found, if no Node is found it returns null.


### private void FindPathsOnNode

This finds all paths to a given node. Requires the node (GameObject) it is supposed to find the paths to.


### private void VisitStreet

This sets streetEndPointID to the NodeID of the EndNode of the given street. It also adds the currentStreet to the visitedPaths. Requires the currentStreet (GameObject)


### private GameObject FindNewStreet

This is part of the Dijkstra algorithm, it finds the next street. Returns the found street (GameObject) or null if no street is found.


### private void DeleteSelf

This deletes the car object and its components and children.