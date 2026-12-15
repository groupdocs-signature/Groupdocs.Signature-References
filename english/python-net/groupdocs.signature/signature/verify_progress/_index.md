---
title: verify_progress event
second_title: GroupDocs.Signature for Python via .NET API References
description: "Occurs when signature verification process progress changed."
type: docs
url: /python-net/groupdocs.signature/signature/verify_progress/
is_root: false
weight: 4080
---


## verify_progress event

Occurs when signature verification process progress changed.

### Definition:
```python
signature.verify_progress += handler    # subscribe handler(sender, args)
signature.verify_progress -= handler    # remove the last subscription of handler
signature.verify_progress.clear()       # remove every handler added from Python
```

### Handler arguments
| Argument | Description |
| :- | :- |
| `sender` | The object that raised the event. |
| `args` | [`ProcessProgressEventArgs`](/signature/python-net/groupdocs.signature/processprogresseventargs/) |

The handler runs on the thread that raises the event, which can be an engine worker thread. An exception it raises there is printed to stderr and ignored; on the calling thread it reaches the engine, as in .NET.

### See Also
* class [`Signature`](/signature/python-net/groupdocs.signature/signature/)
