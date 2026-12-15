---
title: save_document_on_empty_delete property
second_title: GroupDocs.Signature for Python via .NET API References
description: "The flag that determines whether the source document is re‑saved when the Delete method has no signatures to remove."
type: docs
url: /python-net/groupdocs.signature/signaturesettings/save_document_on_empty_delete/
is_root: false
weight: 2050
---


## save_document_on_empty_delete property

The flag that determines whether the source document is re‑saved when the Delete method has no signatures to remove.

If set to True (default), the document is saved with a history process log (date and operation type) even when no signatures are removed. If set to False, the source document is left unchanged.

### Definition:
```python
@property
def save_document_on_empty_delete(self):
    ...
@save_document_on_empty_delete.setter
def save_document_on_empty_delete(self, value):
    ...
```

### See Also
* class [`SignatureSettings`](/signature/python-net/groupdocs.signature/signaturesettings/)
