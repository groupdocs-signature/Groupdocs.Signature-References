---
title: get_consumption_quantity method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Retrieves amount of megabytes processed."
type: docs
url: /python-net/groupdocs.signature/metered/get_consumption_quantity/
is_root: false
weight: 1020
---


## get_consumption_quantity

Retrieves amount of megabytes processed.

```python
def get_consumption_quantity(cls):
    ...
```

**Returns:** float: Amount of megabytes processed.

### Example

```python
    from groupdocs.signature import Metered

    # Retrieve the total megabytes processed under the metered license
    mb_processed = Metered.get_consumption_quantity()
    print(f"MB processed: {mb_processed}")
    ```

### See Also
* class [`Metered`](/signature/python-net/groupdocs.signature/metered/)
