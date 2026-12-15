---
title: clone method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Clones a FormField signature instance."
type: docs
url: /python-net/groupdocs.signature.domain/digitalformfieldsignature/clone/
is_root: false
weight: 1010
---


## clone

Clones a FormField signature instance.

```python
def clone(self):
    ...
```

**Returns:** DigitalFormFieldSignature: The cloned FormField signature instance.

### Example

```python
from groupdocs.signature.domain import PdfMetadataSignatures

# Clone an existing metadata signature with a new value
author_signature = PdfMetadataSignatures.AUTHOR.clone("Mr. Sherlock Holmes")
```

### See Also
* class [`DigitalFormFieldSignature`](/signature/python-net/groupdocs.signature.domain/digitalformfieldsignature/)
