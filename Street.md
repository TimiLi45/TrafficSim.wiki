The class Street contains all logic for the streets, like generating nodes and waypoints.

***

## **The class Street**

### public void SetData

SetData is used to set all initial variable values of an instance, by being called right after creation of the GameObject to which this script is attached to. Values given are trafficManager (GameObject), startPoint (Vector3), endPoint (Vector3) and streetMaterial (Material). It also creates all needed lists to store wayPoints and spheres and cubes to render the street and wayPoints. It also generates the wayPoints, the model of the street via the GenerateModel function and sets the cost of this street to its length.

### private void GenerateWayPoints

This generates the wayPoints along the street. It only generates one at the startPoint and endPoint if there wasn't one there already. (Need to change the for loop -> remove "- spacing" and the comment with the line after)

### private void GenerateWayPointSphere

This generates a sphere at every wayPoint for the debugging mode.

### private void GenerateModel

This generates a cube at every wayPoint in a way that fills the whole street.

### public void DeleteStreetContents

This deletes all street contents, so the wayPoints, Nodes if they are only connected to this street, the Debugging Line if it exists and the street Cubes. It also removes the connection to this street from the nodes.

### private void DeleteNodes

This deletes the Nodes if they are only connected to this street.

### private void DeleteLine

This deletes the streetLine object, that is was used for debugging.

### private void DeleteCubes

This deletes all cubes that are used for rendering this street.

