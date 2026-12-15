---
title: get_consumption_credit method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Retrieves count of credits consumed."
type: docs
url: /python-net/groupdocs.signature/metered/get_consumption_credit/
is_root: false
weight: 1010
---


## get_consumption_credit

Retrieves count of credits consumed.

```python
def get_consumption_credit(cls):
    ...
```

**Returns:** float: Number of credits that have been consumed.

### Example

```python
    from groupdocs.signature import Metered

    def example():
        public_key = "Public Key"
        private_key = "Private Key"

        # Activate metered (pay‑as‑you‑go) billing
        Metered().set_metered_key(public_key, private_key)

        credits = Metered.get_consumption_credit()
        print(f"Credits used: {credits}")

    if __name__ == "__main__":
        example()
    ```

### See Also
* class [`Metered`](/signature/python-net/groupdocs.signature/metered/)
