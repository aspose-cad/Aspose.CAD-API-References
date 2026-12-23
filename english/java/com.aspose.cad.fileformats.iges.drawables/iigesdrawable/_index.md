---
title: "IIgesDrawable Interface"
linktitle: "IIgesDrawable"
articleTitle: "IIgesDrawable"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.iges.drawables.IIgesDrawable interface. Parent Interface for Simple geometric representation of an entity or its part"
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.iges.drawables/iigesdrawable/"
product_version: "26.10"
---
## IIgesDrawable interface

Parent Interface for Simple geometric representation of an entity or its part

```java
public interface IIgesDrawable
```

## Methods

| Name | Description |
| --- | --- |
| getAllPoints() | Array of all points defining geometry |
| getEntityUID() | Unique identifier (line number) of entity that created this entity |
| getNewPropsDrawable(IDrawableProperties) | Creates a new drawable using geometry of current drawable and provided non-geometric properties |
| getProperties() | Non-geometric properties of geometric representation |
| getTransformedDrawable(Point3D[]) | Creates a new drawable using provided points and non-geometric properties of current drawable |
| setEntityUID(String) | Unique identifier (line number) of entity that created this entity |

### See Also

* namespace [com.aspose.cad.fileformats.iges.drawables](../../com.aspose.cad.fileformats.iges.drawables/)
* assembly [Aspose.CAD](../../)

