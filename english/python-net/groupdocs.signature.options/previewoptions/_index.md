---
title: PreviewOptions class
second_title: GroupDocs.Signature for Python via .NET API References
description: "Represents document preview options."
type: docs
url: /python-net/groupdocs.signature.options/previewoptions/
is_root: false
weight: 430
---


## PreviewOptions class

Represents document preview options.

The PreviewOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/signature/python-net/groupdocs.signature.options/previewoptions/__init__/#create_page_stream-resolution-page_numbers) |  |
| [__init__](/signature/python-net/groupdocs.signature.options/previewoptions/__init__/#create_page_stream-release_page_stream-resolution-page_numbers) |  |

### Properties
| Property | Description |
| :- | :- |
| [height](/signature/python-net/groupdocs.signature.options/previewoptions/height/) | The preview images height. |
| [hide_signatures](/signature/python-net/groupdocs.signature.options/previewoptions/hide_signatures/) | The flag that determines whether signatures marked with `IsSignature` are hidden from generated page preview images. |
| [page_numbers](/signature/python-net/groupdocs.signature.options/previewoptions/page_numbers/) | The preview images page numbers. |
| [preview_format](/signature/python-net/groupdocs.signature.options/previewoptions/preview_format/) | The preview images format. |
| [resolution](/signature/python-net/groupdocs.signature.options/previewoptions/resolution/) | The resolution of the preview images in DPI (dots per inch). |
| [width](/signature/python-net/groupdocs.signature.options/previewoptions/width/) | The preview images width in pixels. |

### Example

```python
from groupdocs.signature import Signature
from groupdocs.signature.options import PreviewOptions

def create_page_stream(page_data):
    image_name = f"preview_page_{page_data.page_number}.png"
    print(f"Saving page {page_data.page_number} to {image_name}")
    return open(image_name, "wb")

def generate_document_preview():
    with Signature("sample.pdf") as signature:
        preview_options = PreviewOptions(create_page_stream)
        preview_options.preview_format = PreviewOptions.PreviewFormats.PNG
        signature.generate_preview(preview_options)

if __name__ == "__main__":
    generate_document_preview()
```

### Guides
Task guides that use `PreviewOptions`:

* [Generate document pages preview](/signature/python-net/guides/generate-document-pages-preview/)

### See Also
* module [`groupdocs.signature.options`](/signature/python-net/groupdocs.signature.options/)
