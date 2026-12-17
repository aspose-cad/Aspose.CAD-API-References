---
title: "Quaternion Class"
linktitle: "Quaternion"
articleTitle: "Quaternion"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.math.Quaternion class."
type: docs
weight: 40
url: "/java/com.aspose.cad.math/quaternion/"
keywords: "Quaternion, com.aspose.cad.math, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Quaternion class



```java
public class Quaternion
```

## Constructors

| Name | Description |
| --- | --- |
| [Quaternion](#constructor)() | Initializes a new instance of the Quaternion class. |
| [Quaternion](#constructor_1)(float, float, float, float) | Initializes a new instance of the Quaternion class. |
| [Quaternion](#constructor_2)(Vector4) | Initializes a new instance of the Quaternion class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Quaternion) |  |
| [clone](#clone)() |  |
| static [concatenate](#concatenate)(Quaternion, Quaternion) |  |
| static [createFromAxisAngle](#createfromaxisangle)(Vector3, float) |  |
| static [createFromRotationMatrix](#createfromrotationmatrix)(Matrix4x4) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getHashCode](#gethashcode)() |  |
| static [getI](#geti)() | i |
| static [getIdentity](#getidentity)() | Identity quaternion. |
| static [getJ](#getj)() | j |
| static [getK](#getk)() | k |
| static [getZero](#getzero)() | Zero quaternion. |
| [hashCode](#hashcode)() |  |
| static [inverse](#inverse)(Quaternion) |  |
| [length](#length)() |  |
| [multiply](#multiply)(float) |  |
| [multiply](#multiply_1)(Quaternion) |  |
| static [normalize](#normalize)(Quaternion) |  |
| [normalize](#normalize_1)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [plus](#plus)(Quaternion) |  |
| static [slerp](#slerp)(Quaternion, Quaternion, float) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| W |  |
| X |  |
| Y |  |
| Z |  |

### Quaternion() {#constructor}

Initializes a new instance of the Quaternion class.

### Quaternion(float, float, float, float) {#constructor_1}

Initializes a new instance of the Quaternion class.

| Parameter | Type | Description |
| --- | --- | --- |
| w | float |  |
| x | float |  |
| y | float |  |
| z | float |  |

### Quaternion(Vector4) {#constructor_2}

Initializes a new instance of the Quaternion class.

| Parameter | Type | Description |
| --- | --- | --- |
| vector | Vector4 |  |

### Clone() {#clone}

```java
public Quaternion Clone()
```

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### CloneTo(Quaternion) {#cloneto}

```java
public void CloneTo(Quaternion target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | Quaternion |  |

### clone() {#clone}

```java
public Quaternion clone()
```

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### concatenate(Quaternion, Quaternion) {#concatenate}

```java
public static Quaternion concatenate(Quaternion value1, Quaternion value2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value1 | Quaternion |  |
| value2 | Quaternion |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### createFromAxisAngle(Vector3, float) {#createfromaxisangle}

```java
public static Quaternion createFromAxisAngle(Vector3 axis, float angle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| axis | Vector3 |  |
| angle | float |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### createFromRotationMatrix(Matrix4x4) {#createfromrotationmatrix}

```java
public static Quaternion createFromRotationMatrix(Matrix4x4 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix4x4 |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### equals(Object) {#equals}

```java
public boolean equals(Object other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getHashCode() {#gethashcode}

```java
public int getHashCode()
```

**Returns:** int

### getI() {#geti}

i

```java
public static Quaternion getI()
```

**Returns:** i.

### getIdentity() {#getidentity}

Identity quaternion.

```java
public static Quaternion getIdentity()
```

**Returns:** identity quaternion.

### getJ() {#getj}

j

```java
public static Quaternion getJ()
```

**Returns:** j.

### getK() {#getk}

k

```java
public static Quaternion getK()
```

**Returns:** k.

### getZero() {#getzero}

Zero quaternion.

```java
public static Quaternion getZero()
```

**Returns:** zero quaternion.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### inverse(Quaternion) {#inverse}

```java
public static Quaternion inverse(Quaternion value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Quaternion |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### length() {#length}

```java
public float length()
```

**Returns:** float

### multiply(float) {#multiply}

```java
public Quaternion multiply(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### multiply(Quaternion) {#multiply_1}

```java
public Quaternion multiply(Quaternion q)
```

| Parameter | Type | Description |
| --- | --- | --- |
| q | Quaternion |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### normalize(Quaternion) {#normalize}

```java
public static Quaternion normalize(Quaternion value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Quaternion |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### normalize() {#normalize_1}

```java
public void normalize()
```

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### plus(Quaternion) {#plus}

```java
public Quaternion plus(Quaternion value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Quaternion |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### slerp(Quaternion, Quaternion, float) {#slerp}

```java
public static Quaternion slerp(Quaternion left, Quaternion right, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Quaternion |  |
| right | Quaternion |  |
| amount | float |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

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

