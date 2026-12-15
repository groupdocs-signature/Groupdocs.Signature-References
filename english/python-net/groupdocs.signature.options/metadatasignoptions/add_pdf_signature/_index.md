---
title: add_pdf_signature method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Creates a new PdfMetadataSignature with the given arguments and adds it to the collection."
type: docs
url: /python-net/groupdocs.signature.options/metadatasignoptions/add_pdf_signature/
is_root: false
weight: 1030
---


## add_pdf_signature {#name-value-tag}

Creates a new PdfMetadataSignature with the given arguments and adds it to the collection.

```python
def add_pdf_signature(self, name, value, tag):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| name | `str` | Name of the metadata signature object. |
| value | `Any` | Value of the metadata signature. |
| tag | `str` | Prefix tag of the metadata signature. |

**Returns:** Newly created signature that was added to the MetadataSignatures collection.

### Aliases

These names call `add_pdf_signature` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `add_pdf_signature_file` | `add_pdf_signature_file(name, value, tag)` |
| `add_pdf_signature_string` | `add_pdf_signature_string(name, value, tag)` |

### See Also
* class [`MetadataSignOptions`](/signature/python-net/groupdocs.signature.options/metadatasignoptions/)
