The class CarSpawner contains all logic for the CarSpawner, like spawning cars.

***

## **The class CarSpawner**

### public void SetData

SetData is used to set all initial variable values of an instance, by being called right after creation of the GameObject to which this script is attached to. Values given are trafficManager (GameObject) and position (Vector3). It also sets the connectedNode (Node) and creates the cylinder which represents the CarSpawner. It also sets the cylinders data, like its random color. Requires trafficManager (GameObject) and position (Vector3).

### private void GenerateRayCastHitCylinder

This generates the cylinder used for hitting the CarSpawner with a raycast.

### void Update

This is a unity given function, inherited from MonoBehaviour. It triggers every tick. This counts down to every time it should spawn a car. It also ensures that if the node this CarSpawner is placed on dissapears a close one is found and used insted, or if no node is found that this CarSpawner gets deleted.

### private void SpawnCar

This spawns a car on the connectedNode. This also gives the newly spawned car its variables, like its color, which is the same as the one of the CarSpawner.