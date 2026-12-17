---
title: "Polyline Class"
linktitle: "Polyline"
articleTitle: "Polyline"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.iges.drawables.Polyline class. Provides intermediate Drawable representation in form of segmented line"
type: docs
weight: 130
url: "/java/com.aspose.cad.fileformats.iges.drawables/polyline/"
keywords: "Polyline, com.aspose.cad.fileformats.iges.drawables, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Polyline class

Provides intermediate Drawable representation in form of segmented line

```java
public class Polyline extends IgesDrawableBase implements IPolyLine
```

## Constructors

| Name | Description |
| --- | --- |
| [Polyline](#constructor)(CgmFile) | Initializes a new instance of the Polyline class. |
| [Polyline](#constructor_1)(CgmFile, CgmPoint[]) | Initializes a new instance of the Polyline class. |
| [Polyline](#constructor_2)(IDrawableProperties, Point3D[]) | Creates new Miltisegment line geometric representation from geometry points and non-geometry properties |

## Methods

| Name | Description |
| --- | --- |
| [compareTo](#compareto)(Polyline) |  |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [getAllPoints](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getallpoints)() | Array of all points defining geometry. |
| [getChilds](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getEntityUID](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getentityuid)() | Unique identifier (line number) of entity that created this entity |
| [getId](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getNewPropsDrawable](#getnewpropsdrawable)(IDrawableProperties) | Creates a new drawable using geometry of current drawable and provided non-geometric properties |
| [getPoints](#getpoints)() |  |
| [getProperties](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getproperties)() | Non-geometric properties for geometry. |
| [getTransformedDrawable](#gettransformeddrawable)(Point3D[]) | Creates a new drawable using provided points and non-geometric properties of current drawable |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [isSimpleLine](#issimpleline)() |  |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setEntityUID](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#setentityuid)(String) | Unique identifier (line number) of entity that created this entity |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### Polyline(CgmFile) {#constructor}

Initializes a new instance of the Polyline class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### Polyline(CgmFile, CgmPoint[]) {#constructor_1}

Initializes a new instance of the Polyline class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| points | CgmPoint[] |  |

### Polyline(IDrawableProperties, Point3D[]) {#constructor_2}

Creates new Miltisegment line geometric representation from geometry points and non-geometry properties

| Parameter | Type | Description |
| --- | --- | --- |
| properties | IDrawableProperties | Non-geometric properties |
| pointList | Point3D[] | List of points defining line segments (end of a segment is beginning of another segment) |

### compareTo(Polyline) {#compareto}

```java
public final int compareTo(Polyline other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Polyline |  |

**Returns:** int

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getNewPropsDrawable(IDrawableProperties) {#getnewpropsdrawable}

Creates a new drawable using geometry of current drawable and provided non-geometric properties

```java
public IIgesDrawable getNewPropsDrawable(IDrawableProperties props)
```

| Parameter | Type | Description |
| --- | --- | --- |
| props | IDrawableProperties | New non-geometric properties |

**Returns:** New drawable with current geometry and new non-geometric properties

### getPoints() {#getpoints}

```java
public final CgmPoint[] getPoints()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)[]

### getTransformedDrawable(Point3D[]) {#gettransformeddrawable}

Creates a new drawable using provided points and non-geometric properties of current drawable

```java
public IIgesDrawable getTransformedDrawable(Point3D[] newPoints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newPoints | Point3D[] | All points defining new geometry |

**Returns:** New drawable with new geometry and current non-geometric properties

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### isSimpleLine() {#issimpleline}

```java
public final boolean isSimpleLine()
```

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### readFromBinary(IBinaryReader) {#readfrombinary}

Reads the binary data from the reader

```java
public void readFromBinary(IBinaryReader reader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| reader | IBinaryReader |  |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### wait() {#wait}

```java
public final void wait()
```

### wait(long) {#wait_1}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_2}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### writeAsBinary(IBinaryWriter) {#writeasbinary}

Writes/exports the command as binary mode

```java
public void writeAsBinary(IBinaryWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IBinaryWriter | The writer to write the binary content to. |

### writeAsClearText(IClearTextWriter) {#writeascleartext}

Writes/exports the command as clear text mode

```java
public void writeAsClearText(IClearTextWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IClearTextWriter | The text writer to write the clear text to. |

### See Also

* class [IgesDrawableBase](../igesdrawablebase/)
* interface [IPolyLine](../ipolyline/)
* namespace [com.aspose.cad.fileformats.iges.drawables](../../com.aspose.cad.fileformats.iges.drawables/)
* assembly [Aspose.CAD](../../)

