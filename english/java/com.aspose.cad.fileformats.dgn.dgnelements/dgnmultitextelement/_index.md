---
title: "DgnMultiTextElement Class"
linktitle: "DgnMultiTextElement"
articleTitle: "DgnMultiTextElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnMultiTextElement class. Represents multi-line text element"
type: docs
weight: 190
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgnmultitextelement/"
keywords: "DgnMultiTextElement, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnMultiTextElement class

Represents multi-line text element

```java
public class DgnMultiTextElement extends DgnTextElement
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnMultiTextElement](#constructor)(byte[], boolean) | Initializes a new instance of the `DgnMultiTextElement` class |

## Methods

| Name | Description |
| --- | --- |
| [addEntity](#addentity)(DgnDrawableEntityBase) | Adds text element |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getFontId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/#getfontid)() | Returns font id |
| [getHeightMultiplier](../../com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/#getheightmultiplier)() | Returns char height in master units |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getJustification](../../com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/#getjustification)() | Returns justification |
| [getLengthMultiplier](../../com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/#getlengthmultiplier)() | Returns char width in master units |
| [getLineSpacing](#getlinespacing)() | Returns line spacing |
| [getLinesNumber](#getlinesnumber)() | Returns number of lines |
| [getMaxPoint](../../com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/#getmaxpoint)() | Returns the max point of object. |
| [getMaximumlengthAllowUsed](#getmaximumlengthallowused)() | Returns maximum length allowed to use |
| [getMaximumlengthAllowed](#getmaximumlengthallowed)() | Returns maximum length allowed |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getMinPoint](../../com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/#getminpoint)() | Returns the min point of object. |
| [getNodeNumber](#getnodenumber)() | Returns nodes number |
| [getOrigin](../../com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/#getorigin)() | Returns Bottom left corner of text |
| [getQuaternionRotations](../../com.aspose.cad.fileformats.dgn.dgnelements/dgndrawingelementbasequaternion/#getquaternionrotations)() | Returns |
| [getRotation](../../com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/#getrotation)() | Returns counterclockwise rotation in degrees |
| [getStrings](#getstrings)() | Returns lines |
| [getText](../../com.aspose.cad.fileformats.dgn.dgnelements/dgntextelement/#gettext)() | Returns actual text |
| [getTextSize](#gettextsize)() | Returns text size in UOR |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnMultiTextElement(byte[], boolean) {#constructor}

Initializes a new instance of the `DgnMultiTextElement` class

| Parameter | Type | Description |
| --- | --- | --- |
| rawData | byte[] | raw data |
| is3DElementExpected | boolean | is 3D |

### addEntity(DgnDrawableEntityBase) {#addentity}

Adds text element

```java
public final void addEntity(DgnDrawableEntityBase entity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entity | DgnDrawableEntityBase | element to add |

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

### getLineSpacing() {#getlinespacing}

Returns line spacing

```java
public int getLineSpacing()
```

**Returns:** line spacing.

### getLinesNumber() {#getlinesnumber}

Returns number of lines

```java
public int getLinesNumber()
```

**Returns:** number of lines.

### getMaximumlengthAllowUsed() {#getmaximumlengthallowused}

Returns maximum length allowed to use

```java
public short getMaximumlengthAllowUsed()
```

**Returns:** maximum length allowed to use.

### getMaximumlengthAllowed() {#getmaximumlengthallowed}

Returns maximum length allowed

```java
public short getMaximumlengthAllowed()
```

**Returns:** maximum length allowed.

### getNodeNumber() {#getnodenumber}

Returns nodes number

```java
public int getNodeNumber()
```

**Returns:** nodes number.

### getStrings() {#getstrings}

Returns lines

```java
public final List<DgnDrawableEntityBase> getStrings()
```

**Returns:** lines.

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

* class [DgnTextElement](../dgntextelement/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

