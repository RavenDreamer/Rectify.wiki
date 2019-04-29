Rectangular Symmetry Reduction (RSR) is an A* pathfinding variant. During the frontier expansion step, regular A* may only add adjacent nodes -- after all, it doesn't know anything about the nature of the terrain data.

![Pathfinding](https://github.com/RavenDreamer/Rectify/blob/master/GitHub/A-Star%20Neighbors.png "A* Neighbors")

On the other hand, RSR knows that it's in a rectangle, so it can discount the entire interior of the rectangle -- the point closest to the goal node is always going to be on the perimeter of the rectangle.

This results in fewer nodes added to the frontier, which means less processing overall to find the optimal path. Exact savings are directly proportional to the interior area of the rectangle that can be skipped.

![Pathfinding](https://github.com/RavenDreamer/Rectify/blob/master/GitHub/RSR%20Neighbors.png "RSR Neighbors")

The one exception, of course, being when the start node and the goal node are within the same rectangle -- which RSR can proactively determine and respond accordingly by providing any greedy path through the contiguous space they share!
