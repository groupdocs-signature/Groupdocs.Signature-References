---
title: warning method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Writes warning message to the console."
type: docs
url: /python-net/groupdocs.signature.logging/filelogger/warning/
is_root: false
weight: 1030
---


## warning {#message}

Writes warning message to the console.

Warning log messages provide information about the unexpected and recoverable event in application flow.

```python
def warning(self, message):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| message | `str` | The warning message. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `message` is None. |

### Example

```python
from groupdocs.signature.logging import FileLogger

logger = FileLogger("log.txt")
logger.warning("Certificate is expired.")
```

### Aliases

These names call `warning` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `warning_file` | `warning_file(message)` |
| `warning_string` | `warning_string(message)` |

### See Also
* class [`FileLogger`](/signature/python-net/groupdocs.signature.logging/filelogger/)
