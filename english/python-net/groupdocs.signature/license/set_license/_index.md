---
title: set_license method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Licenses the component."
type: docs
url: /python-net/groupdocs.signature/license/set_license/
is_root: false
weight: 1010
---


## set_license {#license_path}

Licenses the component.

```python
def set_license(self, license_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| license_path | `str` | The path to the license file or a readable binary stream containing the license bytes. |

### Example

```python
import os
from groupdocs.signature import License

license_file = os.path.abspath("GroupDocs.Signature.lic")
if os.path.exists(license_file):
    # From a path
    License().set_license(license_file)
    # Or from a binary stream (an open file or a BytesIO)
    with open(license_file, "rb") as stream:
        License().set_license(stream)
    print("License set")
else:
    print("License file not found; running in evaluation mode")
```

## set_license {#license_stream}

Licenses the component.

```python
def set_license(self, license_stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| license_stream | `io.RawIOBase` | The license stream. |

| Raises | Description |
| :- | :- |
| `GroupDocsSignatureException` | If the license file cannot be found. |

### Example

```python
import os
from groupdocs.signature import License

def set_license_from_stream():
    license_path = os.path.abspath("GroupDocs.Signature.lic")
    if os.path.exists(license_path):
        with open(license_path, "rb") as stream:
            License().set_license(stream)
        print("License set successfully.")
    else:
        print("License file not found; running in evaluation mode.")
```

### Aliases

These names call `set_license` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `set_license_file` | `set_license_file(license_path)` |
| `set_license_string` | `set_license_string(license_path)` |
| `set_license_stream` | `set_license_stream(license_stream)` |
| `set_license_streams` | `set_license_streams(license_stream)` |

### See Also
* class [`License`](/signature/python-net/groupdocs.signature/license/)
