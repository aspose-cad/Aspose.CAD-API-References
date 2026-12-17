---
title: "TextDrawable Class"
linktitle: "TextDrawable"
articleTitle: "TextDrawable"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.iges.drawables.TextDrawable class. Provides intermediate Drawable representation of a text in a drawing"
type: docs
weight: 140
url: "/java/com.aspose.cad.fileformats.iges.drawables/textdrawable/"
keywords: "TextDrawable, com.aspose.cad.fileformats.iges.drawables, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TextDrawable class

Provides intermediate Drawable representation of a text in a drawing

```java
public class TextDrawable extends IgesDrawableBase implements IText
```

## Constructors

| Name | Description |
| --- | --- |
| [TextDrawable](#constructor)(String, Point3D, double, double, double, IDrawableProperties) | Creates text Drawable and determines its text boundaries |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAllPoints](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getallpoints)() | Array of all points defining geometry. |
| [getChilds](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEndBottomLine](#getendbottomline)() | Right bottom point of text boundary, maps to AllPoints[3]. |
| [getEntityUID](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getentityuid)() | Unique identifier (line number) of entity that created this entity |
| [getId](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getMirrioring](#getmirrioring)() | Mirroring of text. |
| [getNewPropsDrawable](#getnewpropsdrawable)(IDrawableProperties) | Creates a new Text drawable using geometry of current Text drawable and provided non-geometric properties |
| [getOrientation](#getorientation)() | Horizontal or vertical text. |
| [getOrigin](#getorigin)() | Left bottom point of text boundary, used as origin point of primitive,maps to AllPoints[0] |
| [getProperties](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getproperties)() | Non-geometric properties for geometry. |
| [getText](#gettext)() | Text. |
| [getTransformedDrawable](#gettransformeddrawable)(Point3D[]) | Creates a new Text drawable using provided points and non-geometric properties of current Text drawable |
| [getUpperLeft](#getupperleft)() | Left upper point of text boundary, maps to AllPoints[1]. |
| [getUpperRight](#getupperright)() | Right upper point of text boundary, maps to AllPoints[2]. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setEntityUID](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#setentityuid)(String) | Unique identifier (line number) of entity that created this entity |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TextDrawable(String, Point3D, double, double, double, IDrawableProperties) {#constructor}

Creates text Drawable and determines its text boundaries

| Parameter | Type | Description |
| --- | --- | --- |
| text | String |  |
| origin | Point3D |  |
| angle | double |  |
| width | double |  |
| height | double |  |
| properties | IDrawableProperties |  |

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

### getEndBottomLine() {#getendbottomline}

Right bottom point of text boundary, maps to AllPoints[3].

```java
public final Point3D getEndBottomLine()
```

**Returns:** right bottom point of text boundary, maps to AllPoints[3].

### getMirrioring() {#getmirrioring}

Mirroring of text.

```java
public final TextMirrioring getMirrioring()
```

**Returns:** mirroring of text.

### getNewPropsDrawable(IDrawableProperties) {#getnewpropsdrawable}

Creates a new Text drawable using geometry of current Text drawable and provided non-geometric properties

```java
public IIgesDrawable getNewPropsDrawable(IDrawableProperties props)
```

| Parameter | Type | Description |
| --- | --- | --- |
| props | IDrawableProperties | New non-geometric properties |

**Returns:** New Text drawable with current geometry and new non-geometric properties

### getOrientation() {#getorientation}

Horizontal or vertical text.

```java
public final TextOrientation getOrientation()
```

**Returns:** horizontal or vertical text.

### getOrigin() {#getorigin}

Left bottom point of text boundary, used as origin point of primitive,maps to AllPoints[0]

```java
public final Point3D getOrigin()
```

**Returns:** left bottom point of text boundary, used as origin point of primitive,maps to AllPoints[0].

### getText() {#gettext}

Text.

```java
public final String getText()
```

**Returns:** text.

### getTransformedDrawable(Point3D[]) {#gettransformeddrawable}

Creates a new Text drawable using provided points and non-geometric properties of current Text drawable

```java
public IIgesDrawable getTransformedDrawable(Point3D[] newPoints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newPoints | Point3D[] | All points defining new geometry |

**Returns:** New Text drawable with new geometry and current non-geometric properties

### getUpperLeft() {#getupperleft}

Left upper point of text boundary, maps to AllPoints[1].

```java
public final Point3D getUpperLeft()
```

**Returns:** left upper point of text boundary, maps to AllPoints[1].

### getUpperRight() {#getupperright}

Right upper point of text boundary, maps to AllPoints[2].

```java
public final Point3D getUpperRight()
```

**Returns:** right upper point of text boundary, maps to AllPoints[2].

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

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

* class [IgesDrawableBase](../igesdrawablebase/)
* interface [IText](../itext/)
* namespace [com.aspose.cad.fileformats.iges.drawables](../../com.aspose.cad.fileformats.iges.drawables/)
* assembly [Aspose.CAD](../../)

