---
title: "Matrix3x2 Class"
linktitle: "Matrix3x2"
articleTitle: "Matrix3x2"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.math.Matrix3x2 class. Java counterpart of System.Numerics.Matrix3x2 used by glTF texture transforms."
type: docs
weight: 20
url: "/java/com.aspose.cad.math/matrix3x2/"
keywords: "Matrix3x2, com.aspose.cad.math, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Matrix3x2 class

Java counterpart of System.Numerics.Matrix3x2 used by glTF texture transforms.

```java
public class Matrix3x2 extends com.aspose.ms.lang.Struct<Matrix3x2> implements Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Matrix3x2](#constructor)() | Initializes a new instance of the Matrix3x2 class. |
| [Matrix3x2](#constructor_1)(float, float, float, float, float, float) | Initializes a new instance of the Matrix3x2 class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Matrix3x2) |  |
| [clone](#clone)() |  |
| static [createRotation](#createrotation)(float) |  |
| static [createScale](#createscale)(Vector2) |  |
| static [createTranslation](#createtranslation)(Vector2) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| static [getIdentity](#getidentity)() |  |
| [getIsIdentity](#getisidentity)() |  |
| [hashCode](#hashcode)() |  |
| static [multiply](#multiply)(Matrix3x2, Matrix3x2) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| M11 |  |
| M12 |  |
| M21 |  |
| M22 |  |
| M31 |  |
| M32 |  |

### Matrix3x2() {#constructor}

Initializes a new instance of the Matrix3x2 class.

### Matrix3x2(float, float, float, float, float, float) {#constructor_1}

Initializes a new instance of the Matrix3x2 class.

| Parameter | Type | Description |
| --- | --- | --- |
| m11 | float |  |
| m12 | float |  |
| m21 | float |  |
| m22 | float |  |
| m31 | float |  |
| m32 | float |  |

### Clone() {#clone}

```java
public Matrix3x2 Clone()
```

**Returns:** [Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)

### CloneTo(Matrix3x2) {#cloneto}

```java
public void CloneTo(Matrix3x2 that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Matrix3x2 |  |

### clone() {#clone}

```java
public Matrix3x2 clone()
```

**Returns:** [Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)

### createRotation(float) {#createrotation}

```java
public static Matrix3x2 createRotation(float radians)
```

| Parameter | Type | Description |
| --- | --- | --- |
| radians | float |  |

**Returns:** [Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)

### createScale(Vector2) {#createscale}

```java
public static Matrix3x2 createScale(Vector2 scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scale | Vector2 |  |

**Returns:** [Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)

### createTranslation(Vector2) {#createtranslation}

```java
public static Matrix3x2 createTranslation(Vector2 translation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| translation | Vector2 |  |

**Returns:** [Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)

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

### getIdentity() {#getidentity}

```java
public static Matrix3x2 getIdentity()
```

**Returns:** [Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)

### getIsIdentity() {#getisidentity}

```java
public boolean getIsIdentity()
```

**Returns:** boolean

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### multiply(Matrix3x2, Matrix3x2) {#multiply}

```java
public static Matrix3x2 multiply(Matrix3x2 left, Matrix3x2 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Matrix3x2 |  |
| right | Matrix3x2 |  |

**Returns:** [Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)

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

* namespace [com.aspose.cad.math](../../com.aspose.cad.math/)
* assembly [Aspose.CAD](../../)

