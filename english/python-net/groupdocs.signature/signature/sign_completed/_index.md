---
title: sign_completed event
second_title: GroupDocs.Signature for Python via .NET API References
description: "Occurs when document signing process completed."
type: docs
url: /python-net/groupdocs.signature/signature/sign_completed/
is_root: false
weight: 4040
---


## sign_completed event

Occurs when document signing process completed.

### Definition:
```python
signature.sign_completed += handler    # subscribe handler(sender, args)
signature.sign_completed -= handler    # remove the last subscription of handler
signature.sign_completed.clear()       # remove every handler added from Python
```

### Handler arguments
| Argument | Description |
| :- | :- |
| `sender` | The object that raised the event. |
| `args` | [`ProcessCompleteEventArgs`](/signature/python-net/groupdocs.signature/processcompleteeventargs/) |

The handler runs on the thread that raises the event, which can be an engine worker thread. An exception it raises there is printed to stderr and ignored; on the calling thread it reaches the engine, as in .NET.

### See Also
* class [`Signature`](/signature/python-net/groupdocs.signature/signature/)
