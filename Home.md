[What is a simple polygon?](https://github.com/Esri/geometry-api-java/wiki/What-is-a-simple-polygon)### __Welcome to the Esri Java Geometry Library wiki!__
## __Esri Java Geometry Library__

[API Reference](https://esri.github.io/geometry-api-java/javadoc/overview-summary.html)

[Samples @ https://github.com/Esri/samples-geometry-api-java](https://github.com/Esri/samples-geometry-api-java)

* ##### **Native Geometry Types**
    _Geometries can have attributes Z, M, ID. All geometries support Affine Transformations in 2D space._
    * __[Point](http://esri.github.io/geometry-api-java/doc/Point.html)__
    * __[MultiPoint](http://esri.github.io/geometry-api-java/doc/Multipoint.html)__
    * __[Polyline](http://esri.github.io/geometry-api-java/doc/Polyline.html)__
    * __[Polygon](http://esri.github.io/geometry-api-java/doc/Polygon.html)__
    * __[Envelope](http://esri.github.io/geometry-api-java/doc/Envelope.html)__


* ##### **OGC Geometry Types**
    _Included OGC Wrappers provide these types._
    *  [OGCPolygon][] 
    * [OGCMultiPolygon][] 
    * [OGCLineString][] 
    * [OGCMultiLineString][] 
    * [OGCPoint][] 
    * [OGCMultiPoint][] 
    * [OGCGeometryCollection][].

[ogcpolygon]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCPolygon.html
[ogcmultipolygon]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCMultiPolygon.html
[ogclinestring]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCLineString.html
[ogcmultilinestring]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCMultiLineString.html
[ogcpoint]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCPoint.html
[ogcmultipoint]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCMultiPoint.html
[ogcgeometrycollection]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/ogc/OGCConcreteGeometryCollection.html

### **List of Operations**
In geometry-api-java, the geometry is planar with the exception of GeometryEngine.geodesicDistanceOnWGS84.  The X/Y values are considered on an infinite plane, and all operations are executed based on that assumption.

* ##### **Topological operations**
    _Boolean operations on Polygons, Polylines, Points and MultiPoints._
    * __[Cut](http://esri.github.io/geometry-api-java/doc/Cut.html)__
    * [Difference](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorDifference.html)
    * __[Intersection](http://esri.github.io/geometry-api-java/doc/Intersection.html)__
    * [Symmetric Difference](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSymmetricDifference.html)
    * [Union](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorUnion.html)


* ##### **Validation**
    * [What is a simple polygon?](https://github.com/Esri/geometry-api-java/wiki/What-is-a-simple-polygon)
    * [Simplify][] - validates and fixes the geometry to be correct for storage in geodatabase
    * [IsSimple][] - validates the geometry to be correct for storage in geodatabase
    * [Simplify with OGC restrictions][simplifyogc] - validates and fixes the geometry to be correct according to OGC rules
    * [IsSimple with OGC restrictions][issimpleogc] - checks if the geometry is correct according to OGC rules

[simplify]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSimplify.html
[issimple]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSimplify.html
[simplifyogc]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSimplifyOGC.html
[issimpleogc]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorSimplifyOGC.html

* ##### **Relational operations**
    _Read [Performing relational operations](http://esri.github.io/geometry-api-java/doc/RelationalOperators.html)._
    * [Relate using DE-9IM matrix](http://esri.github.io/geometry-api-java/doc/Relate.html)
    * __[Contains](http://esri.github.io/geometry-api-java/doc/Contains.html)__
    * __[Crosses](http://esri.github.io/geometry-api-java/doc/Crosses.html)__
    * __[Disjoint](http://esri.github.io/geometry-api-java/doc/Disjoint.html)__
    * __[Equals](http://esri.github.io/geometry-api-java/doc/Equals.html)__
    * __[Intersects](http://esri.github.io/geometry-api-java/doc/Intersects.html)__
    * __[Overlaps](http://esri.github.io/geometry-api-java/doc/Overlaps.html)__
    * __[Touches](http://esri.github.io/geometry-api-java/doc/Touches.html)__
    * __[Within](http://esri.github.io/geometry-api-java/doc/Within.html)__

* ##### **Import/Export operations**
    * [From Esri Shape](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromESRIShape.html), [To Esri Shape](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorExportToESRIShape.html)
    * [From REST Json](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromJson.html), [To REST Json](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorExportToJson.html)
    * [From GeoJson](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromGeoJson.html), [To GeoJson](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorExportToGeoJson.html)
    * [From WKT](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromWkt.html), [To WKT](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorExportToWkt.html)
    * [From WKB](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorImportFromWkb.html), [To WKB](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorExportToWkb.html)

* ##### **Other operations**
    * [Boundary][] - creates a geometry that is the boundary of a given geometry
    * __[Buffer][]__ - creates buffer polygon around the given geometry
    * [Clip][] - clips geometries with a 2-dimensional envelope
    * [Convex Hull][] - creates the convex hull of a given geometry
    * [Densify][] - densifies geometries by plotting points between existing vertices
    * [Distance][] - calculates the distance between two geometries
    * [Generalize][] - simplifies geometries using the Douglas-Peucker algorithm
    * [Offset][] - creates geometries that are offset from the input geometries by a given distance 
    * [Proximity][] - finds the closest point on a geometry to a given point
    * [Quadtree structure][Qtree] - can be used for spatial indexing
    * [Geodesic Distance][] (see geodesicDistanceOnWGS84 in GeometryEngine) - calculates the shortest distance between two points on the WGS84 spheroid

#### **Accelerators**
* Certain operations can be accelerated to perform faster when a geometry instance is used over and over. This is achieved using the [Operator's](http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/Operator.html) accelerateGeometry method. Depending on the acceleration degree, the acceleration builds and attaches to the geometry a quad tree and/or a rasterized representation (a hit map). Presently, some relational operators and some topological operators benefit from the acceleration.

#### **Tolerance**
* Relational, Topological, Validation, and some other operators use XY tolerance (aka cluster tolerance) in processing. The _**tolerance**_ is used to set the minimum distance between coordinates below which the coordinates are considered equal. The _tolerance value is derived from the SpatialReference instance_ and is around 1 mm. This value should match the default value of tolerance in Geodatabase. _When SpatialReference instance is not provided (null), the operators use a small value derived from the bounding box_ of the geometries participating in the operation. The _**OperatorSimplify**_, when used together with a SpatialReference instance, will enforce the tolerance value thus ensuring validity of the generated geometry for storing with Geodatabase.

[boundary]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorBoundary.html
[buffer]:http://esri.github.io/geometry-api-java/doc/Buffer.html
[clip]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorClip.html
[convex hull]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorConvexHull.html
[densify]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorDensifyByLength.html
[distance]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorDistance.html
[generalize]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorGeneralize.html
[offset]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorOffset.html
[proximity]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/OperatorProximity2D.html
[Qtree]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/QuadTree.html
[geodesic distance]:http://esri.github.io/geometry-api-java/javadoc/com/esri/core/geometry/GeometryEngine.html#geodesicDistanceOnWGS84(com.esri.core.geometry.Point,com.esri.core.geometry.Point)


