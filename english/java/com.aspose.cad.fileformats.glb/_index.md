---
title: "com.aspose.cad.fileformats.glb"
linktitle: "com.aspose.cad.fileformats.glb"
articleTitle: "com.aspose.cad.fileformats.glb"
second_title: "Aspose.CAD for Java API Reference"
description: "The com.aspose.cad.fileformats.glb namespace provides classes."
type: docs
weight: 10
url: "/java/com.aspose.cad.fileformats.glb/"
keywords: "com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Overview

The **com.aspose.cad.fileformats.glb** namespace provides classes.

Part of the [Aspose.CAD for Java](../) API reference.

## Classes

| Class | Description |
| --- | --- |
| [Accessor](./accessor/) |  |
| [Animation](./animation/) | A keyframe animation. |
| [AnimationChannel](./animationchannel/) |  |
| [Asset](./asset/) | Metadata about the glTF asset. |
| [AttributeFormatTuple](./attributeformattuple/) |  |
| [Buffer](./buffer/) | A buffer points to binary geometry, animation, or skins. |
| [BufferView](./bufferview/) | A view into a buffer generally representing a subset of the buffer. |
| [Camera](./camera/) | A camera's projection. A node **MAY** reference a camera to apply a transform to place the camera in the scene. |
| [ExtensionsFactory](./extensionsfactory/) | Global extensions manager. |
| [ExtraProperties](./extraproperties/) | Represents the base class for all glTF 2 Schema objects. |
| [FileReaderCallback](./filereadercallback/) | Callback used for loading associated files of the current model. |
| [GlbData](./glbdata/) | The root object for a glTF asset. |
| [GlbImage](./glbimage/) |  |
| [GltfImage](./gltfimage/) |  |
| [GltfImageBase](./gltfimagebase/) | Represents the base class of a serializable glTF schema2 object. Inherited by [`ExtraProperties`](../com.aspose.cad.fileformats.glb/extraproperties/). |
| [GltfLoadOptions](./gltfloadoptions/) | Represents the loading options for GLTF/GLB image. |
| [ImageDecodeCallback](./imagedecodecallback/) | Intercepts texture loading so a client engine can decode the image. |
| [ImageGlb](./imageglb/) | Image data used to create a texture. Image **MAY** be referenced by an URI (or IRI) or a buffer view index. |
| [JsonFilterCallback](./jsonfiltercallback/) | Preprocesses or postprocesses JSON text during glTF serialization. |
| [LogicalChildOfRoot](./logicalchildofroot/) | All gltf elements stored in ModelRoot must inherit from this class. |
| [Material](./material/) | The material appearance of a primitive. |
| [MaterialChannel](./materialchannel/) | Represents a material sub-channel, which usually contains a texture.` ` Use `Material.Channels`([`Material.getChannels()`](../com.aspose.cad.fileformats.glb/material/#getchannels)) and [`Material.findChannel(String)`](../com.aspose.cad.fileformats.glb/material/#findchannel) to access it. |
| [Mesh](./mesh/) | A set of primitives to be rendered. Its global transform is defined by a node that references it. |
| [MeshGpuInstancing](./meshgpuinstancing/) | glTF extension defines instance attributes for a node with a mesh. |
| [MeshPrimitive](./meshprimitive/) | Geometry to be rendered with the given material. |
| [MeshPrimitiveDracoMesh](./meshprimitivedracomesh/) | Geometry to be rendered with the given material. |
| [Node](./node/) | A node in the node hierarchy. When the node contains `skin`, all `mesh.primitives` **MUST** contain `JOINTS_0` and `WEIGHTS_0` attributes. A node **MAY** have either a `matrix` or any combination of `translation`/`rotation`/`scale` (TRS) properties. TRS properties are converted to matrices and postmultiplied in the `T * R * S` order to compose the transformation matrix; first the scale is applied to the vertices, then the rotation, and then the translation. If none are provided, the transform is the identity. When a node is targeted for animation (referenced by an animation.channel.target), `matrix` **MUST NOT** be present. |
| [NodeCurveSamplers](./nodecurvesamplers/) | Represents an proxy to acccess the animation curves of a [`Node`](../com.aspose.cad.fileformats.glb/node/). Use [`Node.getCurveSamplers(Animation)`](../com.aspose.cad.fileformats.glb/node/#getcurvesamplers) for access. |
| [PunctualLight](./punctuallight/) | A directional, point, or spot light. |
| [ReadSettings](./readsettings/) | Read settings and base class of `ReadContext` |
| [Scene](./scene/) | The root nodes of a scene. |
| [Skin](./skin/) | Joints and matrices defining a skin. |
| [Texture](./texture/) | A texture and its sampler. |
| [TextureSampler](./texturesampler/) | Texture sampler properties for filtering and wrapping modes. |
| [TextureTransform](./texturetransform/) | glTF extension that enables shifting and scaling UV coordinates on a per-texture basis |
| [UriResolver](./uriresolver/) | Resolves a relative glTF resource URI. |
| [ValueLocationTuple](./valuelocationtuple/) |  |
| [VertexBuilderTuple](./vertexbuildertuple/) |  |
| [VertexColor2Texture2Tuple](./vertexcolor2texture2tuple/) |  |
| [VertexColor2TextureTuple](./vertexcolor2texturetuple/) |  |
| [VertexColorTexture2Tuple](./vertexcolortexture2tuple/) |  |
| [VertexColorTextureTuple](./vertexcolortexturetuple/) |  |
| [VertexGeometryTuple](./vertexgeometrytuple/) |  |
| [VertexTextureTuple](./vertextexturetuple/) |  |
| [WriteSettings](./writesettings/) | Write settings and base class of `WriteContext` |

## Interfaces

| Interface | Description |
| --- | --- |
| [ICamera](./icamera/) | Common interface for `CameraOrthographic` and `CameraPerspective`. |
| [IMaterialParameter](./imaterialparameter/) |  |
| [IVisualNodeContainer](./ivisualnodecontainer/) | Represents an abstract interface for a visual hierarchy. Implemented by [`Node`](../com.aspose.cad.fileformats.glb/node/) and [`Scene`](../com.aspose.cad.fileformats.glb/scene/). |

## Enumeration

| Enumeration | Description |
| --- | --- |
| [AgiArticulationTransformType](./agiarticulationtransformtype/) | The type of motion applied by this articulation stage. |
| [AlphaMode](./alphamode/) | The alpha rendering mode of the material. |
| [AnimationInterpolationMode](./animationinterpolationmode/) | Interpolation algorithm. |
| [BufferMode](./buffermode/) | The hint representing the intended GPU buffer type to use with this buffer view. |
| [CameraType](./cameratype/) | Specifies if the camera uses a perspective or orthographic projection. |
| [DimensionType](./dimensiontype/) | Specifies if the accessor's elements are scalars, vectors, or matrices. |
| [EncodingType](./encodingtype/) | The datatype of the accessor's components. |
| [IndexEncodingType](./indexencodingtype/) | The indices data type. |
| [PrimitiveType](./primitivetype/) | The topology type of primitives to render. |
| [PropertyPath](./propertypath/) | The name of the node's TRS property to animate, or the [`PropertyPath.weights`](../com.aspose.cad.fileformats.glb/propertypath/) of the Morph Targets it instantiates. For the [`PropertyPath.translation`](../com.aspose.cad.fileformats.glb/propertypath/) property, the values that are provided by the sampler are the translation along the X, Y, and Z axes. For the [`PropertyPath.rotation`](../com.aspose.cad.fileformats.glb/propertypath/) property, the values are a quaternion in the order (x, y, z, w), where w is the scalar. For the [`PropertyPath.scale`](../com.aspose.cad.fileformats.glb/propertypath/) property, the values are the scaling factors along the X, Y, and Z axes. |
| [PunctualLightType](./punctuallighttype/) | Defines all the types of [`PunctualLight`](../com.aspose.cad.fileformats.glb/punctuallight/) types. |
| [ResourceWriteMode](./resourcewritemode/) | Determines how resources are written. |
| [TextureInterpolationFilter](./textureinterpolationfilter/) | Magnification filter. |
| [TextureMipMapFilter](./texturemipmapfilter/) | Minification filter. |
| [TextureWrapMode](./texturewrapmode/) | T (V) wrapping mode. |

