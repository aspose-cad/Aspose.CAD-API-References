---
title: "DgnTextElement Class"
linktitle: "DgnTextElement"
articleTitle: "DgnTextElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnTextElement class. Represents text element"
type: docs
weight: 320
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/"
keywords: "DgnTextElement, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnTextElement class

Represents text element

```java
public class DgnTextElement extends DgnDrawingElementBaseQuaternion
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnTextElement](#constructor)(byte[], boolean) | Initializes a new instance of the `DgnTextElement` class |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getFontId](#getfontid)() | Returns font id |
| [getHeightMultiplier](#getheightmultiplier)() | Returns char height in master units |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getJustification](#getjustification)() | Returns justification |
| [getLengthMultiplier](#getlengthmultiplier)() | Returns char width in master units |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getOrigin](#getorigin)() | Returns Bottom left corner of text |
| [getQuaternionRotations](../../com.aspose.cad.fileformats.dgn.dgnelements/dgndrawingelementbasequaternion/#getquaternionrotations)() | Returns |
| [getRotation](#getrotation)() | Returns counterclockwise rotation in degrees |
| [getText](#gettext)() | Returns actual text |
| [getTextSize](#gettextsize)() | Returns text size in UOR |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnTextElement(byte[], boolean) {#constructor}

Initializes a new instance of the `DgnTextElement` class

| Parameter | Type | Description |
| --- | --- | --- |
| rawData | byte[] | raw data |
| is3DElementExpected | boolean | is 3D |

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

### getFontId() {#getfontid}

Returns font id

```java
public int getFontId()
```

**Returns:** font id.

### getHeightMultiplier() {#getheightmultiplier}

Returns char height in master units

```java
public double getHeightMultiplier()
```

**Returns:** char height in master units.

### getJustification() {#getjustification}

Returns justification

```java
public DgnJustificationType getJustification()
```

**Returns:** justification.

### getLengthMultiplier() {#getlengthmultiplier}

Returns char width in master units

```java
public double getLengthMultiplier()
```

**Returns:** char width in master units.

### getMaxPoint() {#getmaxpoint}

Returns the max point of object.

```java
public Cad3DPoint getMaxPoint()
```

**Returns:** Max point of object.

### getMinPoint() {#getminpoint}

Returns the min point of object.

```java
public Cad3DPoint getMinPoint()
```

**Returns:** Min point of object.

### getOrigin() {#getorigin}

Returns Bottom left corner of text

```java
public DgnPoint getOrigin()
```

**Returns:** bottom left corner of text.

### getRotation() {#getrotation}

Returns counterclockwise rotation in degrees

```java
public double getRotation()
```

**Returns:** counterclockwise rotation in degrees.

### getText() {#gettext}

Returns actual text

```java
public String getText()
```

**Returns:** actual text.

### getTextSize() {#gettextsize}

Returns text size in UOR

```java
public SizeF getTextSize()
```

**Returns:** text size in UOR.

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

* class [DgnDrawingElementBaseQuaternion](../dgndrawingelementbasequaternion/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

