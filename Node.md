The class Node contains all logic for the node, like connecting to streets.

***

## **The class Node**

### public void SetData

SetData is used to set all initial variable values of an instance, by being called right after creation of the GameObject to which this script is attached to. Values given are trafficManager (GameObject), position (Vector3) and streetMaterial (Material). It also creates the connectedStreets List (GameObject), the streetID (int) and ensures that the node is added to the NodeList of the TrafficManager. It also generates the model of the node and the sphere for raycasts to hit via the GenerateRayCastHitSphere.

### private void GenerateRayCastHitSphere

This generates the sphere for raycasts to hit.

### public void AddConnectedStreet

This adds a street to the connectedStreet list.

### public void DeleteSphere

This deletes the sphere representing this node.

### public void RemoveConnectedStreet

This removes a street from the connectedStreet list.
