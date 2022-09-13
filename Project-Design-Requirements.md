### Project Overview
This computational geometry package will support building mathematical objects in euclidean space and performing well-known algorithms in this space.

### User Requirements
* Represent points, lines, and circles graphically.
* Performs geometric algorithms using mathematical objects and represents the process graphically.

### System Requirements
* Utilizes [pytest 7.1.3](https://docs.pytest.org/en/7.1.x/) and [pytest-xdist 2.5.0](https://docs.pytest.org/en/7.1.x/) to describe and ensure the desired functionality of the package.
* Implements concepts from linear algebra.
* Points, lines, and circles can be created in any-dimensional space and represented graphically in two-dimensional space.
* Performs the following algorithms on a plane in space and is represented graphically in two-dimensional space:
  * Line segment intersection: Find the intersections between a given set of line segments.
  * Closest pair of points: Given a set of points, find the two with the smallest distance from each other.
  * Convex hull: Given a set of points, find the smallest convex polyhedron/polygon containing all the points, represented as the set of points on the polygon edge.
  * Largest empty circle: Given a set of points, find a largest circle with its center inside of their convex hull and enclosing none of them.


### Stretch Goals
* Required algorithms can be performed in any dimensional space so long as all points intersect with the same plane.
  * This would involve translating a plane from higher dimensional space to two-dimensional space.