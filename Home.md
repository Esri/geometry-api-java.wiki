Welcome to the geometry-api-java wiki!

## Native Geometry Types
* [Polygon](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/Polygon.html)
* [Polyline](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/Polyline.html)
* [Point](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/Point.html)
* [MultiPoint](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/MultiPoint.html)
* [Envelope](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/Envelope.html)

Geometries can have attributes Z, M, ID.
All geometries support Affine Transformations in 2D space.

Also included are OGC Wrappers that provide OGC geometry types - [OGCPolygon](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCPolygon.html), [OGCMultiPolygon](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCMultiPolygon.html), [OGCLineString](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCLineString.html), [OGCMultiLineString](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCMultiLineString.html), [OGCPoint](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCPoint.html), [OGCMultiPoint](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCMultiPoint.html) and [OGCConcreteGeometryCollection](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCConcreteGeometryCollection.html).

## List of the Operations

### Topological operations
* [Union](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorUnion.html)
* [Intersection](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorIntersection.html)
* [Difference](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorDifference.html)
* [Symmetric Difference](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSymmetricDifference.html)

### Validation
* [Simplify](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSimplify.html) - validates and fixes geometry to be correct for storage in geodatabase
* [IsSimple](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSimplify.html) - validates geometry to be correct for storage in geodatabase
* [Simplify with OGC restrictions](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSimplifyOGC.html) - validates and fixes geometry to be correct according to OGC rules
* [IsSimple with OGC restrictions](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSimplifyOGC.html) - checks if geometry is correct according to OGC rules

### Relational operations
* [Relation using DE-9IM matrix](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorRelate.html)
* [Contains](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorContains.html)
* [Crosses](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorCrosses.html)
* [Disjoint](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorDisjoint.html)
* [Equals](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorEquals.html)
* [Intersects](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorIntersects.html)
* [Overlaps](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorOverlaps.html)
* [Touches](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorTouches.html)
* [Within](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorWithin.html)

##Import/Export operations
* [From Esri Shape](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromESRIShape.html), [To Esri Shape](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorExportToESRIShape.html)
* [From REST Json](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromJson.html), [To REST Json](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorExportToJson.html)
* [From GeoJson](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromGeoJson.html)
* [From WKT](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromWkt.html), [To WKT](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorExportToWkt.html)
* [From WKB](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromWkb.html), [To WKB](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorExportToWkb.html)

###Other
* [Boundary](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorBoundary.html) - creates a geometry that is the boundary of a given geometry
* [Buffer ](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorBuffer.html) - produces buffer polygons around geometries
* [Clip](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorClip.html) - clips geometries with a 2-dimensional envelope
* [Convex Hull](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorConvexHull.html) - creates the convex hull of a given geometry
* [Cut](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorCut.html) - splits a polyline or polygon where it crosses a cutting polyline
* [Densify](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorDensifyByLength.html) - densifies geometries by plotting points between existing vertices
* [Distance](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorDistance.html) - calculates the distance between two geometries
* [Generalize](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorGeneralize.html) - simplifies geometries using the Douglas-Peucker algorithm
* [Offset](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorOffset.html) - creates geometries that are offset from the input geometries by a given distance 
* [Proximity](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorProximity2D.html) - finds the closest point
* [Quadtree structure](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/QuadTree.html) - can be used for spatial indexing
* [Geodesic distance on Earth](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/GeometryEngine.html) (see geodesicDistanceOnWGS84 in GeometryEngine) - calculates the shortest distance between two points on the WGS84 spheroid




