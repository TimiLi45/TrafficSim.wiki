The class TrafficSign contains all logic for the traffic signs, like telling the car that just passed it, or is standing next to it, what to do.

***

## **Pre class things**
### public enum TrafficSignTypes

This enum is used to select the current sing type of a traffic sign.
Possible values include maxSpeed, forceStreet, STOP, Dijkstra. (Values should be renamed to stop and dijkstra or pathFinding, enum should be renamed to TrafficSignType.)

***

## **The class TrafficSign**

### public void SetData

SetData is used to set all initial variable values of an instance, by being called right after creation of the GameObject to which this script is attached to. Values given are trafficManager (GameObject), type (TrafficSignTypes) and value (int). It also generates the RayCastHitCylinder by calling the class GenerateRayCastHitCylinder.

### private void GenerateRayCastHitCylinder

This generates a CapsuleCollider on the gameObject this script is attached to for selecting the trafficSign with a raycast.

### void OnTriggerEnter

This is a unity given function and is called when another object enters or hits this objects collider. This is used to get if the object is a car and if it is, the car will get the value of this traffic sign set depending on its type. So the maxSpeed if maxSpeed is selected etc.