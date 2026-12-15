---
title: LoadOptions class
second_title: GroupDocs.Signature for Python via .NET API References
description: "Allows specifying additional options (such as password) when opening a document to sign."
type: docs
url: /python-net/groupdocs.signature.options/loadoptions/
is_root: false
weight: 300
---


## LoadOptions class

Allows specifying additional options (such as password) when opening a document to sign.

The LoadOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/signature/python-net/groupdocs.signature.options/loadoptions/__init__/) | Initializes a new instance of LoadOptions. |
| [__init__](/signature/python-net/groupdocs.signature.options/loadoptions/__init__/#file_type) | Initializes a new LoadOptions instance with a specified file type. |

### Properties
| Property | Description |
| :- | :- |
| [file_type](/signature/python-net/groupdocs.signature.options/loadoptions/file_type/) | The file type associated with the load options, defaulting to [`FileType.unknown`](/signature/python-net/groupdocs.signature.domain/filetype/unknown/). |
| [load_external_resources](/signature/python-net/groupdocs.signature.options/loadoptions/load_external_resources/) | The flag that determines whether the document loads external resources. This property is obsolete; use [`LoadOptions.skip_external_resources`](/signature/python-net/groupdocs.signature.options/loadoptions/skip_external_resources/) instead, which has the opposite meaning. |
| [password](/signature/python-net/groupdocs.signature.options/loadoptions/password/) | The password used to open a protected document and to save a signed document as protected. |
| [permissions](/signature/python-net/groupdocs.signature.options/loadoptions/permissions/) | The PDF document permissions such as printing, modification, and data extraction, applicable only to PDF documents. |
| [skip_external_resources](/signature/python-net/groupdocs.signature.options/loadoptions/skip_external_resources/) | The flag that stops the document from loading external resources. The default value is True; external resources are not loaded except those that match [`LoadOptions.WhitelistedResources`](/signature/python-net/groupdocs.signature.options/loadoptions/whitelisted_resources/). |
| [whitelisted_resources](/signature/python-net/groupdocs.signature.options/loadoptions/whitelisted_resources/) | The fragments of addresses of external resources that are loaded even when [`LoadOptions.SkipExternalResources`](/signature/python-net/groupdocs.signature.options/loadoptions/skip_external_resources/) is true. The default value is an empty list. |

### Example

```python
from groupdocs.signature import Signature
from groupdocs.signature.options import LoadOptions

load_options = LoadOptions()
load_options.password = "my-secret"
with Signature("document.pdf", load_options) as signature:
    # perform signing operations
    pass
```

### See Also
* module [`groupdocs.signature.options`](/signature/python-net/groupdocs.signature.options/)
