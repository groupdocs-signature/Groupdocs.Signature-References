---
title: get_document_info method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Gets information about document pages: their sizes, maximum page height, the width of a page with the maximum height."
type: docs
url: /python-net/groupdocs.signature/signature/get_document_info/
is_root: false
weight: 1050
---


## get_document_info

Gets information about document pages: their sizes, maximum page height, the width of a page with the maximum height.

```python
def get_document_info(self):
    ...
```

**Returns:** Information about the document.

### Example

```python
from groupdocs.signature import Signature

with Signature("signed.pdf") as signature:
    info = signature.get_document_info()
    print(f"Format: {info.file_type.file_format}")
    print(f"Pages: {info.page_count}")
    print(f"Size: {info.size} bytes")
```

### See Also
* class [`Signature`](/signature/python-net/groupdocs.signature/signature/)
