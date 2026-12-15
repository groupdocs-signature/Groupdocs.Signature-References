---
title: Metered class
second_title: GroupDocs.Signature for Python via .NET API References
description: "Provides methods for applying Metered license."
type: docs
url: /python-net/groupdocs.signature/metered/
is_root: false
weight: 40
---


## Metered class

Provides methods for applying Metered license.

- More about Metered licensing: https://purchase.groupdocs.com/faqs/licensing/metered

The Metered type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/signature/python-net/groupdocs.signature/metered/__init__/) |  |

### Methods
| Method | Description |
| :- | :- |
| [get_consumption_credit](/signature/python-net/groupdocs.signature/metered/get_consumption_credit/) | Retrieves count of credits consumed. |
| [get_consumption_quantity](/signature/python-net/groupdocs.signature/metered/get_consumption_quantity/) | Retrieves amount of megabytes processed. |
| [set_metered_key](/signature/python-net/groupdocs.signature/metered/set_metered_key/#public_key-private_key) | Activates the product with Metered keys. |

### Example

```python
from groupdocs.signature import Metered


def set_metered_license():
    public_key = "*****"  # Your public key
    private_key = "*****"  # Your private key

    # Skip the call while the placeholder keys are still in place
    if "*" in public_key or "*" in private_key:
        print("Provide your real metered keys to activate metered licensing.")
        return

    # Activate metered (pay-as-you-go) billing for this process
    Metered().set_metered_key(public_key, private_key)
    print("Metered license set successfully.")

    # ... process your documents here ...

    print(f"MB processed: {Metered.get_consumption_quantity()}")
    print(f"Credits used: {Metered.get_consumption_credit()}")


if __name__ == "__main__":
    set_metered_license()
```

### See Also
* module [`groupdocs.signature`](/signature/python-net/groupdocs.signature/)
