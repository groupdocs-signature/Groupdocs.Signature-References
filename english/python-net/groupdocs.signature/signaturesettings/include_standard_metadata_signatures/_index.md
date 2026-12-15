---
title: include_standard_metadata_signatures property
second_title: GroupDocs.Signature for Python via .NET API References
description: "The flag that determines whether standard document metadata signatures (e.g., Author, Owner, creation date, modified date) are included in the metadata list."
type: docs
url: /python-net/groupdocs.signature/signaturesettings/include_standard_metadata_signatures/
is_root: false
weight: 2020
---


## include_standard_metadata_signatures property

The flag that determines whether standard document metadata signatures (e.g., Author, Owner, creation date, modified date) are included in the metadata list.

When `False` (default), `GetDocumentInfo` excludes these metadata signatures; when `True`, they are included.

### Definition:
```python
@property
def include_standard_metadata_signatures(self):
    ...
@include_standard_metadata_signatures.setter
def include_standard_metadata_signatures(self, value):
    ...
```

### See Also
* class [`SignatureSettings`](/signature/python-net/groupdocs.signature/signaturesettings/)
