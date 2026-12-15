---
title: warning method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Writes warning message to the console; warning log messages provide information about unexpected and recoverable events in the application flow."
type: docs
url: /python-net/groupdocs.signature.logging/consolelogger/warning/
is_root: false
weight: 1030
---


## warning {#message}

Writes warning message to the console; warning log messages provide information about unexpected and recoverable events in the application flow.

```python
def warning(self, message):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| message | `str` | The warning message. |

| Raises | Description |
| :- | :- |
| `ValueError` | Raised when `message` is None. |

### Aliases

These names call `warning` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `warning_file` | `warning_file(message)` |
| `warning_string` | `warning_string(message)` |

### See Also
* class [`ConsoleLogger`](/signature/python-net/groupdocs.signature.logging/consolelogger/)
