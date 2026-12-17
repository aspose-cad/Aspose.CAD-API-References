---
title: "PathFigure Class"
linktitle: "PathFigure"
articleTitle: "PathFigure"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.PathFigure class. The path figure. A PathFigure element is composed of a set of one or more line or curve..."
type: docs
weight: 210
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/pathfigure/"
keywords: "PathFigure, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PathFigure class

The path figure.
A PathFigure element is composed of a set of one or more line or curve segments.
The segment elements define the shape of the path figure.
The initial point of the first segment element is specified as the StartPoint attribute of the path figure.
The last point of each segment element is the first point of the following segment element.

```java
public class PathFigure
```

## Constructors

| Name | Description |
| --- | --- |
| [PathFigure](#constructor)() | Initializes a new instance of the `PathFigure` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getItems](#getitems)() | Returns the segment elements. Segment elements are: • ArcSegment. • PolyBezierSegment. • PolyLineSegment. • PolyQuadraticBezierSegment. |
| [getStartPoint](#getstartpoint)() | Returns the start point. Specifies the starting point for the first segment of the path figure. |
| [hashCode](#hashcode)() |  |
| [isClosed](#isclosed)() | Returns a value indicating whether is closed. Specifies whether the path is closed. If set to true, the stroke is drawn "closed", that is, the last point in the last segment of the path figure is connected with the point specified in the StartPoint attribute, otherwise the stroke is drawn "open", and the last point is not connected to the start point. Only applicable if the path figure is used in a Path element that specifies a stroke. |
| [isFilled](#isfilled)() | Returns a value indicating whether is filled. Specifies whether the path figure is used in computing the area of the containing path geometry. Can be true or false. When set to false, the path figure is considered only for stroking. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setClosed](#setclosed)(boolean) | Sets a value indicating whether is closed. Specifies whether the path is closed. If set to true, the stroke is drawn "closed", that is, the last point in the last segment of the path figure is connected with the point specified in the StartPoint attribute, otherwise the stroke is drawn "open", and the last point is not connected to the start point. Only applicable if the path figure is used in a Path element that specifies a stroke. |
| [setFilled](#setfilled)(boolean) | Sets a value indicating whether is filled. Specifies whether the path figure is used in computing the area of the containing path geometry. Can be true or false. When set to false, the path figure is considered only for stroking. |
| [setItems](#setitems)(Object[]) | Sets the segment elements. Segment elements are: • ArcSegment. • PolyBezierSegment. • PolyLineSegment. • PolyQuadraticBezierSegment. |
| [setStartPoint](#setstartpoint)(String) | Sets the start point. Specifies the starting point for the first segment of the path figure. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### PathFigure() {#constructor}

Initializes a new instance of the [`PathFigure`](../pathfigure/) class.

### equals(Object) {#equals}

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

### getItems() {#getitems}

Returns the segment elements.
Segment elements are:
• ArcSegment.
• PolyBezierSegment.
• PolyLineSegment.
• PolyQuadraticBezierSegment.

```java
public final Object[] getItems()
```

**Returns:** the segment elements. Segment elements are: • ArcSegment. • PolyBezierSegment. • PolyLineSegment. • PolyQuadraticBezierSegment.

### getStartPoint() {#getstartpoint}

Returns the start point.
Specifies the starting point for the first segment of the path figure.

```java
public final String getStartPoint()
```

**Returns:** the start point. Specifies the starting point for the first segment of the path figure.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isClosed() {#isclosed}

Returns a value indicating whether is closed.
Specifies whether the path is closed.
If set to true, the stroke is drawn "closed", that is,
the last point in the last segment of the path figure is connected with
the point specified in the StartPoint attribute,
otherwise the stroke is drawn "open", and the last point is not connected to the start point.
Only applicable if the path figure is used in a Path element that specifies a stroke.

```java
public final boolean isClosed()
```

**Returns:** a value indicating whether is closed. Specifies whether the path is closed. If set to true, the stroke is drawn "closed", that is, the last point in the last segment of the path figure is connected with the point specified in the StartPoint attribute, otherwise the stroke is drawn "open", and the last point is not connected to the start point. Only applicable if the path figure is used in a Path element that specifies a stroke.

### isFilled() {#isfilled}

Returns a value indicating whether is filled.
Specifies whether the path figure is used in computing the area
of the containing path geometry.
Can be true or false.
When set to false, the path figure is considered only for stroking.

```java
public final boolean isFilled()
```

**Returns:** a value indicating whether is filled. Specifies whether the path figure is used in computing the area of the containing path geometry. Can be true or false. When set to false, the path figure is considered only for stroking.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setClosed(boolean) {#setclosed}

Sets a value indicating whether is closed.
Specifies whether the path is closed.
If set to true, the stroke is drawn "closed", that is,
the last point in the last segment of the path figure is connected with
the point specified in the StartPoint attribute,
otherwise the stroke is drawn "open", and the last point is not connected to the start point.
Only applicable if the path figure is used in a Path element that specifies a stroke.

```java
public final void setClosed(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether is closed. Specifies whether the path is closed. If set to true, the stroke is drawn "closed", that is, the last point in the last segment of the path figure is connected with the point specified in the StartPoint attribute, otherwise the stroke is drawn "open", and the last point is not connected to the start point. Only applicable if the path figure is used in a Path element that specifies a stroke. |

### setFilled(boolean) {#setfilled}

Sets a value indicating whether is filled.
Specifies whether the path figure is used in computing the area
of the containing path geometry.
Can be true or false.
When set to false, the path figure is considered only for stroking.

```java
public final void setFilled(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether is filled. Specifies whether the path figure is used in computing the area of the containing path geometry. Can be true or false. When set to false, the path figure is considered only for stroking. |

### setItems(Object[]) {#setitems}

Sets the segment elements.
Segment elements are:
• ArcSegment.
• PolyBezierSegment.
• PolyLineSegment.
• PolyQuadraticBezierSegment.

```java
public final void setItems(Object[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object[] | the segment elements. Segment elements are: • ArcSegment. • PolyBezierSegment. • PolyLineSegment. • PolyQuadraticBezierSegment. |

### setStartPoint(String) {#setstartpoint}

Sets the start point.
Specifies the starting point for the first segment of the path figure.

```java
public final void setStartPoint(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the start point. Specifies the starting point for the first segment of the path figure. |

### toString() {#tostring}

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

### See Also

* namespace [com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto](../../com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/)
* assembly [Aspose.CAD](../../)

