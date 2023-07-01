The class PartBuilder contains all logic for placing down objects, like calculating the position of the mouse in 3D space and figuring out from where to where the mouse was moved.

***

## **Pre class things**
### public enum BuildableTypes

This enum is used to select the currently selected buildable type or interaction. (Should be renamed.)
Possible values include GrabObject, BezierCurve, Straight, CarSpawner, TrafficSign.

***

## **The class PartBuilder**

### public void SetCurrentlySelectedTypebyInt

This sets the currentlySelectedType via an ID (int).

### public void SetCurrentlySelectedTrafficSignTypeByInt

This sets the currentlySelectedTrafficSignType by an ID (int).

### public void SetCurrentlySelectedTrafficSignValueByString

This sets the currentlySelectedTrafficSignValue by an string. This takes in a string and converts it to an int if possible.

### void Awake

This is a unity given function, inherited from MonoBehaviour. It triggers when the GameObject this script is attached to gets activated. Here the mainCamera (Camera) and trafficManager (TrafficManager) gets set.

### void Update

This is a unity given function, inherited from MonoBehaviour. It triggers every tick. Here the main logic functions get executed.

### private void DragPlaceStreet

This sets the endDrag location when the user stops dragging and adds a street between the startDrag and endDrag location.

### private void BuildPart

This executes the right function for the currentlySelectedType.

### private Vector3 GetMousePosition

This returns the mouse position in 3D space in a Vector3 by using a raycast.

### private void ChangeVariables

This sets the doSelection variable in the Selection script to true or false if the currentlySelectedType is GrabObject.

### private void PlaceCarSpawner

This generates a car spawner at the mouse position and makes it snap to the closest node, if one is in range.

### private void PlaceTrafficSign

This places a traffic sign at the mouse position and rotates it parralel to the closest street, if one is in range.
