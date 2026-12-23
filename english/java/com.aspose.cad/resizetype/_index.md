---
title: "ResizeType Enum"
linktitle: "ResizeType"
articleTitle: "ResizeType"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.ResizeType enum. Specifies the resize type."
type: docs
weight: 810
url: "/java/com.aspose.cad/resizetype/"
product_version: "26.10"
---
## ResizeType enumeration

Specifies the resize type.

```java
public enum ResizeType extends Enum<ResizeType>
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None |  | The pixels are not preserved during resize operation. |
| LeftTopToLeftTop |  | Left top point of the new image will coincide with the left top point of the original image. Crop will occur if required. |
| RightTopToRightTop |  | Right top point of the new image will coincide with the right top point of the original image. Crop will occur if required. |
| RightBottomToRightBottom |  | Right bottom point of the new image will coincide with the right bottom point of the original image. Crop will occur if required. |
| LeftBottomToLeftBottom |  | Left bottom point of the new image will coincide with the left bottom point of the original image. Crop will occur if required. |
| CenterToCenter |  | Center of the new image will coincide with the center of the original image. Crop will occur if required. |
| LanczosResample |  | Resample using lanczos algorithm with a=3. |
| NearestNeighbourResample |  | Resample using nearest neighbour algorithm. |
| AdaptiveResample |  | Resample using adaptive algorithm based on weighted and blended rational function and lanczos3 interpolation algorithms. |
| BilinearResample |  | Resample using bilinear interpolation. Image pre-filtering is allowed to remove the noice before resample, when needed |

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
public static ResizeType valueOf(String name)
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
public static ResizeType[] values()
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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

