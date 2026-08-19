_A transformation can either move an object in a fixed coordinate system, or change the coordinate system in which the object is described._

### What is a coordinate frame?

A coordinate frame consists of:

* an origin
* an x-axis
* a y-axis
* a z-axis

For example, the world frame:

$$ \text{O,X,Y,Z}$$

In computer graphics, there can me multiple coordinate frames that represent different things.

World frame

$$\text{(X,Y,Z)}$$

Camera frame

$$\text{(u,v,w)}$$


The same physical point can have different coordinates depending on which frame we use.

### Moving a point vs. changing the coordinate frame

<img width="871" height="458" alt="image" src="https://github.com/user-attachments/assets/053110f3-4c36-4751-8576-99714133bd9b" />

Although the physical situation is equivalent, the mathematical interpretation is different.

#### Coordinate Frames reminder

Coordinate frames axes $\text{u,v,w}$ must have **unit length** and be mutually **perpendicular**

$$ \mathbf{ u \cdot v = 0}$$
$$ \mathbf{ u \cdot w = 0}$$
$$ \mathbf{ v \cdot w = 0}$$
$$ \mathbf{ |u| == |v| == |w| == 1}$$

_For more info see:_ [Vectors Orthonormal Basis Frames](Vectors-Orthonormal-Basis-Frames)

#### Rotation Matrix as a coordinate Frame reminder

The rows of the rotation matrix are the axes of the new coordinate frame expressed in the old coordinate system.

_For more info see:_ [Geometric Interpretation of 3D Rotations](3D-Rotations#geometric-interpretation-of-3d-rotations)

We can therefore describe a camera using a coordinate frame consisting of three orthonormal axes:

$$\text{(u,v,w)}$$

Once we know those axes and the camera's position, we can construct a matrix that converts world coordinates into camera coordinates.