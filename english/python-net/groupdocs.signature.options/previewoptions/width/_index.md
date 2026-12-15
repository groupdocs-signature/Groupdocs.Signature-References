---
title: width property
second_title: GroupDocs.Signature for Python via .NET API References
description: "The preview images width in pixels."
type: docs
url: /python-net/groupdocs.signature.options/previewoptions/width/
is_root: false
weight: 2060
---


## width property

The preview images width in pixels.

The width of each preview image in pixels. When only [`PreviewOptions.width`](/signature/python-net/groupdocs.signature.options/previewoptions/width/) or [`PreviewOptions.height`](/signature/python-net/groupdocs.signature.options/previewoptions/height/) is set, the other one follows the proportions of the page. When neither is set (0, the default), the size follows the page size and [`PreviewOptions.resolution`](/signature/python-net/groupdocs.signature.options/previewoptions/resolution/).

### Definition:
```python
@property
def width(self):
    ...
@width.setter
def width(self, value):
    ...
```

### See Also
* class [`PreviewOptions`](/signature/python-net/groupdocs.signature.options/previewoptions/)
