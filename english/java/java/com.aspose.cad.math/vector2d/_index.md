---
title: "Vector2D Class"
linktitle: "Vector2D"
articleTitle: "Vector2D"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.math.Vector2D class."
type: docs
weight: 60
url: "/java/com.aspose.cad.math/vector2d/"
keywords: "Vector2D, com.aspose.cad.math, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector2D class



```java
public class Vector2D
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector2D](#constructor)() | Initializes a new instance of the Vector2D class. |
| [Vector2D](#constructor_1)(double, double) | Initializes a new instance of the Vector2D class. |
| [Vector2D](#constructor_2)(Vector2D) | Initializes a new instance of the Vector2D class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(Vector2D) |  |
| [add](#add_1)(double, double) |  |
| static [add](#add_2)(Vector2D, Vector2D) |  |
| [clone](#clone)() |  |
| [cross](#cross)(Vector2D) |  |
| [cross](#cross_1)(double, double) |  |
| static [cross](#cross_2)(Vector2D, Vector2D) |  |
| [distance](#distance)(double, double) |  |
| [distance](#distance_1)(Vector2D) |  |
| [distanceSq](#distancesq)(double, double) |  |
| [distanceSq](#distancesq_1)(Vector2D) |  |
| [divide](#divide)(double) |  |
| [dot](#dot)(Vector2D) |  |
| [dot](#dot_1)(double, double) |  |
| static [dot](#dot_2)(Vector2D, Vector2D) |  |
| [equals](#equals)(Object) |  |
| [getAdded](#getadded)(Vector2D) |  |
| [getAngle](#getangle)() |  |
| [getClass](#getclass)() |  |
| [getComponents](#getcomponents)() |  |
| [getDivided](#getdivided)(double) |  |
| [getLength](#getlength)() |  |
| [getLengthSq](#getlengthsq)() |  |
| [getMultiplied](#getmultiplied)(double) |  |
| [getNormalized](#getnormalized)() |  |
| [getPerp](#getperp)() |  |
| [getProjectedVector](#getprojectedvector)(Vector2D) |  |
| [getProjectedVector](#getprojectedvector_1)(double, double) |  |
| static [getProjectedVector](#getprojectedvector_2)(Vector2D, Vector2D) |  |
| [getReversed](#getreversed)() |  |
| [getRotatedBy](#getrotatedby)(double) |  |
| [getRotatedTo](#getrotatedto)(double) |  |
| [getSubtracted](#getsubtracted)(Vector2D) |  |
| [hashCode](#hashcode)() |  |
| [multiply](#multiply)(double) |  |
| [normalize](#normalize)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [project](#project)(Vector2D) |  |
| [project](#project_1)(double, double) |  |
| static [project](#project_2)(Vector2D, Vector2D) |  |
| [reverse](#reverse)() |  |
| [rotateBy](#rotateby)(double) |  |
| [rotateTo](#rotateto)(double) |  |
| [set](#set)(double, double) |  |
| [set](#set_1)(Vector2D) |  |
| [setZero](#setzero)() |  |
| [subtract](#subtract)(Vector2D) |  |
| [subtract](#subtract_1)(double, double) |  |
| static [subtract](#subtract_2)(Vector2D, Vector2D) |  |
| static [toCartesian](#tocartesian)(double, double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| x |  |
| y |  |

### Vector2D() {#constructor}

Initializes a new instance of the Vector2D class.

### Vector2D(double, double) {#constructor_1}

Initializes a new instance of the Vector2D class.

| Parameter | Type | Description |
| --- | --- | --- |
| x | double |  |
| y | double |  |

### Vector2D(Vector2D) {#constructor_2}

Initializes a new instance of the Vector2D class.

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

### add(Vector2D) {#add}

```java
public void add(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

### add(double, double) {#add_1}

```java
public void add(double vx, double vy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vx | double |  |
| vy | double |  |

### add(Vector2D, Vector2D) {#add_2}

```java
public static Vector2D add(Vector2D v1, Vector2D v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2D |  |
| v2 | Vector2D |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### clone() {#clone}

```java
public Vector2D clone()
```

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### cross(Vector2D) {#cross}

```java
public double cross(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

**Returns:** double

### cross(double, double) {#cross_1}

```java
public double cross(double vx, double vy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vx | double |  |
| vy | double |  |

**Returns:** double

### cross(Vector2D, Vector2D) {#cross_2}

```java
public static double cross(Vector2D v1, Vector2D v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2D |  |
| v2 | Vector2D |  |

**Returns:** double

### distance(double, double) {#distance}

```java
public double distance(double vx, double vy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vx | double |  |
| vy | double |  |

**Returns:** double

### distance(Vector2D) {#distance_1}

```java
public double distance(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

**Returns:** double

### distanceSq(double, double) {#distancesq}

```java
public double distanceSq(double vx, double vy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vx | double |  |
| vy | double |  |

**Returns:** double

### distanceSq(Vector2D) {#distancesq_1}

```java
public double distanceSq(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

**Returns:** double

### divide(double) {#divide}

```java
public void divide(double scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | double |  |

### dot(Vector2D) {#dot}

```java
public double dot(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

**Returns:** double

### dot(double, double) {#dot_1}

```java
public double dot(double vx, double vy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vx | double |  |
| vy | double |  |

**Returns:** double

### dot(Vector2D, Vector2D) {#dot_2}

```java
public static double dot(Vector2D v1, Vector2D v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2D |  |
| v2 | Vector2D |  |

**Returns:** double

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### getAdded(Vector2D) {#getadded}

```java
public Vector2D getAdded(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getAngle() {#getangle}

```java
public double getAngle()
```

**Returns:** double

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getComponents() {#getcomponents}

```java
public double[] getComponents()
```

**Returns:** double[]

### getDivided(double) {#getdivided}

```java
public Vector2D getDivided(double scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | double |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getLength() {#getlength}

```java
public double getLength()
```

**Returns:** double

### getLengthSq() {#getlengthsq}

```java
public double getLengthSq()
```

**Returns:** double

### getMultiplied(double) {#getmultiplied}

```java
public Vector2D getMultiplied(double scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | double |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getNormalized() {#getnormalized}

```java
public Vector2D getNormalized()
```

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getPerp() {#getperp}

```java
public Vector2D getPerp()
```

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getProjectedVector(Vector2D) {#getprojectedvector}

```java
public Vector2D getProjectedVector(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getProjectedVector(double, double) {#getprojectedvector_1}

```java
public Vector2D getProjectedVector(double vx, double vy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vx | double |  |
| vy | double |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getProjectedVector(Vector2D, Vector2D) {#getprojectedvector_2}

```java
public static Vector2D getProjectedVector(Vector2D v1, Vector2D v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2D |  |
| v2 | Vector2D |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getReversed() {#getreversed}

```java
public Vector2D getReversed()
```

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getRotatedBy(double) {#getrotatedby}

```java
public Vector2D getRotatedBy(double angle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | double |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getRotatedTo(double) {#getrotatedto}

```java
public Vector2D getRotatedTo(double angle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | double |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### getSubtracted(Vector2D) {#getsubtracted}

```java
public Vector2D getSubtracted(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### multiply(double) {#multiply}

```java
public void multiply(double scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | double |  |

### normalize() {#normalize}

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

### project(Vector2D) {#project}

```java
public double project(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

**Returns:** double

### project(double, double) {#project_1}

```java
public double project(double vx, double vy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vx | double |  |
| vy | double |  |

**Returns:** double

### project(Vector2D, Vector2D) {#project_2}

```java
public static double project(Vector2D v1, Vector2D v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2D |  |
| v2 | Vector2D |  |

**Returns:** double

### reverse() {#reverse}

```java
public void reverse()
```

### rotateBy(double) {#rotateby}

```java
public void rotateBy(double angle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | double |  |

### rotateTo(double) {#rotateto}

```java
public void rotateTo(double angle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | double |  |

### set(double, double) {#set}

```java
public void set(double x, double y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | double |  |
| y | double |  |

### set(Vector2D) {#set_1}

```java
public void set(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

### setZero() {#setzero}

```java
public void setZero()
```

### subtract(Vector2D) {#subtract}

```java
public void subtract(Vector2D v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | Vector2D |  |

### subtract(double, double) {#subtract_1}

```java
public void subtract(double vx, double vy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vx | double |  |
| vy | double |  |

### subtract(Vector2D, Vector2D) {#subtract_2}

```java
public static Vector2D subtract(Vector2D v1, Vector2D v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2D |  |
| v2 | Vector2D |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

### toCartesian(double, double) {#tocartesian}

```java
public static Vector2D toCartesian(double magnitude, double angle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| magnitude | double |  |
| angle | double |  |

**Returns:** [Vector2D](../../../com.aspose.cad.math/vector2d/)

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

