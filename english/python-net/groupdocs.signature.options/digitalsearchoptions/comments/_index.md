---
title: comments property
second_title: GroupDocs.Signature for Python via .NET API References
description: "The comments of a digital signature to search."
type: docs
url: /python-net/groupdocs.signature.options/digitalsearchoptions/comments/
is_root: false
weight: 2010
---


## comments property

The comments of a digital signature to search.

The whole value is compared, ignoring case. PDF signatures have no comments, so for PDF documents the value is compared with the signing reason.

### Definition:
```python
@property
def comments(self):
    ...
@comments.setter
def comments(self, value):
    ...
```

### See Also
* class [`DigitalSearchOptions`](/signature/python-net/groupdocs.signature.options/digitalsearchoptions/)
