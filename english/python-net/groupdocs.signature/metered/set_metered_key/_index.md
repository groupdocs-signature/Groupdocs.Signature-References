---
title: set_metered_key method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Activates the product with Metered keys."
type: docs
url: /python-net/groupdocs.signature/metered/set_metered_key/
is_root: false
weight: 1030
---


## set_metered_key {#public_key-private_key}

Activates the product with Metered keys.

```python
def set_metered_key(self, public_key, private_key):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| public_key | `str` | The public key. |
| private_key | `str` | The private key. |

### Example

```python
from groupdocs.signature import Metered

def set_metered_license():
    public_key = "*****"  # Your public key
    private_key = "*****"  # Your private key

    if "*" in public_key or "*" in private_key:
        print("Provide your real metered keys to activate metered licensing.")
        return

    Metered().set_metered_key(public_key, private_key)
    print("Metered license set successfully.")
```

### Aliases

These names call `set_metered_key` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `set_metered_key_file` | `set_metered_key_file(public_key, private_key)` |
| `set_metered_key_string` | `set_metered_key_string(public_key, private_key)` |

### See Also
* class [`Metered`](/signature/python-net/groupdocs.signature/metered/)
