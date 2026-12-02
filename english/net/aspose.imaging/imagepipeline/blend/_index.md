---
title: ImagePipeline.Blend
second_title: Aspose.Imaging for .NET API Reference
description: ImagePipeline method. Adds a deferred normal blend operation. The overlay image is blended over the target image at the specified origin. The result is written into the target image
type: docs
weight: 60
url: /net/aspose.imaging/imagepipeline/blend/
---
## Blend(RasterImage, RasterImage, Point, byte) {#blend_3}

Adds a deferred normal blend operation. The overlay image is blended over the target image at the specified origin. The result is written into the target image.

```csharp
public ImagePipeline Blend(RasterImage target, RasterImage overlay, Point origin, 
    byte overlayAlpha = 255)
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | RasterImage | The target image to modify. |
| overlay | RasterImage | The overlay image to blend over the target image. |
| origin | Point | The target image point where the overlay image will be placed. |
| overlayAlpha | Byte | The overlay alpha value. |

### Return Value

This pipeline instance.

### See Also

* class [RasterImage](../../rasterimage/)
* struct [Point](../../point/)
* class [ImagePipeline](../)
* namespace [Aspose.Imaging](../../imagepipeline/)
* assembly [Aspose.Imaging](../../../)

---

## Blend(RasterImage, RasterImage, BlendingMode, byte) {#blend_2}

Adds a deferred blend operation. The overlay image is blended over the target image at point (0, 0). The result is written into the target image.

```csharp
public ImagePipeline Blend(RasterImage target, RasterImage overlay, BlendingMode mode, 
    byte overlayAlpha = 255)
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | RasterImage | The target image to modify. |
| overlay | RasterImage | The overlay image to blend over the target image. |
| mode | BlendingMode | The blend mode. |
| overlayAlpha | Byte | The overlay alpha value. |

### Return Value

This pipeline instance.

### See Also

* class [RasterImage](../../rasterimage/)
* enum [BlendingMode](../../../aspose.imaging.imagefilters.filteroptions/blendingmode/)
* class [ImagePipeline](../)
* namespace [Aspose.Imaging](../../imagepipeline/)
* assembly [Aspose.Imaging](../../../)

---

## Blend(RasterImage, RasterImage, BlendingMode, Point, byte) {#blend_1}

Adds a deferred blend operation. The whole overlay image is blended over the target image at the specified origin. The result is written into the target image.

```csharp
public ImagePipeline Blend(RasterImage target, RasterImage overlay, BlendingMode mode, 
    Point origin, byte overlayAlpha = 255)
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | RasterImage | The target image to modify. |
| overlay | RasterImage | The overlay image to blend over the target image. |
| mode | BlendingMode | The blend mode. |
| origin | Point | The target image point where the overlay image will be placed. |
| overlayAlpha | Byte | The overlay alpha value. |

### Return Value

This pipeline instance.

### See Also

* class [RasterImage](../../rasterimage/)
* enum [BlendingMode](../../../aspose.imaging.imagefilters.filteroptions/blendingmode/)
* struct [Point](../../point/)
* class [ImagePipeline](../)
* namespace [Aspose.Imaging](../../imagepipeline/)
* assembly [Aspose.Imaging](../../../)

---

## Blend(RasterImage, RasterImage, BlendingMode, Point, Rectangle, byte) {#blend}

Adds a deferred blend operation. The specified overlay area is blended over the target image at the specified origin. The result is written into the target image.

```csharp
public ImagePipeline Blend(RasterImage target, RasterImage overlay, BlendingMode mode, 
    Point origin, Rectangle overlayArea, byte overlayAlpha = 255)
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | RasterImage | The target image to modify. |
| overlay | RasterImage | The overlay image to blend over the target image. |
| mode | BlendingMode | The blend mode. |
| origin | Point | The target image point where the overlay area will be placed. |
| overlayArea | Rectangle | The overlay image area to use. |
| overlayAlpha | Byte | The overlay alpha value. |

### Return Value

This pipeline instance.

### See Also

* class [RasterImage](../../rasterimage/)
* enum [BlendingMode](../../../aspose.imaging.imagefilters.filteroptions/blendingmode/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* class [ImagePipeline](../)
* namespace [Aspose.Imaging](../../imagepipeline/)
* assembly [Aspose.Imaging](../../../)


