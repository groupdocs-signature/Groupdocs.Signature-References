---
title: clone method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Clone Metadata Signature instance."
type: docs
url: /python-net/groupdocs.signature.domain/certificatemetadatasignature/clone/
is_root: false
weight: 1010
---


## clone

Clone Metadata Signature instance.

```python
def clone(self):
    ...
```

**Returns:** CertificateMetadataSignature: Cloned Metadata Signature instance.

## clone {#value}

Clones a CertificateMetadataSignature with the specified value.

```python
def clone(self, value):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| value | `Any` | Value for the new cloned object. |

**Returns:** CertificateMetadataSignature: Cloned metadata signature instance.

### Example

```python
from groupdocs.signature.domain import PdfMetadataSignatures

# Clone an AUTHOR metadata signature with a new value
author_signature = PdfMetadataSignatures.AUTHOR.clone("Mr. Sherlock Holmes")
```

### Aliases

These names call `clone` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `clone_object` | `clone_object(value)` |

### See Also
* class [`CertificateMetadataSignature`](/signature/python-net/groupdocs.signature.domain/certificatemetadatasignature/)
