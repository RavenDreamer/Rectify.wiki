### How to Use ###
1. Import Rectify (or its DLL) into your project.
2. Arrange your terrain or level data in a 2d array of ints, and assign each unique terrain type an integer value. For the simplest case, use '0' for pathable, and '1' for non-pathable.

If you declare the level data as an int[,], know that the origin (i.e., 0,0) is the *top left*, while the point ∞,∞ is the *bottom right*.More options should be available soon-ish.

3. Calling `var result = Rectify.MakeRectangles(<your data as int[,]>)` will return a list of each Rectangle in the Navmesh.

This data can be used to create a new instance of RectifyPathfinder, e.g.
`var pathfinder = new RectifyPathfinder(result)`

4. At this point, the pathfinder is ready to accept pathfinding requests. This can be done via the `CalculatePath` method, which takes in a start and end Position. If Rectify cannot find a path, it will return an empty list instead.

### Advanced Operation ###
By default, every edge between integer regions is classed as a "wall", which the pathfinder will not path across. You can specify pathfinding across regions by passing an EdgeType enum mask to the "CalculatePath" method:

`var resultPath = pathfinder.CalculatePath(startPos, endPos, (int) EdgeType.None + (int)EdgeType.Wall)`

You can also change the edge used between regions with an overload on the "MakeRectangles" method. This example sets borders between a "1" region and a "3" region as Aperture EdgeTypes, rather than Wall EdgeTypes:

```
List<RectDetectPair> edges = new List<RectDetectPair>
			{
				new RectDetectPair(0, 3, EdgeType.Aperture)
			};`



			var result = Rectify.MakeRectangles(TestData.UnityModifiedDesertTitans(), null, null, edges);
```

There are a number of un-annotated examples in the RectifyTest project for further context on how to use these APIs.
