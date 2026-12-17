---
title: "InterpolatedInterior Class"
linktitle: "InterpolatedInterior"
articleTitle: "InterpolatedInterior"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.InterpolatedInterior class. Class=5, ElementId=43"
type: docs
weight: 1240
url: "/java/com.aspose.cad.fileformats.cgm.commands/interpolatedinterior/"
keywords: "InterpolatedInterior, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## InterpolatedInterior class

Class=5, ElementId=43

```java
public class InterpolatedInterior extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [InterpolatedInterior](#constructor)(CgmFile) | Initializes a new instance of the InterpolatedInterior class. |
| [InterpolatedInterior](#constructor_1)(CgmFile, int, IGenericEnumerable&lt;Double&gt;, IGenericEnumerable&lt;Double&gt;, IGenericEnumerable&lt;Double&gt;, IGenericEnumerable&lt;CgmColor&gt;) | Initializes a new instance of the InterpolatedInterior class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColors](#getcolors)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getGeoX](#getgeox)() |  |
| [getGeoY](#getgeoy)() |  |
| [getStageDesignators](#getstagedesignators)() |  |
| [getStyle](#getstyle)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setColors](#setcolors)(List&lt;CgmColor&gt;) |  |
| [setGeoX](#setgeox)(List&lt;Double&gt;) |  |
| [setGeoY](#setgeoy)(List&lt;Double&gt;) |  |
| [setStageDesignators](#setstagedesignators)(List&lt;Double&gt;) |  |
| [setStyle](#setstyle)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### InterpolatedInterior(CgmFile) {#constructor}

Initializes a new instance of the InterpolatedInterior class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### InterpolatedInterior(CgmFile, int, IGenericEnumerable&lt;Double&gt;, IGenericEnumerable&lt;Double&gt;, IGenericEnumerable&lt;Double&gt;, IGenericEnumerable&lt;CgmColor&gt;) {#constructor_1}

Initializes a new instance of the InterpolatedInterior class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| style | int |  |
| geoX | IGenericEnumerable<Double> |  |
| geoY | IGenericEnumerable<Double> |  |
| stageDesignators | IGenericEnumerable<Double> |  |
| colors | IGenericEnumerable<CgmColor> |  |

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

### getColors() {#getcolors}

```java
public final List<CgmColor> getColors()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[CgmColor](../../../com.aspose.cad.fileformats.cgm.classes/cgmcolor/)>

### getGeoX() {#getgeox}

```java
public final List<Double> getGeoX()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>

### getGeoY() {#getgeoy}

```java
public final List<Double> getGeoY()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>

### getStageDesignators() {#getstagedesignators}

```java
public final List<Double> getStageDesignators()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>

### getStyle() {#getstyle}

```java
public final int getStyle()
```

**Returns:** int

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

### readFromBinary(IBinaryReader) {#readfrombinary}

Reads the binary data from the reader

```java
public void readFromBinary(IBinaryReader reader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| reader | IBinaryReader |  |

### setColors(List&lt;CgmColor&gt;) {#setcolors}

```java
public final void setColors(List<CgmColor> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CgmColor> |  |

### setGeoX(List&lt;Double&gt;) {#setgeox}

```java
public final void setGeoX(List<Double> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Double> |  |

### setGeoY(List&lt;Double&gt;) {#setgeoy}

```java
public final void setGeoY(List<Double> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Double> |  |

### setStageDesignators(List&lt;Double&gt;) {#setstagedesignators}

```java
public final void setStageDesignators(List<Double> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Double> |  |

### setStyle(int) {#setstyle}

```java
public final void setStyle(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

* class [Command](../command/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

