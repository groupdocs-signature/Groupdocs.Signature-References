---
title: PreviewPageData class
second_title: GroupDocs.Signature for Python via .NET API References
description: "The class contains data about a document page to be saved as a preview image."
type: docs
url: /python-net/groupdocs.signature.options/previewpagedata/
is_root: false
weight: 440
---


## PreviewPageData class

The class contains data about a document page to be saved as a preview image.

The PreviewPageData type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/signature/python-net/groupdocs.signature.options/previewpagedata/__init__/) | Initializes a PreviewPageData instance with default parameters. |

### Methods
| Method | Description |
| :- | :- |
| [to_string](/signature/python-net/groupdocs.signature.options/previewpagedata/to_string/) | Textual representation of PreviewPageData instance. |

### Properties
| Property | Description |
| :- | :- |
| [file_name](/signature/python-net/groupdocs.signature.options/previewpagedata/file_name/) | The name of a file which is being processed in order to get page previews. In case of nameless stream processing it equals 'fromstream'. |
| [page_number](/signature/python-net/groupdocs.signature.options/previewpagedata/page_number/) | The document page number of current preview. |
| [preview_format](/signature/python-net/groupdocs.signature.options/previewpagedata/preview_format/) | The selected preview format. |

### Example

```python
def create_page_stream(page_data):
    # preview_page_1.png is the first page
    return open(f"preview_page_{page_data.page_number}.png", "wb")
```

### See Also
* module [`groupdocs.signature.options`](/signature/python-net/groupdocs.signature.options/)
