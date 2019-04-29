Rectify starts by parsing the entire dataset and creating "Shapes" -- a collection of unit-length edges that trace the perimeter of an enclosed region. This results in some number of grid-aligned polygons.

![Polygons](https://github.com/RavenDreamer/Rectify/blob/master/GitHub/Decomp%20All.png "4 Polygons")

In our case, convex polygons - polygons with no concave vertices - need no further processing, as they are already rectangles. 

![Polygons](https://github.com/RavenDreamer/Rectify/blob/master/GitHub/Decomp%20I.png "I Polygon")

For every other shape, we consider the vertices, and "decompose" the shape into rectangles by drawing a new edge connecting the concave vertex (highlighted in Red) back to the shape itself. This includes shapes with holes, as the hole vertices are concave vertices!

In the simplest cases, it does not even matter which direction to "cut", as either option will result in the same minimum number of decomposed rectangles.

![Polygons](https://github.com/RavenDreamer/Rectify/blob/master/GitHub/Decomp%20S.png "S Polygon")
![Polygons](https://github.com/RavenDreamer/Rectify/blob/master/GitHub/Decomp%20O.png "O Polygon")

But, if edges between concave vertices can intersect with one another, there are particular cuts that don't result in the minimum number of rectangles.

![Polygons](https://github.com/RavenDreamer/Rectify/blob/master/GitHub/Decomp%20T.png "T Polygon")

Rectify uses some graph theory techniques to determine which ways to cut such that the overall number of resultant rectangles is **minimized**.
