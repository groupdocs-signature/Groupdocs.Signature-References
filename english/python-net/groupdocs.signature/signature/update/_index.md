---
title: update method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Updates passed signature BaseSignature in the document."
type: docs
url: /python-net/groupdocs.signature/signature/update/
is_root: false
weight: 1080
---


## update {#signature}

Updates passed signature BaseSignature in the document.

- More about how to update existing electronic signature properties using GroupDocs.Signature: https://docs.groupdocs.com/signature/python-net/update-signatures-in-documents/

```python
def update(self, signature):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| signature | `BaseSignature` | Signature object to be updated in the document. |

**Returns:** bool: True if operation was successful.

### Example

```python
import shutil
from groupdocs.signature import Signature
from groupdocs.signature.options import ImageSearchOptions

shutil.copy("signed.docx", "updated_image_signature.docx")
with Signature("updated_image_signature.docx") as signature:
    options = ImageSearchOptions()
    options.skip_external = True
    img_sig = signature.search([options]).signatures[0]
    img_sig.left = 240
    img_sig.top = 450
    img_sig.width = 150
    img_sig.height = 125

    if signature.update(img_sig):
        print("Image signature updated")
```

## update {#signatures}

Updates passed signatures [`BaseSignature`](/signature/python-net/groupdocs.signature.domain/basesignature/) in the document.

Learn more

- More about how to update existing electronic signature properties using GroupDocs.Signature: https://docs.groupdocs.com/signature/python-net/update-signatures-in-documents/

```python
def update(self, signatures):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| signatures | `List[BaseSignature]` | List of signatures to update in the document. |

**Returns:** UpdateResult `UpdateResult` with list of successfully updated signatures and failed ones.

### Example

```python
import shutil
from groupdocs.signature import Signature
from groupdocs.signature.options import BarcodeSearchOptions

def update_first_barcode_signature():
    # Work on a copy to preserve the original document
    shutil.copy("signed.docx", "updated_signature.docx")

    with Signature("updated_signature.docx") as signature:
        options = BarcodeSearchOptions()
        options.skip_external = True
        result = signature.search([options])
        if not result.signatures:
            return

        barcode = result.signatures[0]
        # Modify properties
        barcode.left = 60
        barcode.top = 700
        barcode.width = 320
        barcode.height = 80

        if signature.update(barcode):
            print(f"Barcode '{barcode.text}' moved to ({barcode.left}, {barcode.top})")
```

### Aliases

These names call `update` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `update_base_signature` | `update_base_signature(signature)` |
| `update_list` | `update_list(signatures)` |

### See Also
* class [`Signature`](/signature/python-net/groupdocs.signature/signature/)
