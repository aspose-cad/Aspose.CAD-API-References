---
title: "NurbsSurface Class"
linktitle: "NurbsSurface"
articleTitle: "NurbsSurface"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.NurbsSurface class. The NURBS surface. Describes a NURBS surface in 3D space."
type: docs
weight: 860
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/nurbssurface/"
keywords: "NurbsSurface, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## NurbsSurface class

The NURBS surface.
Describes a NURBS surface in 3D space.

```java
public class NurbsSurface extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [NurbsSurface](#constructor)() | Initializes a new instance of the `NurbsSurface` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getClosedU](#getclosedu)() | Returns a value indicating whether is closed u. Specifies whether a NURBS curve is closed for the u direction. The default is false. Optional. |
| [getClosedV](#getclosedv)() | Returns a value indicating whether is closed v. Specifies whether a NURBS curve is closed for the v direction. The default is false. Optional. |
| [getControlVertices](#getcontrolvertices)() | Returns the control vertices. |
| [getDegreeU](#getdegreeu)() | Returns the degree u. Specifies the degree of the NURBS curve for the u direction. Required. |
| [getDegreeV](#getdegreev)() | Returns the degree v. Specifies the degree of the NURBS curve for the v direction. Required. |
| [getExtra](#getextra)() | Returns the extra. |
| [getSource](#getsource)() | Returns the source. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setClosedU](#setclosedu)(boolean) | Sets a value indicating whether is closed u. Specifies whether a NURBS curve is closed for the u direction. The default is false. Optional. |
| [setClosedV](#setclosedv)(boolean) | Sets a value indicating whether is closed v. Specifies whether a NURBS curve is closed for the v direction. The default is false. Optional. |
| [setControlVertices](#setcontrolvertices)(ControlVertices) | Sets the control vertices. |
| [setDegreeU](#setdegreeu)(long) | Sets the degree u. Specifies the degree of the NURBS curve for the u direction. Required. |
| [setDegreeV](#setdegreev)(long) | Sets the degree v. Specifies the degree of the NURBS curve for the v direction. Required. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setSource](#setsource)(Source[]) | Sets the source. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### NurbsSurface() {#constructor}

Initializes a new instance of the [`NurbsSurface`](../nurbssurface/) class.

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

### getClosedU() {#getclosedu}

Returns a value indicating whether is closed u. Specifies whether a NURBS curve is closed for the u direction. The default is false. Optional.

```java
public final boolean getClosedU()
```

**Returns:** a value indicating whether is closed u. Specifies whether a NURBS curve is closed for the u direction. The default is false. Optional.

### getClosedV() {#getclosedv}

Returns a value indicating whether is closed v. Specifies whether a NURBS curve is closed for the v direction. The default is false. Optional.

```java
public final boolean getClosedV()
```

**Returns:** a value indicating whether is closed v. Specifies whether a NURBS curve is closed for the v direction. The default is false. Optional.

### getControlVertices() {#getcontrolvertices}

Returns the control vertices.

```java
public final ControlVertices getControlVertices()
```

**Returns:** the control vertices.

### getDegreeU() {#getdegreeu}

Returns the degree u. Specifies the degree of the NURBS curve for the u direction. Required.

```java
public final long getDegreeU()
```

**Returns:** the degree u. Specifies the degree of the NURBS curve for the u direction. Required.

### getDegreeV() {#getdegreev}

Returns the degree v. Specifies the degree of the NURBS curve for the v direction. Required.

```java
public final long getDegreeV()
```

**Returns:** the degree v. Specifies the degree of the NURBS curve for the v direction. Required.

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getSource() {#getsource}

Returns the source.

```java
public final Source[] getSource()
```

**Returns:** the source.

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

### setClosedU(boolean) {#setclosedu}

Sets a value indicating whether is closed u. Specifies whether a NURBS curve is closed for the u direction. The default is false. Optional.

```java
public final void setClosedU(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setClosedV(boolean) {#setclosedv}

Sets a value indicating whether is closed v. Specifies whether a NURBS curve is closed for the v direction. The default is false. Optional.

```java
public final void setClosedV(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setControlVertices(ControlVertices) {#setcontrolvertices}

Sets the control vertices.

```java
public final void setControlVertices(ControlVertices value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ControlVertices | The value to set. |

### setDegreeU(long) {#setdegreeu}

Sets the degree u. Specifies the degree of the NURBS curve for the u direction. Required.

```java
public final void setDegreeU(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The value to set. |

### setDegreeV(long) {#setdegreev}

Sets the degree v. Specifies the degree of the NURBS curve for the v direction. Required.

```java
public final void setDegreeV(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The value to set. |

### setExtra(Extra[]) {#setextra}

Sets the extra.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setSource(Source[]) {#setsource}

Sets the source.

```java
public final void setSource(Source[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Source[] | The value to set. |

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

* class [ColladaElement](../colladaelement/)
* namespace [com.aspose.cad.fileformats.collada.fileparser.elements](../../com.aspose.cad.fileformats.collada.fileparser.elements/)
* assembly [Aspose.CAD](../../)

