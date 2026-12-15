---
title: error method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Writes an error message to the console."
type: docs
url: /python-net/groupdocs.signature.logging/consolelogger/error/
is_root: false
weight: 1010
---


## error {#message-ex}

Writes an error message to the console.

```python
def error(self, message, ex):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| message | `str` | The error message. |
| ex | `Exception` | The exception. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `ex` is None. |

### Aliases

These names call `error` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `error_file` | `error_file(message, ex)` |
| `error_string` | `error_string(message, ex)` |

### See Also
* class [`ConsoleLogger`](/signature/python-net/groupdocs.signature.logging/consolelogger/)
