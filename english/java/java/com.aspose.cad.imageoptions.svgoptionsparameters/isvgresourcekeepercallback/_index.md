---
title: "ISvgResourceKeeperCallback Interface"
linktitle: "ISvgResourceKeeperCallback"
articleTitle: "ISvgResourceKeeperCallback"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.svgoptionsparameters.ISvgResourceKeeperCallback interface. Receives resources produced while a drawing is exported to SVG. Implem..."
type: docs
weight: 50
url: "/java/com.aspose.cad.imageoptions.svgoptionsparameters/isvgresourcekeepercallback/"
product_version: "26.10"
---
## ISvgResourceKeeperCallback interface

Receives resources produced while a drawing is exported to SVG.
Implement this interface when the application needs to choose between
embedded and external images or fonts, redirect resource bytes to its own
storage, or select the URI written into the generated SVG.

Array parameters model mutable reference values from the native API. In
particular, `useEmbeddedImage[0]` must be assigned by
[`ISvgResourceKeeperCallback.onImageResourceReady(byte[], SvgImageType, String, boolean[])`](./onimageresourceready/).

```java
public interface ISvgResourceKeeperCallback
```

## Methods

| Name | Description |
| --- | --- |
| onFontResourceReady(FontStoringArgs) | Handles a font used by the SVG document. Configure the supplied arguments with a [`FontStoreType`](../fontstoretype/) and, for stream storage, a destination stream and URI. |
| onImageResourceReady(byte[], SvgImageType, String, boolean[]) | Handles a raster image referenced by the SVG document. Set `useEmbeddedImage[0]` to `true` to place the supplied bytes directly in the SVG. Set it to `false` after writing the bytes to external storage and return the relative URI that the SVG should use for that resource. |
| onSvgDocumentReady(byte[], String) | Handles the completed SVG document. The callback may persist `htmlData` in application-controlled storage and return the corresponding document name or URI. |

### See Also

* namespace [com.aspose.cad.imageoptions.svgoptionsparameters](../../com.aspose.cad.imageoptions.svgoptionsparameters/)
* assembly [Aspose.CAD](../../)

