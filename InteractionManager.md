The class InteractionManager contains all logic for rendering the node and street IDs.

***

## **The class InteractionManager**

### void Awake

This is a unity given function, inherited from MonoBehaviour. It triggers when the GameObject this script is attached to gets activated. Here the mainCamera (Camera) and trafficManager (TrafficManager) gets set.

### void Update

This is a unity given function, inherited from MonoBehaviour. It triggers every tick. Here most other functions just get executed.

### private void RenderWayPoints

This activates all the sphere object that represent the WayPoints if f3 is pressed.

### private void RenderStreetIDs

This renders all street IDs above the streets when the tab key is pressed. (Should change it to generate the IDs in the Street class and only activate them here.)

### private void RenderNodeIDsAndPositions

This renders all node IDs and positions above the nodes when f3 is pressed.

### private void RenderNodeIDs

This renders all node IDs above the nodes when the tab key is pressed.

### private void RotateStreetIDs

This rotates the text of the street IDs to always face the camera.

### private void RotateNodeIDsAndPositions

This rotates the text of the node IDs and positions to always face the camera.

### private void RotateNodeIDs

This rotates the text of the node IDs to always face the camera.