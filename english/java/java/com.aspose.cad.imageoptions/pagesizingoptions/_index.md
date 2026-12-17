---
title: "PageSizingOptions Class"
linktitle: "PageSizingOptions"
articleTitle: "PageSizingOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.PageSizingOptions class."
type: docs
weight: 340
url: "/java/com.aspose.cad.imageoptions/pagesizingoptions/"
keywords: "PageSizingOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PageSizingOptions class



```java
public class PageSizingOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [PageSizingOptions](#constructor)() | Initializes a new instance of the PageSizingOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDepth](#getdepth)() | Depth of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly. |
| [getHeight](#getheight)() | Height of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly. |
| [getLayoutName](#getlayoutname)() | Name of the page that these options should be applied for. If NULL, then first PageSizingOptions in list will be applied to any pages that should be exported but do not have PageSizingOptions with corresponding name |
| [getLegacySizingMode](#getlegacysizingmode)() | If true, Aspose.CAD would use legacy sizing mode for output format. |
| [getMargins](#getmargins)() | Size of margins for current page. If output page size is provided explicitly via Width\Height\Depth, margins are subtracted from the size. If output page size is calculated from source size, margins are added. |
| [getMarginsUnitType](#getmarginsunittype)() | Unit type for margins. If not set, will default to output format's units. |
| [getOverrideOutputUnitType](#getoverrideoutputunittype)() | Overrides output format measurement units. For example, PDF's units are points which are 1/72 of an inch. The 1x1 inch source would be output as 72x72 to PDF. If OverrideOutputUnitType would be set to Inch, output would be 1x1. |
| [getOverrideSourceUnitType](#getoverridesourceunittype)() | Overrides source page measurement units. If source is 1x1 inch, and this option is set to Meters, source is assumed to be 1x1 meter. |
| [getSourceScaling](#getsourcescaling)() | How much source size should be scaled up disregarding units. If source is 1x1 inch, and SourceScaling = 10, source is interpreted as 10x10 inch. |
| [getWidth](#getwidth)() | Width of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly. |
| [getZoom](#getzoom)() | This is a scaling factor to make drawing a bit smaller to fit vertical and horizontal lines into canvas. Default value is 1 - (0.0026 * 2) because during ZOOM EXTENTS command in Autocad it leaves about 0.26% from each side as a gap. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setDepth](#setdepth)(Double) | Depth of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly. |
| [setHeight](#setheight)(Double) | Height of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly. |
| [setLayoutName](#setlayoutname)(String) | Name of the page that these options should be applied for. If NULL, then first PageSizingOptions in list will be applied to any pages that should be exported but do not have PageSizingOptions with corresponding name |
| [setLegacySizingMode](#setlegacysizingmode)(boolean) | If true, Aspose.CAD would use legacy sizing mode for output format. |
| [setMargins](#setmargins)(Margins) | Size of margins for current page. If output page size is provided explicitly via Width\Height\Depth, margins are subtracted from the size. If output page size is calculated from source size, margins are added. |
| [setMarginsUnitType](#setmarginsunittype)(UnitType) | Unit type for margins. If not set, will default to output format's units. |
| [setOverrideOutputUnitType](#setoverrideoutputunittype)(UnitType) | Overrides output format measurement units. For example, PDF's units are points which are 1/72 of an inch. The 1x1 inch source would be output as 72x72 to PDF. If OverrideOutputUnitType would be set to Inch, output would be 1x1. |
| [setOverrideSourceUnitType](#setoverridesourceunittype)(UnitType) | Overrides source page measurement units. If source is 1x1 inch, and this option is set to Meters, source is assumed to be 1x1 meter. |
| [setSourceScaling](#setsourcescaling)(double) | How much source size should be scaled up disregarding units. If source is 1x1 inch, and SourceScaling = 10, source is interpreted as 10x10 inch. |
| [setWidth](#setwidth)(Double) | Width of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly. |
| [setZoom](#setzoom)(double) | This is a scaling factor to make drawing a bit smaller to fit vertical and horizontal lines into canvas. Default value is 1 - (0.0026 * 2) because during ZOOM EXTENTS command in Autocad it leaves about 0.26% from each side as a gap. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### PageSizingOptions() {#constructor}

Initializes a new instance of the PageSizingOptions class.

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

### getDepth() {#getdepth}

Depth of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly.

```java
public final Double getDepth()
```

**Returns:** depth of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly.

### getHeight() {#getheight}

Height of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly.

```java
public final Double getHeight()
```

**Returns:** height of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly.

### getLayoutName() {#getlayoutname}

Name of the page that these options should be applied for. If NULL, then first PageSizingOptions in list will be applied to any pages that should be exported but do not have PageSizingOptions with corresponding name

```java
public final String getLayoutName()
```

**Returns:** name of the page that these options should be applied for. If NULL, then first PageSizingOptions in list will be applied to any pages that should be exported but do not have PageSizingOptions with corresponding name.

### getLegacySizingMode() {#getlegacysizingmode}

If true, Aspose.CAD would use legacy sizing mode for output format.

```java
public final boolean getLegacySizingMode()
```

**Returns:** if true, Aspose.CAD would use legacy sizing mode for output format.

### getMargins() {#getmargins}

Size of margins for current page. If output page size is provided explicitly via Width\Height\Depth, margins are subtracted from the size. If output page size is calculated from source size, margins are added.

```java
public final Margins getMargins()
```

**Returns:** size of margins for current page. If output page size is provided explicitly via Width\Height\Depth, margins are subtracted from the size. If output page size is calculated from source size, margins are added.

### getMarginsUnitType() {#getmarginsunittype}

Unit type for margins. If not set, will default to output format's units.

```java
public final UnitType getMarginsUnitType()
```

**Returns:** unit type for margins. If not set, will default to output format's units.

### getOverrideOutputUnitType() {#getoverrideoutputunittype}

Overrides output format measurement units. For example, PDF's units are points which are 1/72 of an inch. The 1x1 inch source would be output as 72x72 to PDF. If OverrideOutputUnitType would be set to Inch, output would be 1x1.

```java
public final UnitType getOverrideOutputUnitType()
```

**Returns:** overrides output format measurement units. For example, PDF's units are points which are 1/72 of an inch. The 1x1 inch source would be output as 72x72 to PDF. If OverrideOutputUnitType would be set to Inch, output would be 1x1.

### getOverrideSourceUnitType() {#getoverridesourceunittype}

Overrides source page measurement units. If source is 1x1 inch, and this option is set to Meters, source is assumed to be 1x1 meter.

```java
public final UnitType getOverrideSourceUnitType()
```

**Returns:** overrides source page measurement units. If source is 1x1 inch, and this option is set to Meters, source is assumed to be 1x1 meter.

### getSourceScaling() {#getsourcescaling}

How much source size should be scaled up disregarding units. If source is 1x1 inch, and SourceScaling = 10, source is interpreted as 10x10 inch.

```java
public final double getSourceScaling()
```

**Returns:** how much source size should be scaled up disregarding units. If source is 1x1 inch, and SourceScaling = 10, source is interpreted as 10x10 inch.

### getWidth() {#getwidth}

Width of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly.

```java
public final Double getWidth()
```

**Returns:** width of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly.

### getZoom() {#getzoom}

This is a scaling factor to make drawing a bit smaller to fit vertical and horizontal lines into canvas.
Default value is 1 - (0.0026 * 2) because during ZOOM EXTENTS command in Autocad it leaves about 0.26% from each side as a gap.

```java
public final double getZoom()
```

**Returns:** this is a scaling factor to make drawing a bit smaller to fit vertical and horizontal lines into canvas. Default value is 1 - (0.0026 * 2) because during ZOOM EXTENTS command in Autocad it leaves about 0.26% from each side as a gap.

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

### setDepth(Double) {#setdepth}

Depth of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly.

```java
public final void setDepth(Double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Double | The value to set. |

### setHeight(Double) {#setheight}

Height of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly.

```java
public final void setHeight(Double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Double | The value to set. |

### setLayoutName(String) {#setlayoutname}

Name of the page that these options should be applied for. If NULL, then first PageSizingOptions in list will be applied to any pages that should be exported but do not have PageSizingOptions with corresponding name

```java
public final void setLayoutName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setLegacySizingMode(boolean) {#setlegacysizingmode}

If true, Aspose.CAD would use legacy sizing mode for output format.

```java
public final void setLegacySizingMode(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setMargins(Margins) {#setmargins}

Size of margins for current page. If output page size is provided explicitly via Width\Height\Depth, margins are subtracted from the size. If output page size is calculated from source size, margins are added.

```java
public final void setMargins(Margins value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Margins | The value to set. |

### setMarginsUnitType(UnitType) {#setmarginsunittype}

Unit type for margins. If not set, will default to output format's units.

```java
public final void setMarginsUnitType(UnitType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | UnitType | The value to set. |

### setOverrideOutputUnitType(UnitType) {#setoverrideoutputunittype}

Overrides output format measurement units. For example, PDF's units are points which are 1/72 of an inch. The 1x1 inch source would be output as 72x72 to PDF. If OverrideOutputUnitType would be set to Inch, output would be 1x1.

```java
public final void setOverrideOutputUnitType(UnitType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | UnitType | The value to set. |

### setOverrideSourceUnitType(UnitType) {#setoverridesourceunittype}

Overrides source page measurement units. If source is 1x1 inch, and this option is set to Meters, source is assumed to be 1x1 meter.

```java
public final void setOverrideSourceUnitType(UnitType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | UnitType | The value to set. |

### setSourceScaling(double) {#setsourcescaling}

How much source size should be scaled up disregarding units. If source is 1x1 inch, and SourceScaling = 10, source is interpreted as 10x10 inch.

```java
public final void setSourceScaling(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setWidth(Double) {#setwidth}

Width of the output page. If it is set, source scaling and unit type overrides are not used as page size is set explicitly.

```java
public final void setWidth(Double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Double | The value to set. |

### setZoom(double) {#setzoom}

This is a scaling factor to make drawing a bit smaller to fit vertical and horizontal lines into canvas. Default value is 1 - (0.0026 * 2) because during ZOOM EXTENTS command in Autocad it leaves about 0.26% from each side as a gap.

```java
public final void setZoom(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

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

* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

