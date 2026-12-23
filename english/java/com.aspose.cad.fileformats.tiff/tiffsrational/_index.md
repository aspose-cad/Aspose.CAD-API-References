---
title: "TiffSRational Class"
linktitle: "TiffSRational"
articleTitle: "TiffSRational"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.tiff.TiffSRational class. The tiff rational type."
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.tiff/tiffsrational/"
keywords: "TiffSRational, com.aspose.cad.fileformats.tiff, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffSRational class

The tiff rational type.

```java
public class TiffSRational
```

## Constructors

| Name | Description |
| --- | --- |
| [TiffSRational](#constructor)() | Initializes a new instance of the `TiffSRational` class. |
| [TiffSRational](#constructor_1)(int) | Initializes a new instance of the `TiffRational` class. |
| [TiffSRational](#constructor_2)(int, int) | Initializes a new instance of the `TiffSRational` class. |

## Methods

| Name | Description |
| --- | --- |
| static [approximateFraction](#approximatefraction)(double, double) | Approximates the provided value to a fraction. |
| static [approximateFraction](#approximatefraction_1)(double) | Approximates the provided value to a fraction. |
| static [approximateFraction](#approximatefraction_2)(float, double) | Approximates the provided value to a fraction. |
| static [approximateFraction](#approximatefraction_3)(float) | Approximates the provided value to a fraction. |
| [equals](#equals)(Object) | Determines whether the specified `Object` is equal to this instance. |
| [getClass](#getclass)() |  |
| [getDenominator](#getdenominator)() | Returns the denominator. |
| [getNominator](#getnominator)() | Returns the nominator. |
| [getValue](#getvalue)() | Returns the float value. |
| [getValueD](#getvalued)() | Returns the double value. |
| [hashCode](#hashcode)() | Returns a hash code for this instance. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() | Returns a `java.lang.String` that represents this instance. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static EPSILON | The epsilon for fraction calculation |

### TiffSRational() {#constructor}

Initializes a new instance of the `TiffSRational` class.

### TiffSRational(int) {#constructor_1}

Initializes a new instance of the `TiffRational` class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The nominator value. |

### TiffSRational(int, int) {#constructor_2}

Initializes a new instance of the `TiffSRational` class.

| Parameter | Type | Description |
| --- | --- | --- |
| nominator | int | The nominator. |
| denominator | int | The denominator. |

### approximateFraction(double, double) {#approximatefraction}

Approximates the provided value to a fraction.

```java
public static TiffSRational approximateFraction(double value, double epsilon)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value. |
| epsilon | double | The error allowed. |

**Returns:** A rational number having error less than `epsilon`.

### approximateFraction(double) {#approximatefraction_1}

Approximates the provided value to a fraction.

```java
public static TiffSRational approximateFraction(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value. |

**Returns:** A rational number having error less than `Epsilon`.

### approximateFraction(float, double) {#approximatefraction_2}

Approximates the provided value to a fraction.

```java
public static TiffSRational approximateFraction(float value, double epsilon)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The value. |
| epsilon | double | The error allowed. |

**Returns:** A rational number having error less than `epsilon`.

### approximateFraction(float) {#approximatefraction_3}

Approximates the provided value to a fraction.

```java
public static TiffSRational approximateFraction(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The value. |

**Returns:** A rational number having error less than `Epsilon`.

### equals(Object) {#equals}

Determines whether the specified `Object` is equal to this instance.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The `Object` to compare with this instance. |

**Returns:** `true` if the specified `Object` is equal to this instance; otherwise, `false`.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDenominator() {#getdenominator}

Returns the denominator.

The denominator.

```java
public int getDenominator()
```

**Returns:** the denominator.

### getNominator() {#getnominator}

Returns the nominator.

The nominator.

```java
public int getNominator()
```

**Returns:** the nominator.

### getValue() {#getvalue}

Returns the float value.

The float value.

```java
public float getValue()
```

**Returns:** the float value.

### getValueD() {#getvalued}

Returns the double value.

The double value.

```java
public double getValueD()
```

**Returns:** the double value.

### hashCode() {#hashcode}

Returns a hash code for this instance.

```java
public int hashCode()
```

**Returns:** A hash code for this instance, suitable for use in hashing algorithms and data structures like a hash table.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### toString() {#tostring}

Returns a `java.lang.String` that represents this instance.

```java
public String toString()
```

**Returns:** A `java.lang.String` that represents this instance.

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

* namespace [com.aspose.cad.fileformats.tiff](../../com.aspose.cad.fileformats.tiff/)
* assembly [Aspose.CAD](../../)

