The class Selection contains all logic selecting gameobjects and interacting with them, like highlighting the one selected or deleting objects.

***

## The class Selection

### void Awake

This is a unity given function, inherited from MonoBehaviour. It triggers when the GameObject this script is attached to gets activated. Here the mainCamera (Camera) and trafficManager (TrafficManager) gets set.

### void Update

This is a unity given function, inherited from MonoBehaviour. It triggers every tick. This is where the main logic is, it executes appropiate functions.

### private void RemoveOutlineOnNotHoveredObjects

This function removes the outline of objects that have one but are not hovered on anymore.

### private void GenerateOutlineOnMouseOver

This function generates the outline around object that are the mosue is hovering over.

### private GameObject GetHoveredObject

This returns the object the mouse is currently hovering over.

### private void SelectObject

This gets executed when the left mouse button is pressed and is hovering over and object, in turn selecting said object. Selecting means that the outline stays and it is safed until you click somewhere else.

### public void DeleteSelectedObject

This gets executed when the delete button is pressed and it deletes the currently selected object.