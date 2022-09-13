### CS4900-Project-1: Computational Geometry

#### Project Overview
This computational geometry package will support building mathematical objects in euclidean space and performing well-known algorithms in this space.

#### User Requirements
* Representing points, lines, and circles.
* Performs the following algorithms on a plane in space:
  * Line segment intersection: Find the intersections between a given set of line segments.
  * Closest pair of points: Given a set of points, find the two with the smallest distance from each other.
  * Convex hull: Given a set of points, find the smallest convex polyhedron/polygon containing all the points, represented as the set of points on the polygon edge.
  * Largest empty circle: Given a set of points, find a largest circle with its center inside of their convex hull and enclosing none of them.
* Considering ever expanding and mutating requirements.

#### System Requirements
* Implemented using concepts from linear algebra.
* Points, lines, and circles can be represented in any-dimensional space.

#### Stretch Goals
* Required algorithms can be performed in any dimensional space so long as all points intersect with the same plane.