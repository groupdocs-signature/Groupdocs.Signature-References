---
title: verify_started event
second_title: GroupDocs.Signature for Python via .NET API References
description: "Occurs when signature verification process started."
type: docs
url: /python-net/groupdocs.signature/signature/verify_started/
is_root: false
weight: 4090
---


## verify_started event

Occurs when signature verification process started.

### Definition:
```python
signature.verify_started += handler    # subscribe handler(sender, args)
signature.verify_started -= handler    # remove the last subscription of handler
signature.verify_started.clear()       # remove every handler added from Python
```

### Handler arguments
| Argument | Description |
| :- | :- |
| `sender` | The object that raised the event. |
| `args` | [`ProcessStartEventArgs`](/signature/python-net/groupdocs.signature/processstarteventargs/) |

The handler runs on the thread that raises the event, which can be an engine worker thread. An exception it raises there is printed to stderr and ignored; on the calling thread it reaches the engine, as in .NET.

### See Also
* class [`Signature`](/signature/python-net/groupdocs.signature/signature/)
