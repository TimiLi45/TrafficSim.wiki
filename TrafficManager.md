The class TrafficManager contains all the main logic, like creating game objects or calculating and accessing a lot of important data.

***

## **Pre class things**

### public enum TrafficGameObjectTypes

Possible values are None, Street, Node, CarSpawner, Car and TrafficSign. (Should be renamed.)

***

## **The class TrafficManager**

### public void AddStreet

This generates a new street between two given points and generates intersections where neeeded.

### public void AddCarSpawner

This generates a car spawner at the given location.

### public void AddTrafficSign

This generates a traffic sign at the given location, of the given type, with the given value and given rotation.

### public void DetectAndGenerateIntersectionsOnStreet

This compares all wayPoints on the given street with every wayPoint of every other street and generates an intersection if one is found.

### public void GenerateIntersection

This generates an intersection by deleting the 2 old streets and generating 4 new ones that share the centre node.

### public void DeleteGameObject

This selects the right delete function by TrafficGameObjectType.

### public void DeleteStreet

This deletes the given street.

### public void DeleteNode

This deletes the given node.

### public void DeleteCarSpawner

This deletes the given carSpawner.

### public void DeleteCar

This deletes the given Car.

### public void DeleteTrafficSign

This deletes the given TrafficSign.

### public GameObject FindNodeWithPosition

This finds the node at a given position, if no node is there it returns null, otherwise the found node (GameObject).

### public GameObject FindCarSpawnerInRange

This finds the carSpawner in a given range at a given position. If no carSpawner is found it returns null, otherwise the found carSpawner is returned (GameObject).

### public GameObject FindStreetInRange

This finds the street in a given range at a given position using wayPoints. If no street is found it returns null, other the found street is returned (GameObject).

### public GameObject FindClosestStreetInRange

This does the same thing as FindStreetInRange but returns the closest. If no street is found it returns null.

### public TrafficGameObjectType GetGameObjectType

This returns the type of the given gameObject (GameObject), used in other functions.

### private Tuple<GameObject, Vector3> FindClosestWayPointOfStreetInRange

Finds the closest wayPoint of a given street (GameObject) at a given position (Vector3) in a given range (float). It returns a tuple out of a street and the closest waypoint (GameObject, Vector3).

### public bool IsInDistance

Returns if the distance of given a (Vector3) and b (Vector3) is smaller than a given distance (float).
