---
title: "CadEntityTypeName Enum"
linktitle: "CadEntityTypeName"
articleTitle: "CadEntityTypeName"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadconsts.CadEntityTypeName enum. Contains Entity names"
type: docs
weight: 130
url: "/java/com.aspose.cad.fileformats.cad.cadconsts/cadentitytypename/"
product_version: "26.10"
---
## CadEntityTypeName enumeration

Contains Entity names

```java
public enum CadEntityTypeName extends Enum<CadEntityTypeName>
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NONE |  | NONE - default type |
| FACE3D |  | 3DFACE entity |
| SOLID3D |  | 3DSOLID entity |
| ACAD_PROXY_ENTITY |  | ACAD_PROXY_ENTITY entity |
| ARC |  | ARC entity |
| ATTDEF |  | ATTDEF entity |
| ATTRIB |  | ATTRIB entity |
| BODY |  | BODY entity |
| COORDINATIONMODEL |  | The coordination model entity |
| DIMENSION |  | DIMENSION entity |
| ELLIPSE |  | ELLIPSE entity |
| HATCH |  | HATCH entity |
| HELIX |  | HELIX entity |
| HEADER |  | HEADER entity |
| IMAGE |  | IMAGE entity |
| INSERT |  | INSERT entity |
| CadCalloutLine |  | Callout line entity |
| CadCalloutData |  | Callout context data entity |
| LEADER |  | Callout LEADER entity |
| LIGHT |  | LIGHT entity |
| LWPOLYLINE |  | LWPOLYLINE entity |
| MESH |  | MESH entity |
| MLINE |  | MLINE entity |
| CadCallOutStyle |  | MLEADERSTYLE entity |
| MLEADERSTYLE |  | MLEADERSTYLE entity |
| MULTILEADER |  | MULTILEADER entity |
| MTEXT |  | MTEXT entity |
| OLEFRAME |  | OLEFRAME entity |
| OLE2FRAME |  | OLE@FRAME entity |
| POINT |  | POINT entity |
| POLYLINE |  | POLYLINE entity |
| RAY |  | RAY entity |
| REGION |  | REGION entity |
| SECTION |  | SECTION entity |
| SEQEND |  | SEQEND entity |
| SHAPE |  | SHAPE entity |
| SOLID |  | SOLID entity |
| SPLINE |  | SPLINE entity |
| SUN |  | SUN entity |
| SURFACE |  | SURFACE entity |
| ACAD_TABLE |  | TABLE entity |
| TEXT |  | TEXT entity |
| UNDERLAY |  | UNDERLAY entity |
| PDFUNDERLAY |  | PDFUNDERLAY entity |
| DWFUNDERLAY |  | DWFUNDERLAY entity |
| DGNUNDERLAY |  | DGNUNDERLAY entity |
| VERTEX |  | VERTEX entity |
| VIEWPORT |  | VIEWPORT entity |
| WIPEOUT |  | WIPEOUT entity |
| LINE |  | The line entity |
| XLINE |  | The Xline entity |
| CIRCLE |  | The circle entity |
| TRACE |  | The trace entity |
| TOLERANCE |  | The tolerance entity |
| PLANESURFACE |  | Plane surface |
| REVOLVEDSURFACE |  | Revolved surface |
| EXTRUDEDSURFACE |  | Extruded surface |
| SWEPTSURFACE |  | Swept surface |
| LOFTEDSURFACE |  | The lofted surface |
| ACIDBLOCKREFERENCE |  | ACIDBLOCKREFERENCE |
| ARC_DIMENSION |  | ARC_DIMENSION entity |
| LARGE_RADIAL_DIMENSION |  | LARGE_RADIAL_DIMENSION entity |
| EMBEDDEDIMAGE |  | EMBEDDED IMAGE entity |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| static [valueOf](#valueof)(String) | Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| static [values](#values)() | Returns an array containing the constants of this enum type, in the order they are declared. This method may be used to iterate over the constants as follows: |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### valueOf(String) {#valueof}

Returns the enum constant of this type with the specified name.
The string must match exactly an identifier used to declare an
enum constant in this type. (Extraneous whitespace characters are
not permitted.)

```java
public static CadEntityTypeName valueOf(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | the name of the enum constant to be returned. |

**Returns:** the enum constant with the specified name

| Exception | Condition |
| --- | --- |
| [IllegalArgumentException](https://docs.oracle.com/javase/8/docs/api/java/lang/IllegalArgumentException.html) | if this enum type has no constant with the specified name |
| [NullPointerException](https://docs.oracle.com/javase/8/docs/api/java/lang/NullPointerException.html) | if the argument is null |

### values() {#values}

Returns an array containing the constants of this enum type, in
the order they are declared. This method may be used to iterate
over the constants as follows:

```java
public static CadEntityTypeName[] values()
```

**Returns:** an array containing the constants of this enum type, in the order they are declared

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

* namespace [com.aspose.cad.fileformats.cad.cadconsts](../../com.aspose.cad.fileformats.cad.cadconsts/)
* assembly [Aspose.CAD](../../)

