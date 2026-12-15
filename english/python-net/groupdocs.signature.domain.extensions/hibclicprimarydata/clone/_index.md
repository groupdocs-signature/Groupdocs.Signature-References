---
title: clone method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Returns a copy of this object."
type: docs
url: /python-net/groupdocs.signature.domain.extensions/hibclicprimarydata/clone/
is_root: false
weight: 1010
---


## clone

Returns a copy of this object.

```python
def clone(self):
    ...
```

**Returns:** HIBCLICPrimaryData: A new instance that is a copy of the original object.

### Example

```python
from groupdocs.signature.domain import PdfMetadataSignatures

# Create a copy of the AUTHOR metadata signature with a new value
author_sig = PdfMetadataSignatures.AUTHOR.clone("Mr.Scherlock Holmes")
```

### See Also
* class [`HIBCLICPrimaryData`](/signature/python-net/groupdocs.signature.domain.extensions/hibclicprimarydata/)
