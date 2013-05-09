Welcome to the geometry-api-java wiki!

## Native Geometry Types:
*[Polygon](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/Polygon.html)
* Polyline
* MultiPoint
* Point
* Envelope

Geometries can have attributes Z, M, ID.
All geometries support Affine Transformations in 2D space.

Also included are OGC Wrappers that provide OGC geometry types - Polygon, MultiPolygon, LineString, MultiLineString, GeometryCollection, Point, and MultiPoint.

## List of the Operations

### Topological operations
* Union
* Intersection
* Difference
* Symmetric Difference

### Validation
* Simplify - validates and fixes geometry to be correct for storage in geodatabase
* IsSimple - validates geometry to be correct for storage in geodatabase
* Simplify with OGC restrictions - validates and fixes geometry to be correct according to OGC rules
* IsSimple with OGC restrictions - checks if geometry is correct according to OGC rules

### Relational operations
* Relation using DE-9IM matrix
* Contains
* Crosses
* Disjoint
* Equals
* Intersects
* Overlaps
* Touches
* Within

##Import/Export operations
* Esri Shape
* REST Json
* GeoJson
* WKT
* WKB

###Other
* Buffer - produces buffer polygon around geometries
* Offset - creates geometries that are offset from the input geometries by a given distance 
* Generalize - Douglas–Peucker algorithm
* Proximity test - find closest point
* Distance - find distance between two geometries
* Quad tree structure
* Geodesic distance on Earth (WGS84, see geodesicDistanceOnWGS84)




