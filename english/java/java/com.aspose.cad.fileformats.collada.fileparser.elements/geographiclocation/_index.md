---
title: "GeographicLocation Class"
linktitle: "GeographicLocation"
articleTitle: "GeographicLocation"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.GeographicLocation class. The geographic location. Specifies the location of the asset using the WGS84..."
type: docs
weight: 510
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/geographiclocation/"
keywords: "GeographicLocation, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## GeographicLocation class

The geographic location.
Specifies the location of the asset using the WGS84 coordinate system.

```java
public class GeographicLocation extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [GeographicLocation](#constructor)() | Initializes a new instance of the GeographicLocation class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAltitude](#getaltitude)() | Returns the altitude. Altitude is always given in meters. If the mode is "absolute", then the value is interpreted as meters from mean sea level. If the mode is "relativeToGround" then the value is interpreted as meters above the actual ground elevation at that particular location. |
| [getClass](#getclass)() |  |
| [getLatitude](#getlatitude)() | Returns the latitude. |
| [getLongitude](#getlongitude)() | Returns the longitude. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAltitude](#setaltitude)(Altitude) | Sets the altitude. Altitude is always given in meters. If the mode is "absolute", then the value is interpreted as meters from mean sea level. If the mode is "relativeToGround" then the value is interpreted as meters above the actual ground elevation at that particular location. |
| [setLatitude](#setlatitude)(float) | Sets the latitude. |
| [setLongitude](#setlongitude)(float) | Sets the longitude. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### GeographicLocation() {#constructor}

Initializes a new instance of the GeographicLocation class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAltitude() {#getaltitude}

Returns the altitude. Altitude is always given in meters. If the mode is "absolute", then the value is interpreted as meters from mean sea level. If the mode is "relativeToGround" then the value is interpreted as meters above the actual ground elevation at that particular location.

```java
public final Altitude getAltitude()
```

**Returns:** the altitude. Altitude is always given in meters. If the mode is "absolute", then the value is interpreted as meters from mean sea level. If the mode is "relativeToGround" then the value is interpreted as meters above the actual ground elevation at that particular location.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getLatitude() {#getlatitude}

Returns the latitude.

```java
public final float getLatitude()
```

**Returns:** the latitude.

### getLongitude() {#getlongitude}

Returns the longitude.

```java
public final float getLongitude()
```

**Returns:** the longitude.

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

### setAltitude(Altitude) {#setaltitude}

Sets the altitude. Altitude is always given in meters. If the mode is "absolute", then the value is interpreted as meters from mean sea level. If the mode is "relativeToGround" then the value is interpreted as meters above the actual ground elevation at that particular location.

```java
public final void setAltitude(Altitude value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Altitude | the altitude. Altitude is always given in meters. If the mode is "absolute", then the value is interpreted as meters from mean sea level. If the mode is "relativeToGround" then the value is interpreted as meters above the actual ground elevation at that particular location. |

### setLatitude(float) {#setlatitude}

Sets the latitude.

```java
public final void setLatitude(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the latitude. |

### setLongitude(float) {#setlongitude}

Sets the longitude.

```java
public final void setLongitude(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the longitude. |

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

