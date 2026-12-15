---
title: add_range method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Add a collection of metadata signatures."
type: docs
url: /python-net/groupdocs.signature.domain/metadatasignaturecollection/add_range/
is_root: false
weight: 1020
---


## add_range {#signatures}

Add a collection of metadata signatures.

Raises an exception if a signature name is not unique within the existing collection.

```python
def add_range(self, signatures):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| signatures | `Iterable[MetadataSignature]` | Collection of signatures to add. |

### Example

```python
from datetime import datetime
from groupdocs.signature import Signature
from groupdocs.signature.options import MetadataSignOptions
from groupdocs.signature.domain import WordProcessingMetadataSignature

def sign_docx():
    with Signature("sample.docx") as signature:
        options = MetadataSignOptions()
        signatures = [
            WordProcessingMetadataSignature("Author", "Mr.Scherlock Holmes"),
            WordProcessingMetadataSignature("DateCreated", datetime.now()),
            WordProcessingMetadataSignature("DocumentId", 123456),
            WordProcessingMetadataSignature("SignatureId", 123.456),
        ]
        options.signatures.add_range(signatures)
        result = signature.sign("signed.docx", options)
        print(f"Signed with {len(result.succeeded)} metadata signature(s)")
```

### Aliases

These names call `add_range` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `add_range_ienumerable` | `add_range_ienumerable(signatures)` |

### See Also
* class [`MetadataSignatureCollection`](/signature/python-net/groupdocs.signature.domain/metadatasignaturecollection/)
