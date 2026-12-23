---
title: "com.aspose.cad.imageoptions"
linktitle: "com.aspose.cad.imageoptions"
articleTitle: "com.aspose.cad.imageoptions"
second_title: "Aspose.CAD for Java API Reference"
description: "The com.aspose.cad.imageoptions namespace provides classes."
type: docs
weight: 10
url: "/java/com.aspose.cad.imageoptions/"
keywords: "com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Overview

The **com.aspose.cad.imageoptions** namespace provides classes.

Part of the [Aspose.CAD for Java](../) API reference.

## Classes

| Class | Description |
| --- | --- |
| [ApsGroupOptions](./apsgroupoptions/) | The CGM options. |
| [BmpOptions](./bmpoptions/) | The bmp file format creation options. |
| [CadRasterizationOptions](./cadrasterizationoptions/) | Controls how CAD entities, layouts, layers, fonts, colors and 3D views are rasterized. Attach an instance to an output option through [`ImageOptionsBase.setVectorRasterizationOptions(VectorRasterizationOptions)`](../com.aspose.cad.imageoptions/imageoptionsbase/#setvectorrasterizationoptions). |
| [CadRenderResult](./cadrenderresult/) | Result passed to [`CadRasterizationOptions.CadRenderHandler`](../com.aspose.cad.imageoptions/cadrasterizationoptions.cadrenderhandler/) after rendering. It reports non-fatal failures for individual entities; an empty failure list indicates that rendering completed successfully. |
| [CgmOptions](./cgmoptions/) | The CGM options. |
| [DicomOptions](./dicomoptions/) | The DICOM file format creation options. |
| [DracoOptions](./dracooptions/) | The Draco options. |
| [DwfOptions](./dwfoptions/) | The DWF options. |
| [DwfxOptions](./dwfxoptions/) | The DWFx options. |
| [DwgOptions](./dwgoptions/) | The DWG file format creation options. |
| [DxfOptions](./dxfoptions/) | Class for DXF format output creation options |
| [EmfOptions](./emfoptions/) | The EMF file format creation options. |
| [FbxOptions](./fbxoptions/) | The Fbx options. |
| [GifOptions](./gifoptions/) | The gif file format creation options. |
| [GlbGltfOptionsBase](./glbgltfoptionsbase/) | The GLTF options. |
| [GlbOptions](./glboptions/) | The GLB options. |
| [GltfOptions](./gltfoptions/) | The GLTF options. |
| [GraphicsOptions](./graphicsoptions/) | Represents graphics options for embedded bitmap. |
| [Html5Options](./html5options/) | HTML5 Canvas image format creation options |
| [IfcOptions](./ifcoptions/) | The STP options. |
| [ImageOptionsBase](./imageoptionsbase/) | The image base options. |
| [Jpeg2000Options](./jpeg2000options/) | The Jpeg2000 file format options. |
| [JpegOptions](./jpegoptions/) | The jpeg file format create options. |
| [Margins](./margins/) | Margins class. |
| [MultiPageMode](./multipagemode/) | Represents multipage mode |
| [MultiPageOptions](./multipageoptions/) | Base class for multiple pages supported formats |
| [ObjOptions](./objoptions/) | The OBJ options. |
| [PageSizingOptions](./pagesizingoptions/) |  |
| [PdfDigitalSignatureDetailsCore](./pdfdigitalsignaturedetailscore/) | Contains details for a PDF digital signature. |
| [PdfDocumentOptions](./pdfdocumentoptions/) | The PDF options. |
| [PdfOptions](./pdfoptions/) | Configures PDF export. |
| [PenOptions](./penoptions/) | Drawing pen options |
| [PngOptions](./pngoptions/) | Configures PNG export, including color model, bit depth, filtering and Deflate compression. |
| [PsdOptions](./psdoptions/) | The psd file format create options. |
| [RasterizationQuality](./rasterizationquality/) | RasterizationQuality class |
| [RdOptimizerSettings](./rdoptimizersettings/) | RD optimizer settings class |
| [RenderResult](./renderresult/) | Describes one error reported while loading or rendering an entity. The diagnostic consists of a human-readable message and a machine-readable [`RenderErrorCode`](../com.aspose.cad.imageoptions/rendererrorcode/). |
| [StlOptions](./stloptions/) | The STL options. |
| [StpOptions](./stpoptions/) | The STP options. |
| [SvgOptions](./svgoptions/) | The SVG file format creation options. |
| [ThreeDSOptions](./threedsoptions/) | The 3DS options. |
| [TiffOptions](./tiffoptions/) | The tiff file format options. Note that width and height tags will get overwritten on image creation by width and height parameters so there is no need to specify them directly. Note that many options return a default value but that does not mean that this option is set explicitly as a tag value. To verify the tag is present use Tags property or the corresponding IsTagPresent method. |
| [U3dOptions](./u3doptions/) | The U3D options. |
| [VectorRasterizationOptions](./vectorrasterizationoptions/) | The vector rasterization options. |
| [WebPOptions](./webpoptions/) | WEBP image options |
| [WmfOptions](./wmfoptions/) | The wmf file format creation options. |

## Interfaces

| Interface | Description |
| --- | --- |
| [ITextAsLinesOptions](./itextaslinesoptions/) | The TextAsLines options. |
| [ITextAsShapesOptions](./itextasshapesoptions/) | The TextAsShapes options. |

## Enumeration

| Enumeration | Description |
| --- | --- |
| [CadOutputMode](./cadoutputmode/) |  |
| [DxfOutputVersion](./dxfoutputversion/) | Specifies version of DXF file |
| [PdfCompliance](./pdfcompliance/) | Specifies the PDF compliance level to output file. |
| [PdfDigitalSignatureHashAlgorithmCore](./pdfdigitalsignaturehashalgorithmcore/) | Specifies digital hash algorithm used by digital signature. |
| [RasterizationQualityValue](./rasterizationqualityvalue/) | Rasterization Quality |
| [RenderErrorCode](./rendererrorcode/) | Represents possible missing sections in CAD file |
| [RenderMode](./rendermode/) | Sets whether the output result for DXF/DWG should be vectorized or rasterized. |
| [RenderMode3D](./rendermode3d/) |  |
| [UnitType](./unittype/) | Represents unit types. |
| [VisibilityMode](./visibilitymode/) | Defines entity visibility checking - CAD platforms typically allow separate entity visibilities for print and screen display |

