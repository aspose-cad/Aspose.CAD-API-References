---
title: "DrawableProperties Class"
linktitle: "DrawableProperties"
articleTitle: "DrawableProperties"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.iges.drawables.DrawableProperties class. Set of non-geometric properties for Drawable"
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.iges.drawables/drawableproperties/"
keywords: "DrawableProperties, com.aspose.cad.fileformats.iges.drawables, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DrawableProperties class

Set of non-geometric properties for Drawable

```java
public class DrawableProperties implements IDrawableProperties
```

## Constructors

| Name | Description |
| --- | --- |
| [DrawableProperties](#constructor)(ColorRGB, double, boolean, double, LinePatternPredef) | Constructor that takes values for all fields |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](#getcolor)() | Color of an `com.aspose.cad.fileformats.iges.drawables.IIgesDrawable` object |
| [getLinePattern](#getlinepattern)() | Line pattern for lines that the parent `com.aspose.cad.fileformats.iges.drawables.IIgesDrawable` consist of |
| [getLineThickness](#getlinethickness)() | Thickness of lines that the parent `com.aspose.cad.fileformats.iges.drawables.IIgesDrawable` consistf of |
| [getUnitToMmRate](#getunittommrate)() | Ratio of document's measurement units to millimeters. |
| [getVisible](#getvisible)() | Visibility of the parent Drawable instance |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DrawableProperties(ColorRGB, double, boolean, double, LinePatternPredef) {#constructor}

Constructor that takes values for all fields

| Parameter | Type | Description |
| --- | --- | --- |
| color | ColorRGB | `com.aspose.cad.fileformats.iges.commondefinitions.ColorRGB` struct or null if no color specified |
| lineThickness | double | Line thickness in same units as document |
| visible | boolean | Visibility of parent `com.aspose.cad.fileformats.iges.drawables.IIgesDrawable` |
| UnitToMM | double | Ratio of document units to millimeters |
| linePattern | LinePatternPredef | A value from `com.aspose.cad.fileformats.iges.drawables.LinePatternPredef` describing line pattern for parent `com.aspose.cad.fileformats.iges.drawables.IIgesDrawable`'s lines |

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

### getColor() {#getcolor}

Color of an `com.aspose.cad.fileformats.iges.drawables.IIgesDrawable` object

```java
public ColorRGB getColor()
```

**Returns:** `com.aspose.cad.fileformats.iges.commondefinitions.ColorRGB` struct if color is set, null if color is not set

### getLinePattern() {#getlinepattern}

Line pattern for lines that the parent `com.aspose.cad.fileformats.iges.drawables.IIgesDrawable` consist of

```java
public LinePatternPredef getLinePattern()
```

**Returns:** A value from `com.aspose.cad.fileformats.iges.drawables.LinePatternPredef` enum

### getLineThickness() {#getlinethickness}

Thickness of lines that the parent `com.aspose.cad.fileformats.iges.drawables.IIgesDrawable` consistf of

```java
public double getLineThickness()
```

**Returns:** Thickness of line in same units as document

### getUnitToMmRate() {#getunittommrate}

Ratio of document's measurement units to millimeters.

```java
public double getUnitToMmRate()
```

**Returns:** How many millimeters are in one document's unit

### getVisible() {#getvisible}

Visibility of the parent Drawable instance

```java
public boolean getVisible()
```

**Returns:** `true` if `com.aspose.cad.fileformats.iges.drawables.IIgesDrawable` should be rendered, `false` if it shouldn't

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

* interface [IDrawableProperties](../idrawableproperties/)
* namespace [com.aspose.cad.fileformats.iges.drawables](../../com.aspose.cad.fileformats.iges.drawables/)
* assembly [Aspose.CAD](../../)

